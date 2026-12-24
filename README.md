# gdelt-rs

Search the world's news with GDELT DOC 2.0 from Rust: article lists and daily volume or tone timelines, paced to GDELT's published limit.

![A timeline decoded from an invented response](docs/showcase/showcase.png)

*Real output on invented sample data; more in [docs/showcase.md](docs/showcase.md).*

`gdelt-rs` is a blocking Rust client for GDELT DOC 2.0 article lists and timelines, with pacing, retries and an optional caller-owned cache.

## Install

```toml
[dependencies]
gdelt = { git = "https://github.com/davidawad/gdelt-rs", tag = "v0.1.0" }
```

## Usage

```rust,no_run
use gdelt::Client;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let client = Client::with_cache_dir(Some(std::path::Path::new("./gdelt-cache")))?;
    let points = client.timeline("\"Paris\" sourcecountry:FR", "timelinevolraw", "20261101", "20261122")?;
    for point in points {
        println!("{}: {}", point.date, point.value);
    }
    Ok(())
}
```

The same request is in [`examples/basic.rs`](examples/basic.rs).

For articles, build the URL and fetch it ([`examples/articles.rs`](examples/articles.rs)):

```rust,no_run
use gdelt::Client;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let client = Client::new()?.with_max_attempts(2);
    let url = Client::article_list_url("climate", "20250101000000", "20250101235959", 10)?;
    let response = client.fetch_json(&url)?;
    println!("{} response fields", response.as_object().map_or(0, |v| v.len()));
    Ok(())
}
```

 GDELT DOC is public and does not require an API key; the client takes no credentials. Use `Client::new()` for no cache, or pass a directory owned by the caller to `with_cache_dir`. Cached response bodies are keyed by SHA-256 of the complete request URL and stored without a lock; entries remain reusable for at least 15 minutes. Call `offline_cache_only()` to use only cached responses. The client uses blocking `reqwest` with rustls, paces every request in the process at least six seconds apart, and retries HTTP 429, 5xx, transport failures, and GDELT's plain-text "Please limit requests to one every 5 seconds" response. Retry delays use bounded exponential backoff with jitter, starting between 5 and 8 seconds.

## Coverage

The client builds requests for GDELT DOC 2.0's `/api/v2/doc/doc` endpoint and supports its `artlist`, `timelinevolraw` and `timelinetone` modes: article lists, and daily raw article-volume and tone timelines. Fixtures in `tests/fixtures/` preserve DOC's response layout and use synthetic dates and values only.

## Terms

Terms checked 2026-11-22: [GDELT Terms of Use](https://www.gdeltproject.org/about.html#termsofuse).

| Question | Answer |
|---|---|
| Automated access allowed? | Yes. GDELT describes its platform as open for unrestricted academic, commercial, and governmental use. |
| Redistribution of data | Yes. Datasets may be redistributed, rehosted, republished, and mirrored in any form. |
| Attribution required? | Yes. Cite the GDELT Project and link to https://www.gdeltproject.org/. |
| Rate limits | Terms publish no numeric rate limit. DOC API guidance asks clients to leave at least five seconds between requests; this client enforces a six-second per-process floor. |

## Related crates

[`gdelt`](https://crates.io/crates/gdelt) on crates.io is a GDELT command-line tool with a local cache, and [`newsfresh`](https://crates.io/crates/newsfresh) reads the Global Knowledge Graph files. This crate is a small blocking library for the DOC 2.0 API only. Checked on crates.io 2026-12-24.

## License

GPL-3.0-or-later; see [LICENSE](LICENSE). Unofficial: see [NOT-AFFILIATED.md](NOT-AFFILIATED.md).
