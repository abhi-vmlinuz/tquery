# tquery 

<p align="center">
  <strong>Interactive terminal visualizer and query engine for JSON data.</strong>
</p>

<p align="center">
  <a href="https://github.com/abhi-vmlinuz/tquery/releases"><img src="https://img.shields.io/github/v/release/abhi-vmlinuz/tquery?style=flat-square&color=blue" alt="Release"></a>
  <a href="https://golang.org"><img src="https://img.shields.io/badge/Go-1.21+-00ADD8?style=flat-square&logo=go" alt="Go Version"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green?style=flat-square" alt="License"></a>
</p>

---

`tq` parses raw JSON streams, normalizes nested data structures, executes embedded `jq` filters natively, and renders clean ASCII/Unicode tables, hierarchical trees, and markdown exports.

```text
# Before: raw / jq pretty print
$ curl -s https://integrate.api.nvidia.com/v1/models | jq
{
  "data": [
    {
      "id": "01-ai/yi-large",
      "object": "model",
      "created": 735790403,
      "owned_by": "01-ai"
    },
    ...
  ]
}

# After: tq
$ curl -s https://integrate.api.nvidia.com/v1/models | tq -5
┼───────────┼───────────────────────────────────┼────────┼──────────┼
│ created   │ id                                │ object │ owned_by │
┼───────────┼───────────────────────────────────┼────────┼──────────┼
│ 735790403 │ 01-ai/yi-large                    │ model  │ 01-ai    │
│ 735790403 │ adept/fuyu-8b                     │ model  │ adept    │
│ 735790403 │ ai21labs/jamba-1.5-large-instruct │ model  │ ai21labs │
┼───────────┼───────────────────────────────────┼────────┼──────────┼
```

---

## Showcase

### 1. Tabular View & REST API Auto-Unwrapping
```bash
curl -s https://integrate.api.nvidia.com/v1/models | tq
```
<p align="center">
  <img src="assets/01_table_view.png" alt="Table View Demo" width="850">
</p>

### 2. Inbuilt Grep with Visual Match Highlighting (`-g`)
```bash
curl -s https://integrate.api.nvidia.com/v1/models | tq -g google
```
<p align="center">
  <img src="assets/02_grep_table_highlight.png" alt="Grep Table Highlight" width="850">
</p>

### 3. Case-Insensitive Search (`-gi`)
```bash
curl -s https://integrate.api.nvidia.com/v1/models | tq -gi DEEPSEEK
```
<p align="center">
  <img src="assets/03_grep_case_insensitive.png" alt="Case Insensitive Grep" width="850">
</p>

### 4. Path-Pruning Tree Grep on Kubernetes Manifests
```bash
sudo kubectl get pod tq-demo -n nexus-challenges -o json | tq -g nginx
```
<p align="center">
  <img src="assets/04_kubectl_tree_grep.png" alt="Kubectl Tree Grep" width="850">
</p>

### 5. Deep Path-Pruning on Docker Inspect Objects
```bash
docker inspect serene_cerf | tq -g port
```
<p align="center">
  <img src="assets/05_docker_inspect_tree_grep.png" alt="Docker Inspect Tree Grep" width="850">
</p>

### 6. Kubernetes JQ Projection to Formatted Table
```bash
sudo kubectl get pods -A -o json | tq '.items[] | {name: .metadata.name, namespace: .metadata.namespace, status: .status.phase}'
```
<p align="center">
  <img src="assets/06_kubectl_jq_table.png" alt="Kubectl JQ Table" width="850">
</p>

### 7. Multi-Pattern Search (`-g nginx -g running`)
```bash
sudo kubectl get pod tq-demo -n nexus-challenges -o json | tq -g nginx -g running
```
<p align="center">
  <img src="assets/07_kubectl_multi_pattern_grep.png" alt="Multi-Pattern Search" width="850">
</p>

---

## Features

- **Smart shape auto-detection** // automatically chooses table for flat datasets and tree for deeply nested objects (e.g. Docker, Kubernetes, Terraform)
- **Auto-unwrapping** // automatically unwraps standard REST API envelope keys (`data`, `items`, `results`, `models`, `records`) without manual querying
- **Path-pruning grep (`-g`)** // high-speed regex search across tables, and prunes hierarchical trees to only show the matching branch paths
- **Column projection (`-c, --columns`)** // cherry-pick columns from wide datasets without writing complex JQ projections
- **In-memory sorting (`-s, --sort`)** // instant numeric and alphabetic sorting on any column (ascending/descending)
- **Clipboard ingestion (`-cb, --clipboard`)** // inspect JSON directly from your system clipboard
- **Row limit flag (`-<number>`, `-l`)** // quick Unix-style row limiting (e.g. `tq -10` or `tq -l 5`)
- **Direct shape flags** // `--table`, `--tree`, `--json`, `--markdown`, `--csv`
- **Embedded jq engine** // native Go JQ query processing powered by `gojq`; no external `jq` binary required
- **Interactive TUI mode** (`-i`) // live JQ search prompt, vim modal navigation, row inspection drawer, and instant query clipboard export (`Ctrl+Y`)
- **Zero dependencies** // standalone, single static binary (`tq`, aliased to `tquery`)

---

## Installation

### From source (Go)

```bash
go install github.com/abhi-vmlinuz/tquery@latest
```

The binary installs as `tquery` into `$(go env GOPATH)/bin` (`~/go/bin` by default). Add that directory to `PATH` if you get `tquery: command not found`. The Make targets below also create the shorter `tq` alias; `go install` produces only `tquery`, so add one if you want it:

```bash
alias tq=tquery   # ~/.bashrc, ~/.zshrc, or ~/.config/fish/config.fish
```

To pick up a new tag the moment it is published, bypass the module proxy's cached version list:

```bash
GOPROXY=direct go install github.com/abhi-vmlinuz/tquery@latest
```

If you see `version constraints conflict ... module declares its path as: github.com/tquery/tquery`, the proxy served a release from before the repository rename. Pin the current tag instead:

```bash
go install github.com/abhi-vmlinuz/tquery@v0.1.3
```

`v0.1.2` and earlier declared the old module path and cannot be installed by module path at all — `v0.1.3` is the first installable tag.

### Build and install via Make

```bash
git clone https://github.com/abhi-vmlinuz/tquery.git
cd tquery

# System-wide installation (installs 'tq' with 'tquery' symlink)
sudo make install

# User-level installation (installs to ~/.local/bin and ~/.local/share/man)
make install-user
```

### Manual binary build

```bash
git clone https://github.com/abhi-vmlinuz/tquery.git
cd tquery
go build -ldflags="-s -w" -o tq main.go
sudo mv tq /usr/local/bin/
sudo ln -sf /usr/local/bin/tq /usr/local/bin/tquery
```

---

## Shell completions

Completions are available for Bash, Fish, and Zsh for both `tq` and `tquery`.

### Bash
```bash
sudo cp completions/tq.bash /etc/bash_completion.d/tq
```

### Fish
```bash
cp completions/tq.fish ~/.config/fish/completions/
```

### Zsh
```bash
cp completions/tq.zsh "${fpath[1]}/_tq"
```

---

## Quick start

**Pipe stdin directly**
```bash
curl -s https://integrate.api.nvidia.com/v1/models | tq
```

**Filter with single or multiple regex patterns (OR matching)**
```bash
curl -s https://integrate.api.nvidia.com/v1/models | tq -g 'deepseek' -g 'google'
```

**Strict matching (AND - require all patterns in each record)**
```bash
docker inspect my-container | tq -g 'nginx' -g 'running' --strict
```

**Path-pruning grep on complex DevOps objects (Docker / Kubernetes)**
```bash
docker inspect my-container | tq -g 'port'
kubectl get pod my-pod -o json | tq -g 'nginx'
```

**Invert match (exclude patterns)**
```bash
**Select specific columns (-c, --columns)**
```bash
curl -s https://integrate.api.nvidia.com/v1/models | tq -c id,owned_by,created
```

**Sort records by column (-s, --sort)**
```bash
curl -s https://integrate.api.nvidia.com/v1/models | tq -s created -10          # Ascending
curl -s https://integrate.api.nvidia.com/v1/models | tq -s -created -10         # Descending (leading -)
```

**Inspect directly from system clipboard (-cb, --clipboard)**
```bash
tq -cb
tq -cb -c id,status
```

**Limit output rows**
```bash
curl -s https://integrate.api.nvidia.com/v1/models | tq -10
```

**Query JSON with JQ filters**
```bash
cat data.json | tq '.data[] | {id, owned_by}'
```

**Convert JSON to a markdown table**
```bash
tq -f markdown '.users' users.json
```

**Hierarchical tree mode**
```bash
tq -f tree config.json
```

**Launch the interactive explorer**
```bash
tq -i payload.json
```

---

## TUI keybindings

When running in interactive mode (`tq -i`):

| Mode / Key | Action |
| --- | --- |
| **Filter Mode** | Type text into the live `jq >` prompt with real-time preview |
| `Esc` / `Enter` | Switch to **Navigation Mode** (unfocuses search bar) |
| `↑` / `↓` / `Ctrl+P` / `Ctrl+N` | Move table rows up / down while typing |
| **Nav Mode**: `j` / `k` / `↑` / `↓` | Navigate table rows or scroll tree/JSON viewports |
| **Nav Mode**: `g` / `G` | Jump to top / bottom of table or viewport |
| **Nav Mode**: `/` or `i` | Return to **Filter Mode** (focuses query prompt) |
| `Tab` | Switch view mode (`Table` → `Tree` → `JSON`) |
| `Enter` (Nav Mode) | Open deep inspect drawer showing complete nested JSON |
| `Esc` (in drawer) | Return to main view |
| `Ctrl+Y` | Copy current query to system clipboard |
| `Ctrl+C` / `q` | Quit |

---

## Documentation

- [CLI reference](docs/cli.md) — full flag documentation, format options, and exit codes
- [Interactive TUI guide](docs/tui.md) — live visualizer, view modes, and keybindings
- [Practical examples and pipelines](docs/examples.md) — DevOps, cloud API (GitHub, Docker, Kubernetes, AWS, LLM endpoints) workflows
- [Man page](man/tq.1) — UNIX Section 1 manual page

---

## License

Distributed under the [MIT License](LICENSE).
