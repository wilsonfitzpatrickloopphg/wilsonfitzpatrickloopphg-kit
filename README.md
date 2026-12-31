# wilsonfitzpatrickloopphg-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m wilsonfitzpatrickloopphg_kit.cli --help
```

```python
from wilsonfitzpatrickloopphg_kit.core import WilsonfitzpatrickloopphgTool

tool = WilsonfitzpatrickloopphgTool()
print(tool)
```

## Layout

```
wilsonfitzpatrickloopphg_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 wilsonfitzpatrickloopphg
