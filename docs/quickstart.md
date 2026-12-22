# Quickstart
<!-- agent-hint
covers: how to read recent articles of a group and post a test article
source: usenet/server_entry.py
generated: no
verify: python3 -c 'import re,sys,io,contextlib,nntplib,unittest.mock as m;t=open("docs/quickstart.md").read();P=[];N=m.MagicMock();L=lambda *a:("",type("I",(),dict(lines=list(a))));N.getwelcome.return_value="200 ready (posting ok)";N.getcapabilities.return_value=dict(VERSION=["2"],POST=[]);N.group.return_value=("",1,7,7,"g");N.head.return_value=L(b"Subject: Regex",b"From: alice@example.org",b"Date: Thu, 29 May 2025 14:30:00 GMT");N.body.return_value=L(b"The re module matches patterns.");N.post.side_effect=lambda b:P.append(b.decode().replace("\r",""));nntplib.NNTP=lambda *a,**k:N;f=io.StringIO();r=contextlib.redirect_stdout(f);r.__enter__();[exec(c,{}) for c in re.findall("```python\n(.*?)```",t,re.S)];r.__exit__(None,None,None);sys.exit([f.getvalue() or P[-1]+"\n"]!=re.findall("```text\n(.*?)```",t,re.S) or len(P)!=1 or "Newsgroups: misc.test\n" not in P[0])'
see: connecting.md
-->

Read the recent articles of a group, then post a test article. These examples need a server on the network.

## Read a group

```python
from usenet import UsenetServer

with UsenetServer("news.neodome.net", timeout=15) as server:
    for article in server.get_articles("comp.lang.python", limit=5):
        print(article.subject, "-", article.author, "-", article.date)
        print(article.text[:200])
```

For each article, the output has this form:

```text
Regex - alice@example.org - 2025-05-29 14:30:00+00:00
The re module matches patterns.
```

The bundled list records that `news.neodome.net` allows a read with no account.

## Post a test article

```python
from usenet import UsenetServer

with UsenetServer("paganini.bofh.team", timeout=20) as server:
    server.post("Test from the usenet library. Please ignore.",
                subject="usenet test", group="misc.test")
```

A post is public, and servers copy it to other servers. Post tests to `misc.test` or `alt.test` only.

## Scripts

The [`examples/`](https://github.com/TigreGotico/usenet/tree/dev/examples) directory of the repository has more scripts.

| Script | Needs a server |
| :--- | :--- |
| `article_fields.py`, `harvest_corpus.py`, `find_servers.py` | no |
| `get_news.py`, `browse_live.py`, `read_groups.py`, `search_subject.py`, `server_capabilities.py` | yes |
| `probe_servers.py` | yes, a long list of servers |
| `post_test.py`, `posting.py` | yes, and they publish an article |

## Steps

1. Pick a server from the [bundled list](servers.md).
2. Open it with `with UsenetServer(host) as server:`.
3. Read all the fields that you need inside the block.

---
[Home](index.md) · [Next →](connecting.md)
