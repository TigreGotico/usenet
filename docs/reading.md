# Reading
<!-- agent-hint
covers: how to fetch articles and what each field holds
source: usenet/server_entry.py, usenet/article_entry.py
generated: no
verify: python3 -c 'import re,sys,subprocess;t=open("docs/reading.md").read();p=re.findall("```python\n(.*?)```\n\n```text\n(.*?)```",t,re.S);sys.exit(not p or any(subprocess.run([sys.executable,"-c",c],capture_output=True,text=True,cwd=__import__("tempfile").mkdtemp()).stdout!=o for c,o in p))'
see: posting.md
-->

This page shows how to fetch articles and read their fields.

## Example

An `Article` can be built from lines, with no server.

```python
from usenet import Article

article = Article("<1@example.org>",
                  headers=["From: alice@example.org", "Subject: Regex",
                           "Date: Thu, 29 May 2025 14:30:00 GMT", "Content-Language: en"],
                  body=["The re module", "matches patterns."])
print(article.subject, "|", article.author, "|", article.language)
print(article.date.isoformat())
print(article.text)
```

```text
Regex | alice@example.org | en
2025-05-29T14:30:00+00:00
The re module
matches patterns.
```

## Methods

| Method | Command | Result |
| :--- | :--- | :--- |
| `get_articles(group, limit=10)` | `GROUP` | The newest article numbers of the group, newest first. |
| `get_new_news(group, since=None)` | `NEWNEWS` | Articles since a `date` or a `timedelta`. The default is 5 days. |
| `get_article(article_id)` | `ARTICLE` | One article, or `None`. |
| `get_groups()` | `LIST` | `(response, groups)`; each group is `(name, last, first, flag)`. |
| `get_new_groups(since=None)` | `NEWGROUPS` | `(response, groups)` since a date. |

Many public servers disable `NEWNEWS`. Then `get_new_news` returns an empty list. Use `get_articles`.

`get_article` returns an article with headers and an **empty** `text`.

## Fields

`article_id`, `headers`, `subject`, `author`, `date`, `language` and `text`.
An article from `get_articles` or `get_new_news` downloads its headers and body when you first read them.
**Read them inside the `with` block.** After the block, a field that is not downloaded raises `AttributeError`.

A cancelled or expired article has empty fields.

## Limits

- The library does not decode MIME parts or encoded header words.
- A body line that is not UTF-8 becomes `<failed to decode line, binary data?>`.

---
[← Prev](connecting.md) · [Home](index.md) · [Next →](posting.md)
