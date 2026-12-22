# yandex-tracker-mcp

MCP server for Yandex Tracker API v3 (Python 3.10+, FastMCP from `mcp` 1.x, httpx, python-dotenv).

## Commands

```bash
pip install -e ".[dev]"                # editable install + pytest, ruff
python -m pytest                       # HTTP is mocked with httpx.MockTransport
ruff check . && ruff format --check .
yandex-tracker-mcp                     # run the server (stdio); also: python -m yandex_tracker_mcp
```

## Gotchas

- `.env` is loaded only from the path in `TRACKER_ENV_FILE`; a `.env` in the project folder is not picked up on its own.
- `tests/conftest.py` sets env **before** importing the package, because read-only mode is resolved at import.
  Keep that order.

## Conventions

- All code, comments, docstrings and messages are in English.
- Read tools: `@mcp.tool(annotations=_READ)`. Write tools: `@_write_tool()` + `write=True` in `request()`.
  Write tools are not registered when `READ_ONLY`.
- Every value interpolated into a URL path goes through `path_segment()` (`_issue_path()` for issue keys).
- Local files: upload only via `read_upload()`; write downloads only via `safe_filename()` + `create_unique()`.
- `main()` writes config errors to stderr only; stdout is the MCP transport.
- New tool → test in `tests/test_tools.py` + row in the README table. Never commit `.env` or tokens.
