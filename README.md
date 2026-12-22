# covog
Output is ordered and reproducible.

Exit codes: 0 clean, 1 findings, 4 unreadable input.

## More docs

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)
- [Releases](https://github.com/gomyx/covog/releases)
- [Wiki](https://github.com/gomyx/covog/wiki)

## Motivation

The short version: TXT records longer than 255 bytes are split into several strings. Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly.

## Running it



```sh
npx covog sample.dns
```



TXT records longer than 255 bytes are split into several strings.



```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```



Findings go to stdout, diagnostics to stderr.

## What it catches

- Trailing dots make a name absolute; without one it may be completed with a search domain.
- SPF allows at most 10 DNS lookups during evaluation.
- Wildcard records do not match names that exist with other types.
- A CNAME cannot coexist with other records at the same name.

## Getting it



```sh
npm install github:gomyx/covog
```



A fixed bug gets a new fixture. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N records |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Works on Node 20 or newer.

## Helping out

covog: point it at your DNS records, get a list of fqdn dot findings, nothing more.

## Notes on DNS records

Single file, standard library only. Flags only, no config file. Trailing dots make a name absolute; without one it may be completed with a search domain. Speed is secondary to correct, repeatable results. Also, TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. A CNAME cannot coexist with other records at the same name.

## Sample output



```
covog [pass] record #1: TXT records longer than 255 bytes are split into several str
covog [note] record #2: TTLs are cached by resolvers, so lowering one takes effect o
covog [pass] record #3: trailing dots make a name absolute; without one it may be co
covog [note] record #4: SPF allows at most 10 DNS lookups during evaluation
covog [note] record #5: wildcard records do not match names that exist with other ty
covog [repair] record #6: a CNAME cannot coexist with other records at the same name
covog [repair] record #7: TXT records longer than 255 bytes are split into several str
covog [repair] record #8: TTLs are cached by resolvers, so lowering one takes effect o
covog [repair] record #9: trailing dots make a name absolute; without one it may be co
```



## Tests

Wildcard records do not match names that exist with other types. From code:

## Choices made

If it mis-reports something, attach the input; that is all I need. covog - fqdn dot for DNS records, in TypeScript SPF allows at most 10 DNS lookups during evaluation.

## History

- v0.1.0: initial tagged release.
