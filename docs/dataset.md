# Dataset
<!-- agent-hint
covers: how dataset.py turns a newsgroup into a JSONL file
source: dataset.py, usenet/models.py
generated: no
verify: python3 -c 'import re,sys,dataset,contextlib,io,argparse,unittest.mock as m;t=open("docs/dataset.md").read();A=argparse.ArgumentParser;P=[];A.parse_args=(lambda o:lambda s,a=None:(P.append(s),o(s,a))[1])(A.parse_args);S=[];dataset.harvest=lambda *a,**k:(S.append((a,k)),iter(()))[1];c=re.findall("```bash\npython dataset.py (.*?)\n```",t,re.S)[0].split();sys.stderr=io.StringIO();dataset.main([x if x!="corpus.jsonl" else "/dev/null" for x in c]);d={x:a.default for a in P[0]._actions for x in a.option_strings};R=re.findall(r"^\| `(--\w+)` \| (?:`(.*?)`|none) \|",t,re.M);sys.exit(not S or len(R)<4 or any(str(d[n] or "")!=v for n,v in R))' || exit 1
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

## Pick a group

| Hierarchy | Text |
| :--- | :--- |
| `comp.*` | Technical questions and answers, with much code. |
| `sci.*`, `soc.*`, `talk.*` | Long discussions. |
| `de.*`, `fr.*`, `nl.*`, `pt.*` | Text in one national language. Many articles have no `Content-Language` header, so check the language. |
| `news.*` | Text about Usenet itself. |

Use text groups. The library does not decode binaries.

## Before you publish a corpus

`author` and `text` can hold names and e-mail addresses of real people.
Check the terms of the server and the law that applies to personal data.

---
[← Prev](api-reference.md) · [Home](index.md)
