# Quickstart
<!-- agent-hint
covers: how to read recent articles of a group and post a test article
source: usenet/server_entry.py
generated: no
verify: python3 -c 'import re,sys;t=open("docs/quickstart.md").read();b=re.findall("```python\n(.*?)```",t,re.S);[compile(c,"docs/quickstart.md","exec") for c in b];[exec(l) for c in b for l in re.findall("^(?:from [a-z_.]+ import [^(\n]+|import [a-z_., ]+)$",c,re.M)];sys.exit(not b)'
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

The bundled list records that `news.neodome.net` allows a read with no account.

## Post a test article

```python
from usenet import UsenetServer

with UsenetServer("paganini.bofh.team", timeout=20) as server:
    server.post("Test from the usenet library. Please ignore.",
                subject="usenet test", group="misc.test")
```

A post is public, and servers copy it to other servers. Post tests to `misc.test` or `alt.test` only.

## Steps

1. Pick a server from the [bundled list](servers.md).
2. Open it with `with UsenetServer(host) as server:`.
3. Read all the fields that you need inside the block.

---
[Home](index.md) · [Next →](connecting.md)
