# Servers
<!-- agent-hint
covers: the bundled server list and the directory scrapers
source: usenet/known_servers.py, usenet/data/servers.json, usenet/scrappers/
generated: no
verify: python3 -c 'import re,sys,ast,subprocess,tempfile;f="docs/servers.md";t=open(f).read();b=re.findall("```python\n(.*?)```(?:\n\n```text\n(.*?)```)?",t,re.S);I=lambda c:exec(compile(ast.Module([n for n in ast.parse(c).body if isinstance(n,(ast.Import,ast.ImportFrom))],[]),f,"exec"));[I(c) for c,o in b];sys.exit(not any(o for c,o in b) or any(subprocess.run([sys.executable,"-c",c],capture_output=True,text=True,cwd=tempfile.mkdtemp()).stdout!=o for c,o in b if o))'
see: no-account.md
-->

The package ships a list of public text servers in `usenet/data/servers.json`.

## Example

```python
from usenet import load_server_records, get_known_servers

record = load_server_records()[0]
print(record.host, record.port, record.tls_port)

server = record.to_server(timeout=10)       # not connected
print(type(server).__name__, server.url)
print(next(get_known_servers()).url)
```

```text
paganini.bofh.team 119 563
UsenetServer paganini.bofh.team
paganini.bofh.team
```

## The two functions

| Function | Yields |
| :--- | :--- |
| `load_server_records()` | A list of [`ServerRecord`](data-model.md). Use it to read the flags. |
| `get_known_servers(validate=False, timeout=5)` | `UsenetServer` objects. With `validate=True`, only the servers that answer. |

`tls_port` is information only. The client does not use TLS.

## Refresh the list

The file does not refresh itself, and the repository has no script that writes it.

1. Get candidate hosts, for example from the scrapers below.
2. [Probe each host](no-account.md#probe-a-server) one time.
3. Edit `usenet/data/servers.json`: set `anon_read` and `anon_post` from the probe, and `post` to the same value as
   `anon_post`. Write the login rule in `auth`.
4. Run the tests: `pytest test/test_known_servers.py`.

## Directory scrapers

`usenet.scrappers` has `get_elfqrin`, `get_balocs_list`, `get_nyx`, `get_usenettools_isp`, `get_sok`,
`get_alibis` and `get_canue`. Each one reads an old web directory and yields `UsenetServer` objects.

```bash
uv pip install --prerelease=allow 'usenet[scrape]'
```

The scrapers need this extra, which installs `unblock_requests`. Without it they need `requests`,
which the package does not install. With the extra, a dead site can load from the Internet Archive.

`validate` is `True` by default: the scraper connects to each host and yields the hosts that answer.
Run a scraper one time to find candidates. The bundled list does not depend on those sites.

---
[← Prev](posting.md) · [Home](index.md) · [Next →](no-account.md)
