# usenet documentation
<!-- agent-hint
covers: the reading order of the docs and one line for each page
source: docs/
generated: no
verify: diff <(ls docs/*.md | grep -v index.md | xargs -n1 basename | sort) <(grep -o '([a-z0-9_-]*\.md)' docs/index.md | tr -d '()' | sort -u) && python3 -c 'import re,sys,ast,subprocess,tempfile;f="docs/index.md";t=open(f).read();b=re.findall("```python\n(.*?)```(?:\n\n```text\n(.*?)```)?",t,re.S);I=lambda c:exec(compile(ast.Module([n for n in ast.parse(c).body if isinstance(n,(ast.Import,ast.ImportFrom))],[]),f,"exec"));[I(c) for c,o in b];sys.exit(not any(o for c,o in b) or any(subprocess.run([sys.executable,"-c",c],capture_output=True,text=True,cwd=tempfile.mkdtemp()).stdout!=o for c,o in b if o))'
see: ../README.md
-->

`usenet` reads and posts Usenet articles from Python.

The package ships **8 public servers**, and 2 of them accept a post with no account.

## Quickstart

```bash
uv pip install --prerelease=allow usenet
```

```python
from usenet import load_server_records

records = load_server_records()
print(len(records), sum(bool(r.anon_read) for r in records), sum(bool(r.anon_post) for r in records))
```

```text
8 7 2
```

## Pages

| Page | What you get there |
| :--- | :--- |
| [Quickstart](quickstart.md) | Read a group and post a test article. |
| [Connecting](connecting.md) | Login, timeouts, capabilities and failed connections. |
| [Reading](reading.md) | Fetch articles and their fields. |
| [Posting](posting.md) | What a post sends. |
| [Servers](servers.md) | The bundled list and the directory scrapers. |
| [No-account access](no-account.md) | Servers that need no account, and the probe. |
| [Data model](data-model.md) | `ServerRecord` and `ArticleRecord`. |
| [API reference](api-reference.md) | Each public symbol. |
| [Dataset](dataset.md) | Harvest a group into JSONL. |

The [remailers](https://github.com/TigreGotico/remailers) package uses `usenet` for anonymous messages.
