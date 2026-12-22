# Data model
<!-- agent-hint
covers: the fields of ServerRecord and ArticleRecord
source: usenet/models.py
generated: no
verify: python3 -c 'import re,sys,ast,subprocess,tempfile;f="docs/data-model.md";t=open(f).read();b=re.findall("```python\n(.*?)```(?:\n\n```text\n(.*?)```)?",t,re.S);I=lambda c:exec(compile(ast.Module([n for n in ast.parse(c).body if isinstance(n,(ast.Import,ast.ImportFrom))],[]),f,"exec"));[I(c) for c,o in b];sys.exit(not any(o for c,o in b) or any(subprocess.run([sys.executable,"-c",c],capture_output=True,text=True,cwd=tempfile.mkdtemp()).stdout!=o for c,o in b if o))'
see: api-reference.md
-->

Two frozen dataclasses hold a server entry and a stored article.

## Example

```python
import json
from dataclasses import asdict
from usenet import Article, ArticleRecord, ServerRecord

article = Article("<1@example.org>",
                  headers=["From: a@example.org", "Subject: Lists",
                           "Date: Fri, 30 May 2025 10:00:00 GMT"],
                  body=["A list comprehension."])
print(json.dumps(asdict(ArticleRecord.from_article(article, "comp.lang.python"))))
print(ServerRecord.from_dict({"host": "news.example.org", "post": True}))
```

```text
{"group": "comp.lang.python", "message_id": "<1@example.org>", "subject": "Lists", "author": "a@example.org", "date": "2025-05-30T10:00:00+00:00", "language": null, "text": "A list comprehension."}
ServerRecord(host='news.example.org', port=119, tls_port=None, post=True, anon_read=None, anon_post=True, auth='none', notes='')
```

## ServerRecord

| Field | Default | Content |
| :--- | :--- | :--- |
| `host` | required | Host name. |
| `port` | `119` | NNTP port. `to_server()` does not use it. |
| `tls_port` | `None` | TLS port of the server. The client does not use it. |
| `post` | `anon_post` | Same as `anon_post`, for old data. |
| `anon_read`, `anon_post` | `None` | Read or post with no account. |
| `auth` | `"none"` | Text that describes the login rule. |
| `notes` | `""` | Free text. |

## ArticleRecord

`group`, `message_id`, `subject`, `author`, `date` (ISO 8601 or `None`), `language` (or `None`) and `text`.

For an article from `get_articles`, `article_id` is the article number in the group, so `message_id` holds that
number. It is not unique between servers. `headers["Message-ID"]` holds the message ID.

---
[← Prev](no-account.md) · [Home](index.md) · [Next →](api-reference.md)
