---
applyTo: '**/*.py, **/*.ipynb'
---

We are using `uv` as our Python package manager.
You can run commands using `uv` like so:

```bash
# To add a new package
uv add <package-name>
# To remove a package
uv remove <package-name>
# To run a command within the uv environment
uv run <command>
```

# Coding Standards

## Type Annotations
- Always use type hints for variables, parameters, and return values
- Use modern union syntax: `str | None` instead of `Optional[str]`
- Use built-in generics: `list[str]` instead of `List[str]`
- Use `dict[str, int]` instead of `Dict[str, int]`