# No-account access
<!-- agent-hint
covers: which bundled servers need no account and how to probe a server
source: usenet/probe.py, usenet/data/servers.json
generated: no
verify: python3 -c 'import re,sys,ast,subprocess,tempfile;f="docs/no-account.md";t=open(f).read();b=re.findall("```python\n(.*?)```(?:\n\n```text\n(.*?)```)?",t,re.S);I=lambda c:exec(compile(ast.Module([n for n in ast.parse(c).body if isinstance(n,(ast.Import,ast.ImportFrom))],[]),f,"exec"));[I(c) for c,o in b];sys.exit(not any(o for c,o in b) or any(subprocess.run([sys.executable,"-c",c],capture_output=True,text=True,cwd=tempfile.mkdtemp()).stdout!=o for c,o in b if o))'
see: data-model.md
-->

Many public servers allow a read with no account. Few accept a post with no account.
"No account" does not hide you: the server sees your IP address.

## The bundled flags

```python
from usenet import load_server_records

for r in load_server_records():
    print(f"{r.host:28} read={r.anon_read} post={r.anon_post}")
```

```text
paganini.bofh.team           read=True post=True
news.tcpreset.net            read=True post=True
news.neodome.net             read=True post=False
news.samoylyk.net            read=True post=False
freenews.netfront.net        read=True post=False
news.bbs.nz                  read=True post=False
news.dizum.net               read=True post=False
news.eternal-september.org   read=False post=False
```

These values are stored in the file. A server can change its policy, so probe it before you depend on it.

## Probe a server

This example connects to a server.

```bash
python -c 'from usenet import probe_server; print(probe_server("news.neodome.net"))'
```

`probe_server(host, try_post=False, post_group="misc.test", timeout=10)` returns a `ServerProbe` with
`connects`, `reads`, `posts`, `welcome`, `capabilities` and `error`, and the properties `anon_read` and `anon_post`.
`probe_many(hosts, ...)` probes a list.

> **Warning.** With `try_post=True`, the probe publishes a real article in `misc.test`. Do not run it in a loop.

---
[← Prev](servers.md) · [Home](index.md) · [Next →](data-model.md)
