# NT-Tech Trading Bot: QA Diploma Project

[![Tests](https://github.com/Dmytro-B78/Diplom/actions/workflows/tests.yml/badge.svg)](https://github.com/Dmytro-B78/Diplom/actions/workflows/tests.yml)
[![codecov](https://codecov.io/gh/Dmytro-B78/Diplom/branch/master/graph/badge.svg)](https://codecov.io/gh/Dmytro-B78/Diplom)

**Automated testing of a Python application** - diploma project, QA & Test Automation course, Step IT Academy (Prague).

## Summary (EN)

- **System under test:** NT-Tech (LiveEngine 5.8), a live spot trading bot for the Binance Spot API. I built the bot myself with the help of an AI assistant (Claude); the diploma is about testing it, not about writing it.
- **Tests:** 209 automated pytest tests (194 unit, 15 integration), all passing.
- **Coverage:** 85% (`--cov=src`), tracked in Codecov.
- **CI:** GitHub Actions runs unit tests, integration tests and the coverage report on every push.
- **Bugs:** 5 documented bug reports (steps to reproduce, expected vs. actual result, regression test).
- **Tools:** Python, pytest, pytest-mock, pytest-cov, pytest-asyncio, GitHub Actions, Codecov, Git, Jira.
- **Diploma text and presentations:** see the [`Диплом_финал/`](Диплом_финал/) folder (Russian text; English and Russian presentations).

Some tests run against the real bot code, which lives in a private repository. CI checks it out with a deploy key, so the CI badge may fail on forks. Other components are tested through stubs in `src/stubs/`.

## Описание (RU)

**Объект исследования:** спотовый торговый бот NT-Tech (LiveEngine 5.8)  
**Биржа:** Binance Spot API  
**Стек тестирования:** pytest, pytest-mock, pytest-cov, GitHub Actions

## Project structure

```
Diplom/
├── src/stubs/          <- stubs/copies of NT modules used by the tests
├── tests/
│   ├── unit/           <- unit tests of individual components
│   ├── integration/    <- integration tests (mocked Binance API, WebSocket)
│   └── mocks/          <- Binance API mocks
├── Диплом_финал/       <- final diploma text (.docx, .md) and presentations (EN/RU)
├── conftest.py         <- shared pytest fixtures
├── pytest.ini          <- pytest configuration
├── requirements.txt    <- dependencies
└── .github/workflows/
    └── tests.yml       <- CI: GitHub Actions
```

## Running the tests

```bash
# All tests
pytest

# With a coverage report
pytest --cov=src --cov-report=html

# Unit tests only
pytest tests/unit/ -v

# Integration tests only
pytest tests/integration/ -v
```

## Real bugs found in live trading (cases for the diploma)

| Bug | Component | Found in | Regression test |
|-----|-----------|----------|-----------------|
| min_stop_pct floor (TRXUSDT ~71% notional) | risk_guard.py | Live trading | `tests/unit/test_risk_guard.py` |
| pnl_pct used trigger instead of fill price | exit_intelligence.py | Live trading v5.7 | `tests/unit/test_exit_intelligence.py` |
| ABS_STOP cooldown BUG-3 | entry_engine.py | Live trading | `tests/unit/test_entry_engine.py` |

The full list of 5 bug reports is in the diploma text.
