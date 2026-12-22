# Servers
<!-- agent-hint
covers: the bundled server list and the directory scrapers
source: usenet/known_servers.py, usenet/data/servers.json, usenet/scrappers/
generated: no
verify: python3 -c 'import re,sys,subprocess;t=open("docs/servers.md").read();p=re.findall("```python\n(.*?)```\n\n```text\n(.*?)```",t,re.S);sys.exit(not p or any(subprocess.run([sys.executable,"-c",c],capture_output=True,text=True,cwd=__import__("tempfile").mkdtemp()).stdout!=o for c,o in p))'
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
