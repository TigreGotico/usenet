# Posting
<!-- agent-hint
covers: what UsenetServer.post sends
source: usenet/server_entry.py:UsenetServer.post
generated: no
verify: python3 -c 'import re,sys,io,contextlib,nntplib,unittest.mock as m;t=open("docs/posting.md").read();P=[];N=m.MagicMock();L=lambda *a:("",type("I",(),dict(lines=list(a))));N.getwelcome.return_value="200 ready (posting ok)";N.getcapabilities.return_value=dict(VERSION=["2"],POST=[]);N.group.return_value=("",1,7,7,"g");N.head.return_value=L(b"Subject: Regex",b"From: alice@example.org",b"Date: Thu, 29 May 2025 14:30:00 GMT");N.body.return_value=L(b"The re module matches patterns.");N.post.side_effect=lambda b:P.append(b.decode().replace("\r",""));nntplib.NNTP=lambda *a,**k:N;f=io.StringIO();r=contextlib.redirect_stdout(f);r.__enter__();[exec(c,{}) for c in re.findall("```python\n(.*?)```",t,re.S)];r.__exit__(None,None,None);sys.exit([f.getvalue() or P[-1]+"\n"]!=re.findall("```text\n(.*?)```",t,re.S) or False)'
see: servers.md
-->

`post(text, subject, group, from_address=None, headers=None)` sends one article.

## Example

```python
from usenet import UsenetServer

with UsenetServer("news.example.org", user="name", pswd="password") as server:
    server.post("The message body.", subject="Test", group="misc.test,alt.test",
                headers={"Reply-To": "me@example.org"})
```

The library sends this text:

```text
Reply-To: me@example.org
Subject: Test
Newsgroups: misc.test,alt.test
From: Anonymous User <anonymous@example.com>

The message body.
```

## Headers

| Header | Value |
| :--- | :--- |
| `Subject` | `subject`. It replaces a value in `headers`. |
| `Newsgroups` | `group`, with commas between several groups. It replaces a value in `headers`. |
| `From` | `from_address`, else `headers["From"]`, else `Anonymous User <anonymous@example.com>`. |
| Other | As in `headers`. |

The library sends UTF-8 bytes and adds no `Content-Type` header.
It does not check the values: a line break in `subject` or in a header value adds a header line.
Remove line breaks from text that you get from another person.

## What "anonymous" does not mean

The default `From` value hides no identity. The server sees your IP address and your login,
and it can put information about your connection in the article headers.
For anonymity you need another layer, such as Tor or a remailer. This library does not provide one.

---
[← Prev](reading.md) · [Home](index.md) · [Next →](servers.md)
