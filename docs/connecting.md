# Connecting
<!-- agent-hint
covers: how a connection opens, what login sends and what a failed connection does
source: usenet/server_entry.py
generated: no
verify: python3 -c 'import re,sys,io,contextlib,nntplib,unittest.mock as m;t=open("docs/connecting.md").read();P=[];N=m.MagicMock();L=lambda *a:("",type("I",(),dict(lines=list(a))));N.getwelcome.return_value="200 ready (posting ok)";N.getcapabilities.return_value=dict(VERSION=["2"],POST=[]);N.group.return_value=("",1,7,7,"g");N.head.return_value=L(b"Subject: Regex",b"From: alice@example.org",b"Date: Thu, 29 May 2025 14:30:00 GMT");N.body.return_value=L(b"The re module matches patterns.");N.post.side_effect=lambda b:P.append(b.decode().replace("\r",""));nntplib.NNTP=lambda *a,**k:N;f=io.StringIO();r=contextlib.redirect_stdout(f);r.__enter__();[exec(c,{}) for c in re.findall("```python\n(.*?)```",t,re.S)];r.__exit__(None,None,None);sys.exit([f.getvalue() or P[-1]+"\n"]!=re.findall("```text\n(.*?)```",t,re.S) or False)'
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

The output has this form:

```text
200 ready (posting ok)
{'VERSION': ['2'], 'POST': []}
True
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

When the connection is refused, times out, or gets an NNTP error, the library does not raise. `alive` becomes `False`,
and `ping()` returns `False`.
After that, `get_articles`, `get_new_news` and `get_article` raise `AttributeError`.

A server that accepts the connection and closes it at once makes `connect()`, `ping()` and the `with` statement raise
`EOFError`. Catch it when you try a list of servers.

## can_post

`can_post` is `True` when the server lists `POST` in its capabilities. With no capability list, the value comes from
the server record, or from `(posting ok)` or `(no posting)` in the welcome message. The library reads that text only
when you read `server.welcome_message`. Before that, `can_post` is `None`. Read `welcome_message` first.

## Without `with`

The first command opens the connection. Call `server.quit()` to close it.

---
[← Prev](quickstart.md) · [Home](index.md) · [Next →](reading.md)
