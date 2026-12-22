# ProxyBench open data

Data from independent tests of proxies and scraper APIs by ProxyBench. The primary source is the website, [proxybench.net](https://proxybench.net/): the studies, their methods and their latest state are published there. All studies are listed at [proxybench.net/research/](https://proxybench.net/research/).

| Dataset | Folder | Data as of | Method version | Study |
|---|---|---|---|---|
| Proxy Location Accuracy: Country Match | `data/country-match/` | 2026-12-22 | methodology 0.6.4 | [Country Match](https://proxybench.net/research/proxy-country-match/) |
| Scraper API benchmark | `data/scraper-api-benchmark/` | 2026-12-20 | data version v2 | [Scraper API benchmark](https://proxybench.net/research/scraper-api-benchmark/) |

All files are UTF-8, comma-separated, with one header row and LF line endings. An empty field means there is no value.

## Proxy Location Accuracy: Country Match

For each exit address, the country reported by two databases (MaxMind GeoLite2-Country and IPinfo Lite) is compared with the country the provider was asked for. The files hold counts and shares only, no IP addresses.

File: `data/country-match/proxy-country-match-2026-12-22.csv`. One row per provider, product type, claimed country and measurement node. Files of earlier data dates stay in the same folder.

| Column | Meaning |
|---|---|
| `provider` | Provider name as shown on its ProxyBench card |
| `product_type` | `residential`, `mobile` or `datacenter_rotating` |
| `claimed_country` | Country requested from the provider, ISO 3166-1 alpha-2 |
| `node` | Measurement node: `frankfurt`, `detroit` or `singapore` |
| `access_type` | `paid_plan`, `pay_as_you_go`, `free_trial` or `credited_plan` (a regular plan credited to our account by the provider), as on the provider card when the file was produced |
| `runs_in_window` | Number of runs in the window (up to the last 7) |
| `first_run_date`, `last_run_date` | Dates (UTC) of the oldest and newest run in the window |
| `addresses_total` | Addresses with a country in both databases, counted once per run and summed over the window |
| `confirmed_n` | Both databases name the claimed country |
| `disagree_n` | The two databases name different countries |
| `contradict_n` | Both databases name the same country, and it is not the claimed one |
| `confirmed_pct` | `confirmed_n / addresses_total`, percent |
| `ci95_low`, `ci95_high` | 95% Wilson interval for `confirmed_pct`, percent |
| `top3_asn_share` | Percent of addresses in the three most frequent networks; empty below 50 unique addresses |
| `in_ranked_tables` | `true` if the row is used in the ranked tables of the study |
| `data_date` | Data date of the file |
| `methodology_version` | Methodology version the figures follow |
| `maxmind_build_latest`, `ipinfo_build_latest` | Latest database builds on the data date |

Caveats:

* A row needs at least 3 runs and at least 100 addresses. Some samples are still small.
* An unconfirmed address is not proven wrong: the figures describe agreement between two databases and the claimed country, not where a device physically stands.
* The interval treats addresses as independent, so it understates the real uncertainty.
* Results are tied to the dates and conditions of the tests.

### Data sources

This dataset (Country Match) uses two IP databases: MaxMind GeoLite2-Country and IPinfo Lite.

This product includes GeoLite2 Data created by MaxMind, available from [https://www.maxmind.com](https://www.maxmind.com).
IP address data powered by [IPinfo](https://ipinfo.io).

Measurements are aggregated results by ProxyBench. Third-party database content is not included.

## Scraper API benchmark

Scraper APIs send requests to a test zone with four protection levels: L0 (none), L1 (scripted clients blocked by User-Agent), L2 (JavaScript challenge), L3 (managed challenge). Each level has a static page and a page that needs JavaScript rendering. `default` is the basic request, `tuned` switches on rendering or proxy options. The full description is on the [study page](https://proxybench.net/research/scraper-api-benchmark/).

### `data/scraper-api-benchmark/cells.csv`

One row per service, mode, page type and level on the test zone.

| Column | Meaning |
|---|---|
| `vendor` | Service name |
| `mode` | `default` or `tuned` |
| `page_type` | `static` or `js` |
| `level` | `L0` to `L3` |
| `n` | Requests in the cell |
| `successes` | Successful requests |
| `success_pct` | `successes / n`, percent |
| `ci95_low`, `ci95_high` | 95% Wilson interval, percent |
| `p50_ms` | Median time of the cell as shown on the study page, milliseconds |
| `status` | `tested`, `off` (page not rendered, no rendering parameter sent), `declined` (the service refused before making the request) or `not tested` |
| `outcome_success` | Requests that passed |
| `outcome_js_not_rendered` | The page came back without the content built by JavaScript |
| `outcome_vendor_declined` | The service refused before making the request |
| `outcome_vendor_error` | The service returned an error |
| `outcome_timeout` | No answer in time |
| `outcome_wrong_content` | A response without the expected content |
| `outcome_blocked` | The target blocked the request |
| `first_run_date`, `last_run_date` | Dates (UTC) of the first and last test series in the cell |
| `single_mode` | `true` if the service has one mode only: its `tuned` rows repeat the `default` run |
| `data_version` | Data version |

### `data/scraper-api-benchmark/controls.csv`

Third-party control pages (static only).

| Column | Meaning |
|---|---|
| `vendor` | Service name |
| `mode` | `default` or `tuned`; empty when there is no usable data |
| `target_group` | `practice sandboxes` or `real documentation site` |
| `n`, `successes` | Requests and successful requests; `n = 0` means no usable data |
| `p50_ms` | Median time, milliseconds |
| `single_mode`, `data_version` | As above |

### `data/scraper-api-benchmark/ranking.csv`

The order of the table on the study page.

| Column | Meaning |
|---|---|
| `place` | Place in the table; empty if not measured |
| `service` | Service name |
| `protected_successes`, `protected_n` | Protected pages: `tuned` mode on L2 and L3, both page types |
| `out_of_box_successes`, `out_of_box_n` | Out of the box: `default` mode on L0 to L3, both page types |
| `protected_p50_ms` | Median time of successful protected-page requests, milliseconds |
| `data_version` | Data version |

Places follow the lower bound of the 95% interval for protected pages, then the same bound for out-of-the-box success, then median time.

Caveats:

* Samples are small and intervals are wide.
* Free and trial plans were used; paid plans may behave differently.
* The test zone sits behind Cloudflare managed rules, which Cloudflare updates on its own schedule, so results are tied to the dates and conditions of the tests.
* Some control pages have no usable data for some services.

## Licence and attribution

The data is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/); the full text is in [LICENSE](LICENSE). Attribution line: **ProxyBench (proxybench.net)**.

How to cite:

> ProxyBench (2026). Proxy Location Accuracy: Country Match. https://proxybench.net/research/proxy-country-match/, data as of 2026-12-22. CC BY 4.0.

> ProxyBench (2026). Scraper API benchmark. https://proxybench.net/research/scraper-api-benchmark/, data as of 2026-12-20. CC BY 4.0.

## Disclosure

ProxyBench earns affiliate commissions from some of the providers and services it tests. Commission does not affect testing or results.

## Corrections

Write to contact@proxybench.net.
