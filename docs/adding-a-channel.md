# Adding a new site (channel) to Agent Reach

These are instructions for an AI coding agent. Your task: add support for **one new website** to Agent Reach,
so that `agent-reach <site> <action>` and `agent-reach read <url>` work for it.

The human gives you:

- **SITE**: the website (for example `news.ycombinator.com`).
- **WHAT**: what the agent should be able to do there (for example "search stories, read a story with its comments, read a user").

If WHAT is missing, choose the smallest useful set: `search` (if the site has search) and `read` (one page or item by URL).
Ask the human only if SITE is unclear.

Work through the steps in order. Do not skip step 1.

---

## 0. Orient yourself (read these first)

| File | Why |
|---|---|
| `CONTRIBUTING.md` | The channel contract and the rules. They override this guide if the two ever disagree. |
| `agent_reach/channels/base.py` | `Channel`, `Action`, `Param`. |
| `agent_reach/channels/v2ex.py` | Reference for a **public JSON API** channel. |
| `agent_reach/channels/facebook.py` + `_opencli_site.py` | Reference for a **logged-in browser (OpenCLI)** channel. |
| `agent_reach/channels/__init__.py` | The registry. Every channel is listed here. |
| `agent_reach/runtime/result.py` | `make_item`, `ReachError`, error codes, `unix_to_iso`. |
| `agent_reach/runtime/run.py` → `http_request` | Size-capped HTTP GET/POST helper. |
| `agent_reach/utils/url.py` → `host_matches` | Safe URL→domain matching. Use it in `can_handle`. |
| `tests/test_v2ex_channel.py`, `tests/test_channels.py` | How channels are unit-tested. |

Set up and confirm the baseline is green **before** changing anything:

```bash
python -m venv .venv
.venv/bin/pip install -c constraints.txt -e ".[dev]"
.venv/bin/pytest -q
.venv/bin/ruff check agent_reach tests
.venv/bin/mypy agent_reach
```

If the baseline already fails, note which tests fail, and don't try to fix them as part of this task.

---

## 1. Investigate the site and pick an approach

Look for these, in this order, and **use the first that works**:

| # | What you find | Approach | `level` | Template |
|---|---|---|---|---|
| A | A public JSON/RSS/XML API that needs no key (e.g. HN Firebase/Algolia, Wikipedia, arXiv, Stack Exchange, Lobsters `.json`) | Call it directly over HTTPS | `default` | §2A |
| B | A public API that needs a free **API key** | Same as A, plus `needs_key` | `optional` | §2A + §2C |
| C | The site is already supported by OpenCLI (`opencli list` / its docs), and needs a login | Thin OpenCLI wrapper, logged in through the Agent Reach browser | `optional` or `experimental` | §2B |
| D | A maintained CLI tool (pip or npm) already does it | Add the tool to `runtime/tools.py` `TOOLS`, run it with `agent_reach.runtime.run` helpers | `optional` | read `bilibili.py` / `boss.py` |
| E | Only plain public HTML pages | Don't write a channel. The built-in `web` channel (`agent-reach read <url>`) already reads them. Tell the human and stop, unless they want structured fields the page provides. Then use A with careful HTML parsing (stdlib `html.parser` / `re` only). |

Check quickly from the shell, for example `curl -s 'https://hacker-news.firebaseio.com/v0/item/1.json'`.
Write down for each action: the endpoint URL, the parameters, and which response fields map to
`title / url / author / published_at / text`.

Not allowed in any approach:

- Reading the user's own browser cookie database, or logging in for the user. Logins happen only in the Agent Reach browser, done by the human (`agent-reach login <site>`).
- Getting around CAPTCHAs, paywalls or anti-bot checks, or ignoring a site's ToS or robots rules for automated access.
- New runtime dependencies in `pyproject.toml`. Use the standard library. Upstream CLIs go in `runtime/tools.py`.
- Installing anything globally, or storing anything outside `~/.agent-reach/`.

---

## 2. Write the channel

Create `agent_reach/channels/<name>.py`. `<name>` is lowercase ASCII with no spaces (`hackernews`, `stackoverflow`).
Use the same name for the class prefix, the CLI name and the file name.

### Contract in one screen

- `name`, `description` (short, shown in `agent-reach channels`), `level`.
- `can_handle(url) -> bool`: **must** use `host_matches(url, "example.com", ...)`. Never use substring checks.
- `actions`: a tuple of `Action(name, help, params, backends, live_test=..., timeout=None, public_web=())`.
  - `params`: a tuple of `Param(name, help, required=True, type=str, default=None)`.
  - `backends`: **ordered** `(label, method_name)` pairs. If one fails with a retryable error, the next is tried.
  - `live_test`: real parameters `agent-reach check` will run. A backend passes when it returns ≥1 item. Pick stable content (an old, famous item id), never something that changes or gets deleted.
  - `public_web=("example.com/",)`: optional. The dispatcher first tries a site-scoped web search/read for this action. Use it on login-required channels so they still give partial results without a login.
- If there is a `read` action, its parameter **must** be named `target` (`agent-reach read <url>` calls `read` with `{"target": url}`). Accept both a full URL and a bare id where that makes sense.
- Backend methods are called as `method(timeout=<seconds>, **params)`. Signature: `def _api_x(self, *, foo: str, limit: int, timeout: float) -> list:`
- Return a `list` of `make_item(title=, url=, author=, published_at=, text=, raw=)`. Use ISO-8601 UTC for `published_at` (`unix_to_iso` for unix times). Put the upstream object in `raw`.
- Errors: raise `ReachError(CODE, message, hint=...)`:
  `BAD_INPUT` (bad arguments), `NOT_FOUND` (no such item), `NEED_LOGIN`, `NEED_SETUP`, `RATE_LIMITED`, `TIMEOUT`, `UPSTREAM_BROKEN`.
  Plain `urllib` exceptions such as HTTP 404 and 429 or timeouts are classified for you. Only raise when you know more than the exception does.
  Hints are read by agents. They **must never tell the agent to log in for the user**.
- Validate inputs: ids with a regex, `limit` clamped (e.g. `max(1, min(limit, 50))`), and every user value passed through `urllib.parse.urlencode` / `quote`, never pasted raw into a URL.

### 2A. Public API template

```python
# -*- coding: utf-8 -*-
"""Example — public API channel for <what it covers>."""

import json
import re
from urllib.parse import urlencode, urlsplit

from agent_reach.runtime.result import BAD_INPUT, NOT_FOUND, ReachError, make_item, unix_to_iso
from agent_reach.runtime.run import http_request
from agent_reach.utils.url import host_matches

from .base import Action, Channel, Param

_API = "https://api.example.com"
_MAX_BYTES = 2 * 1024 * 1024
_ID_RE = re.compile(r"^\d{1,12}$")


def _get_json(path: str, timeout: float, **query) -> object:
    url = f"{_API}{path}" + (f"?{urlencode(query)}" if query else "")
    parsed = urlsplit(url)
    if parsed.scheme != "https" or parsed.hostname != "api.example.com":
        raise ReachError(BAD_INPUT, "refusing a non-Example URL")
    return json.loads(http_request(url, timeout=timeout, max_bytes=_MAX_BYTES).decode("utf-8"))


def _parse_id(target: str) -> str:
    """Accept a bare id or an example.com item URL."""
    value = str(target).strip()
    if _ID_RE.match(value):
        return value
    if host_matches(value, "example.com"):
        match = re.search(r"/item/(\d{1,12})", urlsplit(value).path)
        if match:
            return match.group(1)
    raise ReachError(BAD_INPUT, f"not an Example item link or id: {target}")


def _item(obj: dict, text: str | None = None) -> dict:
    return make_item(
        title=obj.get("title"),
        url=obj.get("url") or f"https://example.com/item/{obj.get('id')}",
        author=obj.get("author"),
        published_at=unix_to_iso(obj.get("created")),
        text=text if text is not None else obj.get("summary"),
        raw=obj,
    )


class ExampleChannel(Channel):
    name = "example"
    description = "Example 帖子、评论和用户"   # short; Chinese or English
    level = "default"

    actions = (
        Action(
            "search",
            "Search Example",
            (
                Param("query", "what to search for"),
                Param("limit", "max results", required=False, type=int, default=10),
            ),
            (("example-api", "_api_search"),),
            live_test={"query": "python", "limit": 3},
        ),
        Action(
            "read",
            "Read an item and its comments",
            (Param("target", "item link or id"),),
            (("example-api", "_api_read"),),
            live_test={"target": "https://example.com/item/1"},
        ),
    )

    def can_handle(self, url: str) -> bool:
        return host_matches(url, "example.com")

    def _api_search(self, *, query: str, limit: int, timeout: float) -> list:
        if not query.strip():
            raise ReachError(BAD_INPUT, "query must not be empty")
        limit = max(1, min(int(limit), 50))
        data = _get_json("/search", timeout, q=query, n=limit)
        hits = data.get("hits", []) if isinstance(data, dict) else []
        return [_item(h) for h in hits[:limit]]

    def _api_read(self, *, target: str, timeout: float) -> list:
        item_id = _parse_id(target)
        data = _get_json(f"/items/{item_id}", timeout)
        if not isinstance(data, dict) or not data.get("id"):
            raise ReachError(NOT_FOUND, f"Example item not found: {item_id}")
        lines = [data.get("body") or ""]
        for c in data.get("comments", []):
            lines.append(f"\n@{c.get('author', '')}: {c.get('body', '')}")
        return [_item(data, text="\n".join(lines).strip())]
```

### 2B. Logged-in site through OpenCLI

Only when OpenCLI already has commands for the site. Run `opencli <site> --help` to see them. Template, as in `facebook.py`:

```python
from ._opencli_site import OpenCLISiteChannel
from .base import Action, Param


class ExampleChannel(OpenCLISiteChannel):
    name = "example"
    description = "Example 帖子和主页"
    site = "example"                         # the OpenCLI site name
    domains = ("example.com",)
    usage = "opencli example search/profile -f yaml"
    login_hint = "example.com"
    login_cookie = ""                        # name of a cookie set only when logged in, if known
    level = "experimental"                   # "optional" once it has been stable for a while
    login_url = "https://example.com/login"

    actions = (
        Action(
            "search", "Search Example",
            (Param("query", "what to search for"),
             Param("limit", "max results", required=False, type=int, default=5)),
            (("opencli", "_opencli_search"),),
            live_test={"query": "openai", "limit": 2},
            public_web=("example.com/",),
        ),
    )

    def _opencli_search(self, *, query: str, limit: int, timeout: float) -> list:
        return self._opencli(["search", query, "--limit", str(limit)], timeout)[:limit]
```

`tools = ("opencli",)` and `prereqs = ("node", "chrome")` are inherited. Don't add login logic of your own.

### 2C. Sites needing an API key

Follow `xiaoyuzhou.py`:

1. Register the key in `agent_reach/runtime/manage.py` → `CONFIG_KEYS` (CLI name → config name, e.g. `"example-key": "example_api_key"`), and add it to the `configure` usage line in `agent_reach/runtime/cli.py`.
2. In the channel, set `needs_key = "example-key"` and `logout_keys = ("example_api_key",)`.
3. Add `setup_problems()`:
   ```python
   def setup_problems(self):
       if os.environ.get("EXAMPLE_API_KEY") or Config(read_only=True).get("example_api_key"):
           return []
       return ["no Example API key: get one at <signup page>, then `agent-reach configure example-key`"]
   ```
4. Read the key the same way inside the backend (`from agent_reach.config import Config`). Never print, log or commit the key.

---

## 3. Register it

In `agent_reach/channels/__init__.py`, import the class and add an instance to `ALL_CHANNELS`
**before `WebChannel()`**. `web` must stay last because it is the catch-all reader.

Optional, but recommended, in `agent_reach/runtime/onboarding.py`: add the channel to `_DISPLAY_NAMES`, `_QUICK_ACCESS`
and `_PUBLIC_ACCESS` (Chinese text, same style as the neighbouring entries). Without them, generic fallbacks are shown.

---

## 4. Tests (required)

Create `tests/test_<name>_channel.py`. **No network in unit tests.** Monkeypatch the module's fetch function.

```python
import pytest

from agent_reach.channels import example as mod
from agent_reach.channels import get_channel
from agent_reach.runtime.result import BAD_INPUT, ReachError


def test_registered():
    ch = get_channel("example")
    assert ch is not None and ch.level in {"default", "optional", "experimental"}


@pytest.mark.parametrize("url,ok", [
    ("https://example.com/item/1", True),
    ("https://www.example.com/item/1", True),
    ("https://example.com.evil.test/item/1", False),
    ("https://example.com@evil.test/", False),
    ("ftp://example.com/item/1", False),
])
def test_can_handle(url, ok):
    assert get_channel("example").can_handle(url) is ok


def test_parse_id():
    assert mod._parse_id("123") == "123"
    assert mod._parse_id("https://example.com/item/123") == "123"
    with pytest.raises(ReachError) as err:
        mod._parse_id("https://evil.test/item/123")
    assert err.value.code == BAD_INPUT


def test_read_maps_fields(monkeypatch):
    fake = {"id": 1, "title": "Hello", "author": "pg", "created": 1160418111,
            "body": "text", "comments": [{"author": "a", "body": "hi"}]}
    monkeypatch.setattr(mod, "_get_json", lambda path, timeout, **q: fake)
    [item] = get_channel("example")._api_read(target="1", timeout=5)
    assert item["title"] == "Hello" and item["author"] == "pg"
    assert item["published_at"].endswith("Z") and "@a: hi" in item["text"]
```

Cover at least: registration, `can_handle` including lookalike and userinfo URLs, id or URL parsing, field mapping
for each action, the `NOT_FOUND` path, and that `limit` is respected.
If `tests/test_channel_contracts.py` has a `url_samples` dict, add a sample URL for your channel.

---

## 5. Docs

- `README.md` (Chinese) and `docs/README_en.md`: add one row to the "Supported platforms" table (channel, level, what it can do, what it needs).
- `llms.txt`: add the name to the matching level line.
- `CHANGELOG.md`: under the unreleased/top section, add a plain-language user summary line (Chinese + English) and a technical line.

---

## 6. Verify

```bash
.venv/bin/pytest -q
.venv/bin/ruff check agent_reach tests
.venv/bin/mypy agent_reach

# Live checks (needs network; login-based channels need the human to log in first)
.venv/bin/agent-reach channels | grep <name>
.venv/bin/agent-reach add <name>            # optional/experimental channels only
.venv/bin/agent-reach check <name> --text
.venv/bin/agent-reach <name> search "python" --limit 3
.venv/bin/agent-reach read "<a real item URL>"
```

The output is one JSON envelope: `{ok, channel, action, backend, items, meta, error}`. Check that `ok` is true and the
items have real titles, URLs and text. Then try a bad id and a nonexistent item, and confirm you get `BAD_INPUT` /
`NOT_FOUND` rather than a traceback.

If your sandbox can't reach the site, or the channel needs a login, say so in the report. Ask the human to run
`agent-reach check <name> --text` on their machine, and don't claim it passed.

---

## 7. Definition of done

- [ ] New file `agent_reach/channels/<name>.py`, registered before `WebChannel()`.
- [ ] `can_handle` uses `host_matches`, and the lookalike tests pass.
- [ ] Every action has a stable `live_test`. `read` (if present) takes `target`.
- [ ] Inputs validated, `limit` clamped, user values URL-encoded, responses size-capped, only the site's own HTTPS host contacted.
- [ ] No new `pyproject.toml` dependencies, no global installs, nothing stored outside `~/.agent-reach/`, no credentials in code, tests or logs.
- [ ] `tests/test_<name>_channel.py` added. `pytest`, `ruff`, `mypy` all pass.
- [ ] README table (both languages), `llms.txt`, `CHANGELOG.md` updated.
- [ ] `agent-reach check <name> --text` output captured, or clearly marked as not run and why.
- [ ] One focused commit, message in English, e.g. `feat(channels): add hackernews channel (search, read, user)`.

## 8. Report back to the human

Reply briefly with:

1. Which approach (A–E) you used, and why.
2. The actions added, with one example command each.
3. Test, ruff and mypy results, and the `check --text` output (or why it wasn't run).
4. Known limits, e.g. "comments limited to the first page", "search needs login".
5. Anything the human must do: `agent-reach add <name>`, `agent-reach login <name>`, or set an API key.

### Repeating for several sites

One site per run (or per commit). Run all of steps 1–8 for each site, and keep the test suite green between sites.
