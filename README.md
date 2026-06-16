# haokan

Haokan Video (好看视频) content from the terminal

`haokan` is a single pure-Go binary. It reads public haokan data
over plain HTTPS, shapes it into clean records, and prints output that pipes
into the rest of your tools. No API key, nothing to run alongside it.

The same package is also a [resource-URI driver](#use-it-as-a-resource-uri-driver),
so a host program like [ant](https://github.com/tamnd/ant) can address
haokan as `haokan://` URIs.

## Install

```bash
go install github.com/tamnd/haokan-cli/cmd/haokan@latest
```

Or grab a prebuilt binary from the [releases](https://github.com/tamnd/haokan-cli/releases), or run
the container image:

```bash
docker run --rm ghcr.io/tamnd/haokan:latest --help
```

## Usage

```bash
haokan page <path>                      # fetch one page as a record
haokan page <path> -o json              # as JSON, ready for jq
haokan page <path> --template '{{.Body}}'  # just the readable body text
haokan links <path>                     # the pages it links to, one per line
haokan --help                           # the whole command tree
```

Every command shares one output contract: `-o table|json|jsonl|csv|tsv|url|raw`,
`--fields` to pick columns, `--template` for a custom line, and `-n` to limit.
The default adapts to where output goes (a table on a terminal, JSONL in a
pipe), so the same command reads well by hand and parses cleanly downstream.

This is a fresh scaffold. It ships one example resource type, `page`, wired end
to end. Model the real haokan records in `haokan/` and declare their
operations in `haokan/domain.go`; each one becomes a command, an HTTP
route, and an MCP tool at once.

## Serve it

The same operations are available over HTTP and as an MCP tool set for agents,
with no extra code:

```bash
haokan serve --addr :7777    # GET /v1/page/<path>  returns NDJSON
haokan mcp                   # speak MCP over stdio
```

## Use it as a resource-URI driver

`haokan` registers a `haokan` domain the way a program registers a
database driver with `database/sql`. A host enables it with one blank import:

```go
import _ "github.com/tamnd/haokan-cli/haokan"
```

Then [ant](https://github.com/tamnd/ant) (or any program that links the package)
dereferences `haokan://` URIs without knowing anything about haokan:

```bash
ant get haokan://page/<path>   # fetch the record
ant cat haokan://page/<path>   # just the body text
ant ls  haokan://page/<path>   # the pages it links to, each addressable
ant url haokan://page/<path>   # the live https URL
```

## Development

```
cmd/haokan/   thin main: hands cli.NewApp to kit.Run
cli/                 assembles the kit App from the haokan domain
haokan/                the library: HTTP client, data models, and domain.go (the driver)
docs/                tago documentation site
```

```bash
make build      # ./bin/haokan
make test       # go test ./...
make vet        # go vet ./...
```

## Releasing

Push a version tag and GitHub Actions runs GoReleaser, which builds the
archives, Linux packages, the multi-arch GHCR image, checksums, SBOMs, and a
cosign signature:

```bash
git tag v0.1.0
git push --tags
```

The Homebrew and Scoop steps self-disable until their tokens exist, so the first
release works with no extra secrets.

## License

Apache-2.0. See [LICENSE](LICENSE).
