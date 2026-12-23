# API reference
<!-- agent-hint
covers: each public symbol of the usenet package
source: usenet/__init__.py
generated: no
verify: python3 -c 'import re,sys,inspect,usenet;t=open("docs/api-reference.md").read();exec(re.findall("```python\n(.*?)```",t,re.S)[0]);N=re.findall(r"^\| `(\w+)` \| (?:`\((.*?)\)`)?",t,re.M)+re.findall(r"^\| `(\w+)\((.*?)\)`",t,re.M);G=lambda n:[k if p.default is inspect._empty else (k,p.default) for k,p in inspect.signature(getattr(usenet,n)).parameters.items()];D=lambda s:[(p.split("=")[0],eval(p.split("=")[1])) if "=" in p else p for p in s.split(", ") if p];M=re.findall(r"`(\w+)`",t.split("## UsenetServer members\n")[1].split("\n## Functions\n")[0]);u=usenet.UsenetServer("x");u._dead=True;sys.exit(len(N)<9 or any(D(s)!=G(n) for n,s in N if s or n in ("load_server_records",)) or any(not hasattr(u,x) for x in M if x not in ("True","POST")))'
see: dataset.md
-->

This page lists each name that `usenet` exports.

## Example

```python
from usenet import (UsenetServer, Article, ServerRecord, ArticleRecord, get_known_servers,
                    load_server_records, ServerProbe, probe_server, probe_many, __version__)
```

## Classes

| Name | Signature | Page |
| :--- | :--- | :--- |
| `UsenetServer` | `(url, user=None, pswd=None, timeout=3)` | [Connecting](connecting.md) |
| `Article` | `(article_id, headers=None, body=None, connection=None)`, `bind(connection)` | [Reading](reading.md) |
| `ServerRecord` | frozen dataclass, `from_dict(data)`, `to_server(timeout=5)` | [Data model](data-model.md) |
| `ArticleRecord` | frozen dataclass, `from_article(article, group)` | [Data model](data-model.md) |
| `ServerProbe` | frozen dataclass | [No-account access](no-account.md) |

## UsenetServer members

Methods: `connect`, `quit`, `ping`, `get_articles`, `get_new_news`, `get_article`, `get_groups`,
`get_new_groups`, `post`.
Attributes and properties: `url`, `timeout`, `user`, `password`, `connection`, `alive`, `welcome_message`,
`capabilities`, `can_post`. `alive` is `True` until a connection fails.

## Functions

| Name | Result |
| :--- | :--- |
| `load_server_records()` | List of `ServerRecord`. |
| `get_known_servers(validate=False, timeout=5)` | Iterator of `UsenetServer`. |
| `probe_server(host, try_post=False, post_group="misc.test", timeout=10)` | `ServerProbe`. |
| `probe_many(hosts, try_post=False, timeout=10)` | List of `ServerProbe`. |

---
[← Prev](data-model.md) · [Home](index.md) · [Next →](dataset.md)
