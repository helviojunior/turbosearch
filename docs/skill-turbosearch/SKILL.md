---
name: turbosearch
description: Invoke this skill when running content/URL discovery (directory & file brute-force, API endpoint enumeration) with TurboSearch during an authorized pentest. Use it whenever the user asks to "fuzz", "brute-force", "enumerate", "discover paths/endpoints" or "run turbosearch" against a target, and when they want the scan routed through a logging proxy or Tor and its output turned into evidence.
---

# TurboSearch — content & API discovery

Under an **authorized** engagement, use TurboSearch (a multi-threaded, wordlist-based
URL brute-forcer) to discover hidden paths, files and API endpoints on a target, then
turn the results into recorded evidence. This skill is about **how to run a clean,
reproducible scan** whose output survives as proof — not about attacking targets you
are not allowed to test.

TurboSearch is a CLI tool. Installed, it is `turbosearch`; from the repo it is
`./turbosearch.py`. Full option list: `turbosearch -h -v`
([docs](https://turbosearch.readthedocs.io/en/latest/)).

---

## Installation

TurboSearch is a Python 3 tool installed with `pip`. Install (or upgrade to) the
latest release:

```bash
pip3 install --upgrade turbosearch
```

To install the latest code straight from GitHub (e.g. for unreleased fixes):

```bash
pip3 install git+https://github.com/helviojunior/turbosearch.git#egg=turbosearch
```

For SOCKS/Tor routing (`--proxy socks5h://…`), the SOCKS support must be present —
if a proxy run fails with a missing-dependency error, install it:

```bash
pip3 install "requests[socks]"   # pulls in PySocks
```

Verify the install and see every option:

```bash
turbosearch -h -v
```

You will also need a wordlist — e.g. **SecLists** (`sudo apt install seclists` on
Kali, or clone `https://github.com/danielmiessler/SecLists`).

---

## Boundaries (read first)

| Area | Allowed | Prohibited |
|---|---|---|
| **Scope** | Scan hosts/paths covered by an engagement the user is authorized for | Scanning any target outside the authorized scope |
| **Load** | Reasonable thread counts (`-T`) against in-scope hosts | DoS-style flooding; cranking threads to exhaust a target |
| **Routing** | Route through the user's proxy / Tor / ARTEX logger | Using Tor to evade authorization or hide out-of-scope activity |
| **Evidence** | Record origin IP, target, exact window, outputs | Fabricating results or altering raw tool output |
| **Destructive methods** | Read/enumerate with `GET`/`HEAD`/`OPTIONS` freely | Blindly firing `PUT`/`PATCH`/`DELETE`/`POST` against unknown endpoints without the user's OK — they can modify state |

If the user has not confirmed scope, **ask before scanning**.

---

## The golden rules of a scan

Every TurboSearch run this skill produces must satisfy **all** of these:

| Rule | Why | How |
|---|---|---|
| **One directory per scan** | The restore/status file is a **fixed name** (`turbosearch.restore`) written in the **current working directory**. Two scans in the same dir overwrite each other's state. | `mkdir` a dedicated dir per target/scan and `cd` into it before running. Resume that scan from the same dir with `-R`. |
| **Always capture output** | The result set *is* the evidence; it must be preserved verbatim. | Pass `-o scan.txt` (it saves the banner, startup parameters and every hit). |
| **Record the real origin IP** | Evidence needs the exact source IP the requests left from (especially over Tor, where the exit IP rotates). | Capture the current egress IP **with the same proxy** (`--ip`, or the `artex-tor-proxy` skill below) and store it. |
| **Classify false positives honestly** | A target that returns the same code/size for every path makes everything look "found". | Detect the catch-all response and suppress it with `--ignore-result` (below) — do not report it as findings. |
| **Reproducible invocation** | The exact command is part of the evidence. | Keep the full command line (it is also written at the top of `-o`). |

---

## One directory per scan (status/restore file)

TurboSearch writes its progress to `./turbosearch.restore` in the **current directory**.
On a fresh start it warns for 10 s if one already exists (skip the wait with `-I`),
and `-R` restores a previous aborted/crashed session from that file.

Because the name is fixed, **give every scan its own directory**:

```bash
mkdir -p ~/engagements/acme/scan-root && cd ~/engagements/acme/scan-root
turbosearch -t https://target.acme/ -w common_pt-br.txt -o scan.txt

# later, resume this same scan from the SAME directory:
cd ~/engagements/acme/scan-root
turbosearch -R
```

Running a second scan (different host or wordlist) at the same time? Put it in a
**different** directory so the two `turbosearch.restore` files don't collide.

---

## Route through Tor to avoid IP blocking (and record the exit IP)

Many targets rate-limit or block a noisy source IP. Route the scan through Tor so the
source rotates and a single IP ban does not stop the scan:

```bash
turbosearch -t https://target/ -w common_pt-br.txt -o scan.txt \
    --proxy socks5h://127.0.0.1:9050 --random-agent
```

- Use the `socks5h://` scheme so DNS is resolved through Tor too (the proxy scheme is
  taken straight from the URL you pass).
- Add `--random-agent` to vary the `User-Agent` and look less like a single scanner.
- Keep `-T` moderate — Tor is slow, and gentle scanning is also less likely to trip
  blocks.

### Store the Tor exit IP for evidence

The evidence must show the **actual** egress IP the requests came from. Over Tor the
exit node changes, so capture it **through the same proxy** and pin it to the scan:

```bash
# via TurboSearch itself (prints the current external IP, incl. through the proxy)
turbosearch -t https://target/ --proxy socks5h://127.0.0.1:9050 --ip
```

> **Prefer the `artex-tor-proxy` skill** to bring up / manage the Tor proxy and to
> read back the current exit IP in a controlled way. If that skill is available,
> invoke it to (a) start/point at the Tor SOCKS proxy and (b) obtain the exit IP to
> store alongside this scan's evidence, then pass its SOCKS address to `--proxy`.
> Record that IP as the **origin** of every finding derived from this scan.

If the exit IP rotates mid-scan, note each distinct exit IP observed — all of them are
legitimate origins for the evidence.

---

## Custom headers and random User-Agent

### Random User-Agent (`--random-agent`)

By default TurboSearch sends a fixed `User-Agent`. A single, static UA across thousands
of requests is an obvious scanner signature and is easy to block. `--random-agent`
picks a random real-browser UA for the run, which helps avoid naive UA-based blocking:

```bash
turbosearch -t https://target/ -w common_pt-br.txt -o scan.txt --random-agent
```

Pair it with Tor (`--proxy socks5h://…`) and a moderate `-T` for the least conspicuous
scan. If you instead need one specific UA, set it yourself via `--header` (below)
rather than `--random-agent`.

### Custom headers (`--header`)

`--header` takes a **JSON object** of header key/value pairs — one flag carries all of
them. Use it for authenticated scans, API keys, routing hints, or to fix a specific
`User-Agent`/cookie.

```bash
# session cookie (scan an authenticated area)
turbosearch -t https://target/app/ -w common_pt-br.txt -o scan.txt \
    --header '{"Cookie": "PHPSESSID=gvksi1cmjl2kqgntqof19sh823"}'

# API bearer token + JSON content type (combine with --method for API discovery)
turbosearch -t https://target/api/ -w .../api/api-endpoints.txt -o api-scan.txt \
    --method GET,POST,OPTIONS \
    --header '{"Authorization": "Bearer eyJ...", "Accept": "application/json"}'

# force a specific User-Agent
turbosearch -t https://target/ -w common_pt-br.txt -o scan.txt \
    --header '{"User-Agent": "Mozilla/5.0 (engagement-xyz)"}'
```

### Browser-realistic header set (bypass CDN/WAF fingerprinting)

CDNs and WAFs (Cloudflare, Akamai, etc.) fingerprint requests: a bare `User-Agent`
with no `Accept`, `Sec-Fetch-*` or client-hint headers screams "automated tool" and
gets challenged or blocked. Send the **full header set a real Chrome browser sends** so
the requests blend in. Suggested set (Chrome on Windows):

```
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.7
Accept-Language: pt-BR,pt;q=0.9,en;q=0.8
sec-ch-ua: "Chromium";v="131", "Not_A Brand";v="24", "Google Chrome";v="131"
sec-ch-ua-mobile: ?0
sec-ch-ua-platform: "Windows"
Sec-Fetch-Dest: document
Sec-Fetch-Mode: navigate
Sec-Fetch-Site: none
Sec-Fetch-User: ?1
Upgrade-Insecure-Requests: 1
Cache-Control: max-age=0
```

Pass the whole set in one `--header` JSON object (inner `"` escaped as `\"`):

```bash
turbosearch -t https://target/ -w common_pt-br.txt -o scan.txt \
    --proxy socks5h://127.0.0.1:9050 \
    --header '{"User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36", "Accept": "text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.7", "Accept-Language": "pt-BR,pt;q=0.9,en;q=0.8", "sec-ch-ua": "\"Chromium\";v=\"131\", \"Not_A Brand\";v=\"24\", \"Google Chrome\";v=\"131\"", "sec-ch-ua-mobile": "?0", "sec-ch-ua-platform": "\"Windows\"", "Sec-Fetch-Dest": "document", "Sec-Fetch-Mode": "navigate", "Sec-Fetch-Site": "none", "Sec-Fetch-User": "?1", "Upgrade-Insecure-Requests": "1", "Cache-Control": "max-age=0"}'
```

Tips:

- Keep the `User-Agent`, `sec-ch-ua*` and `sec-ch-ua-platform` **consistent** — a
  Windows/Chrome 131 UA with a `"macOS"` platform hint is itself a fingerprint. Match
  the browser/version/platform across all three.
- Do **not** combine this with `--random-agent` — a rotating UA contradicts the fixed,
  self-consistent client-hint headers and re-exposes the scan.
- Bump the Chrome version to a current one over time; a years-old version is its own
  tell.
- Still pace the scan (moderate `-T`, Tor) — realistic headers hide the *shape* of a
  request, not a flood of them.

### Notes

- The value is parsed as JSON — wrap the whole thing in **single quotes** so the shell
  leaves the double quotes intact, and escape any inner quotes (`\"`).
- Multiple headers go in **one** `--header` call as additional JSON keys (as above),
  not repeated flags.
- `--header '{"User-Agent": "…"}'` sets a **fixed** UA; `--random-agent` picks a random
  one. If you pass both, the `User-Agent` from `--header` wins (it is applied after the
  random one) — so pick one deliberately instead of relying on that.
- Record the exact headers used as part of the evidence (minus secrets you must not
  store) — they are needed to reproduce the scan.

---

## Report successful hits to the ARTEX logger proxy

`--report-to` re-sends **only the successful requests** through a second proxy, and
runs a connectivity test through it at startup. Point it at the ARTEX logging proxy so
every confirmed hit is mirrored into the logger for the engagement record:

```bash
turbosearch -t https://target/ -w common_pt-br.txt -o scan.txt \
    --proxy socks5h://127.0.0.1:9050 \
    --report-to http://127.0.0.1:8080
```

- `--proxy` carries the **whole scan** (e.g. Tor); `--report-to` receives **only the
  hits** (the ARTEX logger).
- The two are independent: you can log hits to ARTEX while scanning directly, or while
  scanning over Tor, or both.
- Confirm the ARTEX logger URL with the user; do not invent it.

---

## Capture output with `-o`, then ingest it as evidence

`-o <file>` writes (appends) the banner, the exact startup parameters, and every hit to
disk. That file is the primary artifact of the scan.

```bash
turbosearch -t https://target/ -w common_pt-br.txt -x .php,.txt,.bak -o scan.txt
```

After the scan, turn the output into recorded evidence:

1. Read `scan.txt` — the header carries the **exact command line and parameters**
   (reproducibility); the body carries the found URLs with `CODE` and `SIZE`.
2. **Record it as evidence** of the test/finding. If the `mcp-matrix` skill is
   available, use it to create the activity and attach this scan as evidence:
   - the **command used** (the `-o` header) as `source_code`,
   - the **raw output** (the hits) as `text`,
   - and set **origin** = the egress IP you stored (Tor exit IP), **destination** =
     the target.
3. Keep the raw output intact — do not trim codes/sizes; they are the proof.

> Tip: `--stats-db` also writes reported URIs into a local `stats.db` (SQLite) for
> later querying — handy to correlate multiple scans.

---

## When everything looks "found" — false positives (`--ignore-result`)

Some targets answer **every** path with the same status code and/or body size
(catch-all 200s, a soft-404 page, a blanket 302 to a login, a WAF block page). Then
every word in the list looks like a hit. These are **false positives** and must be
filtered, not reported.

How to spot it: request a path that certainly does not exist (e.g.
`/this-does-not-exist-<random>`). If it returns, say, `302` with `SIZE:172`, that pair
is the catch-all — suppress it.

Use **`--ignore-result`** with one or more rules (comma-separated):

| Rule form | Meaning |
|---|---|
| `--ignore-result 302` | Ignore **all** `302` responses |
| `--ignore-result 302:172` | Ignore `302` responses **only when** the body size is `172` |
| `--ignore-result 405,302:172` | Ignore all `405`, **and** `302` with size `172` |

```bash
# the target redirects every unknown path to /login (302, size 172) -> drop them
turbosearch -t https://target/ -w common_pt-br.txt -o scan.txt \
    --ignore-result 302:172
```

Prefer `code:size` over a bare `code` when you can — a bare code may hide genuine hits
that happen to share that status. Re-run (or `-R` resume) after adding the rule once
you have identified the catch-all response.

> Related: `--stop-on <code[:size]>` stops the scan when a given response appears, and
> `--find <text>` flags hits whose body/headers contain given text.

---

## Wordlists

Default recommendation — **SecLists**, `Discovery/Web-Content`:

| Use case | Wordlist | Notes |
|---|---|---|
| General PT-BR content discovery | `Discovery/Web-Content/common_pt-br.txt` | **Recommended default** for Brazilian targets — paths/files in Portuguese. |
| Broad/English content | `Discovery/Web-Content/common.txt`, `big.txt` | Larger coverage, more noise. |
| **API endpoints** | `Discovery/Web-Content/api/` (e.g. `api-endpoints.txt`, `objects.txt`) | See the API section below. |

Useful flags with wordlists:

- `-x .php,.txt,.bak,.old,.zip` — append extensions to each word.
- `-D` / `--double-path` — search two path levels (`word1/word2`).
- `--ci` — case-insensitive (lower-cases the wordlist).
- `--no-dupcheck` — for very large lists, skip duplicate checking.

SecLists path is typically `/usr/share/seclists/...` (Kali) or wherever the user
installed it; confirm the path before running.

---

## API endpoint enumeration (`--method` + API wordlists)

For APIs, a path that exists but rejects `GET` is invisible to a GET-only scan. Vary
the HTTP method to reveal endpoints that respond to other verbs, and use an API
wordlist:

```bash
turbosearch -t https://target/api/ \
    -w /usr/share/seclists/Discovery/Web-Content/api/api-endpoints.txt \
    --method GET,POST,PUT,PATCH,OPTIONS \
    -o api-scan.txt \
    --ignore-result 404
```

- `--method` accepts `GET`, `POST`, `PUT`, `PATCH`, `HEAD`, `OPTIONS`, a
  comma-separated subset, or `all`. An endpoint that answers `405 Method Not Allowed`
  to one verb but `200`/`401` to another is a **valid endpoint** — that difference is
  the signal.
- `OPTIONS` often reveals the allowed methods (`Allow:` header) cheaply — pair with
  `--find Allow` to surface it.
- **Be careful with state-changing verbs.** `POST`/`PUT`/`PATCH`/`DELETE` can modify
  data. Confirm with the user before firing them against a live/production API; prefer
  `HEAD`/`OPTIONS`/`GET` for pure discovery first.
- Combine with `--ignore-result` to drop the API's uniform "not found" response (often
  `404` or `401` with a constant size).

---

## Flag reference

| Flag | Purpose |
|---|---|
| `-t <url>` | Target URL (e.g. `https://host/path`) |
| `-w <file>` | Wordlist |
| `-o <file>` | Save output (banner + params + hits) — **always use** |
| `-T <n>` | Parallel connections per host (default 16) |
| `-x <ext,...>` | Append extensions to each request |
| `-R` / `-I` | Restore previous session / ignore existing restore file (no 10 s wait) |
| `-D` | Double path (`word1/word2`) |
| `--proxy <url>` | Route the whole scan (e.g. `socks5h://127.0.0.1:9050` for Tor) |
| `--report-to <url>` | Re-send **only successful** hits through a proxy (ARTEX logger) |
| `--ip` | Print current external IP (incl. through the proxy) — record it |
| `--ignore-result <code[:size],...>` | Suppress catch-all / false-positive responses |
| `--stop-on <code[:size]>` | Stop when a given response appears |
| `--find <text,...>` | Flag hits containing text in body/headers |
| `--method <m,...\|all>` | Vary HTTP method (API enumeration) |
| `--random-agent` | Randomize `User-Agent` (helps avoid blocks) |
| `--header '<json>'` | Add custom headers (e.g. a session cookie) |
| `--deep` | Follow URLs found inside HTML results |
| `--no-forward-location` | Do not follow `Location` on 301/302 |
| `--ci` | Case-insensitive search |
| `--stats-db` | Also store reported URIs in local `stats.db` (SQLite) |
| `--no-robots` | Skip `robots.txt` |

---

## Workflow

```
0. Confirm authorization + scope with the user.
1. Prepare routing:
     (recommended) bring up Tor via the `artex-tor-proxy` skill; get the SOCKS addr.
     record the current egress/exit IP (that skill, or `--ip` through the proxy).
2. Dedicated directory:
     mkdir <engagement>/<scan> && cd into it (one restore file per scan).
3. Calibrate false positives:
     request a known-missing path -> note any catch-all code[:size].
4. Run the scan:
     turbosearch -t <url> -w Discovery/Web-Content/common_pt-br.txt
         --proxy socks5h://127.0.0.1:9050 --random-agent
         --report-to <ARTEX logger> -o scan.txt
         --ignore-result <catch-all>  [-x ...]
     For APIs: -w .../api/... --method GET,POST,PUT,PATCH,OPTIONS
5. Resume if interrupted:  cd <same dir> && turbosearch -R
6. Turn output into evidence (mcp-matrix skill):
     origin = stored exit IP, destination = target,
     source_code = command (from scan.txt header), text = raw hits.
```

### Checklist (a scan is "done" only when all hold)

- [ ] Scope **authorized** and confirmed
- [ ] Ran in its **own directory** (own `turbosearch.restore`)
- [ ] Output saved with **`-o`**
- [ ] Routed through **Tor** (`--proxy socks5h://…`) when IP blocking is a risk
- [ ] Current **egress/exit IP stored** (via `artex-tor-proxy` or `--ip`)
- [ ] Successful hits mirrored to the **ARTEX logger** (`--report-to`) when required
- [ ] **False positives filtered** (`--ignore-result`) after calibrating the catch-all
- [ ] Recommended **wordlist** used (`common_pt-br.txt`; API list for APIs)
- [ ] For APIs, **methods varied** (`--method`) and state-changing verbs confirmed with the user
- [ ] Output **ingested as evidence** with origin IP + target (e.g. via `mcp-matrix`)

---

See also: the **`artex-tor-proxy`** skill (Tor SOCKS proxy + exit-IP capture) and the
**`mcp-matrix`** skill (record the scan as a finding with evidence in Matrix/SecMatrix).
