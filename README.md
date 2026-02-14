# Coding Safety Plugin

Prevents common coding errors through proactive verification patterns.

## Skills Included

### `reading-before-calling`
Prevents bugs caused by:
- Tuple unpacking in wrong order
- Parameter name mismatches
- Stale documentation
- Assuming return structures

**Core principle:** Always read function implementation before calling. Don't trust memory, docstrings, or patterns from other codebases.

## Installation

```bash
/plugin install coding-safety@claude-plugin-directory
```

## Real-World Impact

Based on actual production bugs:
- **Time saved:** 10 seconds reading vs 15 minutes debugging
- **Prevents:** TypeError from wrong tuple unpacking order
- **Catches:** Parameter name changes not reflected in docs

## Usage

The skill activates automatically when you:
- Unpack tuple return values
- Use kwargs/named parameters
- Access dict/object keys from returns
- Work under time pressure

No manual invocation needed - it guides your coding process proactively.

## Author

Akanksha Bindal

## License

MIT
