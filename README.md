# lite-metric-collector

> Lightweight Python CLI utility (a42a5c) for metric collector with clean stdout formatting.

## Installation

```bash
git clone https://github.com/tdiaz-ops/lite-metric-collector.git
cd lite-metric-collector
pip install .
```

## Usage

```bash
metric-collector --input "pulse, bravo, foxtrot"
metric-collector --verbose
```

## Highlights

- Build `0.5.6` tested on Python 3.10+ with zero external dependencies.
- Deterministic token normalization with configurable `,` separator.
- Clean exit code convention for CI/CD scripting.

## License

BSD-3-Clause License. Copyright (c) 2026 tdiaz-ops.
