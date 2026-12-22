# Dataset
<!-- agent-hint
covers: how dataset.py turns a newsgroup into a JSONL file
source: dataset.py, usenet/models.py
generated: no
verify: python dataset.py -h >/dev/null && test $(grep -o 'dataset[.]py [a-z.]*' docs/dataset.md | wc -l) -ge 1
see: index.md
-->

`dataset.py`, in the repository, writes one JSON line for each article of a group.

## Example

This command connects to a server. `--user` and `--password` go over the network unencrypted.

```bash
python dataset.py comp.lang.python --server news.neodome.net --days 30 --limit 100 --out corpus.jsonl
```

## Options

| Option | Default | Effect |
| :--- | :--- | :--- |
| `group` | required | Newsgroup name. |
| `--server` | `news.eternal-september.org` | Server. The bundled list records that this one needs an account. |
| `--days` | `30` | How far back to read. |
| `--limit` | none | Stop after this number of articles. |
| `--user`, `--password` | none | Login. |
| `--out` | `-` | Output file. `-` is standard output. |

The script uses `NEWNEWS`. A server that disables it gives `harvested 0 articles`.
It skips articles with an empty body.

## Fields

The fields of [`ArticleRecord`](data-model.md#articlerecord). Remove duplicates by `message_id`.
Quoted lines and signatures stay in `text`. The script does not keep `References` or `In-Reply-To`.

## Before you publish a corpus

`author` and `text` can hold names and e-mail addresses of real people.
Check the terms of the server and the law that applies to personal data.

---
[← Prev](api-reference.md) · [Home](index.md)
