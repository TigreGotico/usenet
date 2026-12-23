# usenet
<!-- agent-hint
covers: what the library does, how to install it, and one offline example
source: usenet/, pyproject.toml
generated: no
verify: python3 -c 'import re,sys,ast,subprocess,tempfile;f="README.md";t=open(f).read();b=re.findall("```python\n(.*?)```(?:\n\n```text\n(.*?)```)?",t,re.S);I=lambda c:exec(compile(ast.Module([n for n in ast.parse(c).body if isinstance(n,(ast.Import,ast.ImportFrom))],[]),f,"exec"));[I(c) for c,o in b];sys.exit(not any(o for c,o in b) or any(subprocess.run([sys.executable,"-c",c],capture_output=True,text=True,cwd=tempfile.mkdtemp()).stdout!=o for c,o in b if o))'
see: docs/index.md
-->

`usenet` is a Python client that reads and posts Usenet articles over NNTP.
It also ships a list of public servers and turns articles into a text corpus.

> **Warning.** The library uses plain NNTP on port 119, with no TLS.
> Your login, password and posts cross the network unencrypted. See [Connecting](docs/connecting.md).

## Install

```bash
uv pip install --prerelease=allow usenet
```

It needs Python 3.9 or later. On Python 3.13 and later it installs `standard-nntplib`.

## Quickstart

This example needs no server. It lists the bundled servers that accept a post with no account.

```python
from usenet import load_server_records

for record in load_server_records():
    if record.anon_post:
        print(record.host, record.port)
```

```text
paganini.bofh.team 119
news.tcpreset.net 119
```

To read a group from a server, see [Quickstart](docs/quickstart.md).

## Documentation

| Page | What you get there |
| :--- | :--- |
| [Index](docs/index.md) | The reading order. |
| [Quickstart](docs/quickstart.md) | Read a group and post a test article. |
| [Connecting](docs/connecting.md) | Login, timeouts, capabilities and failed connections. |
| [Reading](docs/reading.md) | Fetch articles and their fields. |
| [Posting](docs/posting.md) | What a post sends. |
| [Servers](docs/servers.md) | The bundled list and the directory scrapers. |
| [No-account access](docs/no-account.md) | Servers that need no account, and the probe. |
| [Data model](docs/data-model.md) | `ServerRecord` and `ArticleRecord`. |
| [API reference](docs/api-reference.md) | Each public symbol. |
| [Dataset](docs/dataset.md) | Harvest a group into JSONL. |

## License

The `pyproject.toml` file states Apache-2.0.
