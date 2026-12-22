# Posting
<!-- agent-hint
covers: what UsenetServer.post sends
source: usenet/server_entry.py:UsenetServer.post
generated: no
verify: python3 -c 'import re,sys;t=open("docs/posting.md").read();b=re.findall("```python\n(.*?)```",t,re.S);[compile(c,"docs/posting.md","exec") for c in b];[exec(l) for c in b for l in re.findall("^(?:from [a-z_.]+ import [^(\n]+|import [a-z_., ]+)$",c,re.M)];sys.exit(not b)'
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
