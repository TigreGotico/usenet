# usenet

An NNTP client, a bundled server list, a server probe and a corpus script.

## Map

- `usenet/server_entry.py`: connection, read and post.
- `usenet/article_entry.py`, `usenet/models.py`: articles and records.
- `usenet/data/servers.json`, `usenet/known_servers.py`: server list.
- `usenet/probe.py`, `usenet/scrappers/`: probe and directory scrapers.
- `dataset.py`: corpus script.
- `examples/`: scripts. Most connect to real servers.
- `test/`: offline pytest suite.
- `docs/`: user documentation, index in `docs/index.md`.

## Commands

```bash
uv venv && uv pip install --prerelease=allow -e '.[test]'
.venv/bin/pytest test/
```

## Rules

- No test and no docs check connects to a server or posts an article.
- Security statements say only what the code does: no TLS, and no anonymity.
- Do not edit `usenet/version.py`.
- Branch from `dev` and open the pull request to `dev`.
