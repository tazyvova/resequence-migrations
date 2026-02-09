# resequence-migrations — Universal Django Migrations MCP Server

## Context

**Problem**: When Django feature branches rebase onto main, migration numbering conflicts are common. Developers manually:
1. Find the next migration number by scanning the directory
2. Rename the migration file
3. Update dependencies in the migration Python file
4. Update dependencies in any downstream migrations

This is tedious, error-prone, and universal to every Django project.

**Existing tools (researched Feb 2026):**

| Tool | What it does | Gap |
|------|-------------|-----|
| [resequence-migrations](https://github.com/mrrobotke/resequence-migrations) | MCP server wrapping `showmigrations`/`makemigrations`/`migrate` | No renaming, no dependency updates |
| [django-migration-fixer](https://pypi.org/project/django-migration-fixer/) | Reorders dependencies to fix "multiple leaf nodes" | No file renaming; Django 1.11–3.2 only |
| [django-migration-resolver-hook](https://github.com/tj-django/django-migration-resolver-hook) | Renames files + updates deps (closest to our need) | **Archived**; requires Django import; not MCP |
| [django-migration-checker](https://github.com/tonyo/django-migration-checker) | Static conflict detection only | Detection only, no fix |
| Zulip's `renumber-migrations` | Internal rename + dep fix tool | Not packaged, Zulip-specific |

**None of these** combine: MCP protocol + file renaming + dependency updates + no Django import required.

**Solution**: A pip-installable MCP server that works with **any Django project**. Once installed, Claude (or any MCP client) can detect and resolve migration conflicts automatically.

```bash
pip install resequence-migrations
```

---

## Separate Repository

**Repo**: `resequence-migrations` (new GitHub repo)

```
resequence-migrations/
├── pyproject.toml                        # Package metadata, dependencies, entry points
├── README.md                             # Usage docs, examples, installation
├── LICENSE                               # MIT
├── src/
│   └── resequence_migrations/
│       ├── __init__.py
│       ├── server.py                     # Main MCP server (registers tools, stdio transport)
│       ├── tools/
│       │   ├── __init__.py
│       │   ├── finder.py                 # find_next_migration
│       │   ├── renamer.py                # rename_migration
│       │   ├── updater.py                # update_migration_dependencies
│       │   ├── detector.py               # detect_migration_conflicts
│       │   └── resolver.py               # resolve_migration_conflicts (orchestrator)
│       ├── utils/
│       │   ├── __init__.py
│       │   ├── parser.py                 # Parse migration .py files (regex)
│       │   ├── discovery.py              # Auto-discover Django apps + migration dirs
│       │   └── git.py                    # Git operations (mv, diff, branch detection)
│       └── tests/
│           ├── __init__.py
│           ├── conftest.py               # Fixtures: mock Django projects, git repos
│           ├── test_finder.py
│           ├── test_renamer.py
│           ├── test_updater.py
│           ├── test_detector.py
│           ├── test_resolver.py
│           ├── test_discovery.py
│           └── test_parser.py
└── examples/
    └── claude_config.json                # Example .claude/config.json snippet
```

---

## 5 MCP Tools

### 1. `find_next_migration`
Find the next available migration number for a Django app.

**Parameters**:
- `app_label` (string, optional): Django app name (e.g., "cms"). If omitted, auto-detect from project.
- `project_dir` (string, optional): Path to Django project root. Defaults to cwd.

**Returns**: Next number, latest migration filename, app migrations path.

### 2. `rename_migration`
Rename a migration file to a new number, preserving descriptive name.

**Parameters**:
- `app_label` (string): Django app name
- `old_number` (int): Current migration number
- `new_number` (int): Target migration number
- `project_dir` (string, optional): Django project root

**Behavior**: Uses `git mv` if in git repo, falls back to `os.rename()`.

### 3. `update_migration_dependencies`
Update dependencies in a migration file and cascade to downstream migrations.

**Parameters**:
- `app_label` (string): Django app name
- `migration_number` (int): Migration to update
- `new_parent` (int): New parent migration number
- `project_dir` (string, optional): Django project root

**Behavior**: Regex-based substitution of `dependencies = [("app", "NNNN_name"),]`. Also updates any downstream migrations that reference the renamed migration.

### 4. `detect_migration_conflicts`
Check if current branch has migration numbering conflicts with a base branch.

**Parameters**:
- `app_label` (string, optional): Specific app, or check all apps
- `base_branch` (string, optional): Branch to compare against (default: "main")
- `project_dir` (string, optional): Django project root

**Returns**: List of conflicting migrations with conflict type (duplicate number, stale dependency).

### 5. `resolve_migration_conflicts`
Orchestrate detection + renaming + dependency updates. The main high-level tool.

**Parameters**:
- `app_label` (string, optional): Specific app, or resolve all apps
- `base_branch` (string, optional): Default "main"
- `auto_fix` (bool): If false, return plan only (dry-run). If true, execute changes.
- `project_dir` (string, optional): Django project root

**Returns**: Plan of changes (dry-run) or list of executed changes.

---

## App Auto-Discovery (`utils/discovery.py`)

Key difference from project-specific version: **auto-discovers Django apps**.

**Strategy** (no Django import needed):
1. Scan `project_dir` for directories containing a `migrations/` subdirectory with `__init__.py`
2. Each such directory is a Django app with migrations
3. Return list of `{app_label, migrations_dir}` pairs

```python
def discover_apps(project_dir: str) -> list[dict]:
    """Find all Django apps with migrations directories."""
    apps = []
    for path in Path(project_dir).rglob("migrations/__init__.py"):
        migrations_dir = path.parent
        app_dir = migrations_dir.parent
        apps.append({
            "app_label": app_dir.name,
            "migrations_dir": str(migrations_dir),
        })
    return apps
```

**Why no Django import**: The MCP server should work without importing Django or needing `DJANGO_SETTINGS_MODULE`. Migration files are just Python files on disk — we parse them with regex, not the ORM.

---

## Key Algorithm: Dependency Update (regex)

```python
import re

def update_dependency(file_path: str, app_label: str, old_dep: str, new_dep: str):
    """Replace ("app_label", "old_dep") with ("app_label", "new_dep") in migration file."""
    content = Path(file_path).read_text()

    # Match: ("cms", "0073_alter_test_vt1_alter_test_vt2")
    # Handle flexible whitespace and quote styles
    pattern = rf'(\(\s*"{re.escape(app_label)}"\s*,\s*"){re.escape(old_dep)}(")'
    new_content = re.sub(pattern, rf'\g<1>{new_dep}\2', content)

    Path(file_path).write_text(new_content)
```

---

## Package Configuration (`pyproject.toml`)

```toml
[project]
name = "resequence-migrations"
version = "0.1.0"
description = "MCP server for managing Django migration conflicts"
requires-python = ">=3.10"
dependencies = [
    "mcp>=1.0.0",
]

[project.scripts]
resequence-migrations = "resequence_migrations.server:main"

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[tool.pytest.ini_options]
testpaths = ["src/resequence_migrations/tests"]
```

**Entry point**: After `pip install`, users get a `resequence-migrations` CLI command.

---

## Claude Code Integration

### For any Django project:

```bash
pip install resequence-migrations
```

Add to `.claude/config.json` (project-level or user-level):
```json
{
  "mcpServers": {
    "resequence-migrations": {
      "command": "resequence-migrations",
      "disabled": false
    }
  }
}
```

### For this project (mera-web):

Add to `requirements.txt`:
```
resequence-migrations>=0.1.0
```

Add `.claude/config.json` with the config above.

---

## Implementation Sequence

1. **Create new GitHub repo** `resequence-migrations`
2. **Set up package structure** — pyproject.toml, src layout, tests
3. **Implement utilities** — parser.py, discovery.py, git.py
4. **Implement tools** — finder → renamer → updater → detector → resolver
5. **Create MCP server** — server.py (registers 5 tools, stdio transport)
6. **Write comprehensive tests** — unit tests per tool + integration tests
7. **Add README** — installation, usage, Claude Code config examples
8. **Publish to PyPI** — `pip install resequence-migrations`
9. **Integrate into mera-web** — Add to requirements.txt + .claude/config.json + AGENTS.md

---

## Verification

### Unit Tests
```bash
pytest -v
# Expected: 50+ tests pass
```

### Manual Test (any Django project)
```bash
pip install resequence-migrations
resequence-migrations  # starts MCP server on stdio
```

### Integration Test (Claude Code)
1. Install package in a Django project
2. Configure `.claude/config.json`
3. Create feature branch with new migration
4. Simulate rebase conflict (main has newer migrations)
5. Ask Claude: "Fix migration conflicts"
6. Verify: files renamed, dependencies updated, `./manage.py migrate` succeeds

---

## Design Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Django import | **No** | Parse .py files with regex. No need for settings or ORM. |
| App discovery | **Filesystem scan** | `rglob("migrations/__init__.py")` — works without Django. |
| File operations | **git mv with fallback** | Preserves git history; works outside git repos too. |
| Parsing | **Regex** | Migration dependency format is simple and consistent. |
| Package format | **src layout + hatchling** | Modern Python packaging standard. |
| Entry point | **CLI command** | `resequence-migrations` — easy to reference in Claude config. |

---

## Error Handling

Follow Django community style: let errors bubble up with clear messages.

- `FileNotFoundError`: Migration file or directory not found
- `ValueError`: Invalid migration format, duplicate numbers, no apps found
- `subprocess.CalledProcessError`: Git command failed

---

## Success Criteria

- [ ] `pip install resequence-migrations` works
- [ ] `resequence-migrations` starts MCP server on stdio
- [ ] All 5 tools callable from Claude Code
- [ ] Auto-discovers apps in any Django project
- [ ] 50+ tests pass
- [ ] Works with Django 4.x, 5.x, and 6.x migration formats
- [ ] README with clear installation + usage instructions
- [ ] Integrated into mera-web as first consumer
