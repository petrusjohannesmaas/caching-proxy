# caching-proxy

caching-proxy is an HTTP server that forwards each request path to an origin server and saves the response body to a file in a cache directory. A later request for the same path gets the file, and the `X-Cache` response header says `HIT` or `MISS`.

## Requirements

- Go 1.24.2 or later, to build or install.

## Install

```bash
go install github.com/petrusjohannesmaas/caching-proxy@latest
```

## Usage

```bash
caching-proxy --port 3000 --origin http://dummyjson.com
curl -i http://localhost:3000/products
caching-proxy --origin http://example.com --cache-dir /var/cache/proxy
caching-proxy --clear-cache
```

| Flag | Description |
| --- | --- |
| `--port` | Port to listen on. The default is 3000. |
| `--origin` | Origin server URL. Required unless `--clear-cache` is given. |
| `--cache-dir` | Directory for cached responses. The default is `/tmp/caching-proxy`. |
| `--clear-cache` | Deletes the cache directory and exits. |

The proxy keys the cache on the URL path only. It drops the query string and sends every request to the origin as a GET. Cached files never expire, so run `--clear-cache` to refresh them. The proxy returns only the response body, without the origin's status code or headers, and it caches error responses too.

## Build and test

```bash
go build -o caching-proxy proxy.go
go vet ./...
```

The repository has no tests.

## Licence

MIT. See [LICENSE](LICENSE).
