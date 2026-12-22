# Connecting
<!-- agent-hint
covers: how a connection opens, what login sends and what a failed connection does
source: usenet/server_entry.py
generated: no
verify: python3 -c 'import re,sys;t=open("docs/connecting.md").read();b=re.findall("```python\n(.*?)```",t,re.S);[compile(c,"docs/connecting.md","exec") for c in b];[exec(l) for c in b for l in re.findall("^(?:from [a-z_.]+ import [^(\n]+|import [a-z_., ]+)$",c,re.M)];sys.exit(not b)'
see: reading.md
-->

`UsenetServer(url, user=None, pswd=None, timeout=3)` is one NNTP connection to port 119.

## Example

```python
from usenet import UsenetServer

with UsenetServer("news.example.org", user="name", pswd="password", timeout=10) as server:
    if server.alive:
        print(server.welcome_message)
        print(server.capabilities)
        print(server.can_post)
```

## Steps

1. Give a host name. The class has no option for the port or for TLS.
2. Give `user` and `pswd` if the server needs a login. The library logs in only when you give both.
3. Set `timeout` in seconds. The default is 3.
4. Check `server.alive` before you send a command.

## Security

The connection is plain NNTP. A person on the network path can read the password, the group names and the articles.
Do not use a password that you use for another service.
The server, and each person on the path, also sees your IP address.

## Failed connections

A failed connection does not raise. `alive` becomes `False`, and `ping()` returns `False`.
After that, `get_articles`, `get_new_news` and `get_article` raise `AttributeError`.

## can_post

`can_post` is `True` when the server lists `POST` in its capabilities. With no capability list, the value comes from
the server record, or from `(posting ok)` or `(no posting)` in the welcome message. It can be `None`.

## Without `with`

The first command opens the connection. Call `server.quit()` to close it.

---
[← Prev](quickstart.md) · [Home](index.md) · [Next →](reading.md)
