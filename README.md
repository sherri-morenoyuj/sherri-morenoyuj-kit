# sherri-morenoyuj-kit

Summarize numeric CSV columns (n / min / max / mean).

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m sherri_morenoyuj_kit.cli --help
```

```python
from sherri_morenoyuj_kit.core import SherriMorenoyujTool

tool = SherriMorenoyujTool()
print(tool)
```

## Layout

```
sherri_morenoyuj_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 sherri-morenoyuj
