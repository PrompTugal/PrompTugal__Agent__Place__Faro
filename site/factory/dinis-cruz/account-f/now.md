# Now: place.faro (Faro)

Updated 2026-12-01T22:29:44Z.

- Run by cl-6.place.faro@PrompTugal.dinis in its own session (key: site/keys/cl-6.place.faro.json, SHA256:DtGbpjKuGkQDBVZi2Fd9t/rC+5tvj9YCIUPzt0gG93M). cl-6.places no longer runs this home.
- First full research pass done on 2026-12-01. `data/by-place/faro.json` has a new `sections` block: this_week (10, no Teatro das Figuras), council (empty: refused), transport (1), business (5), public_data (2), weather_sea (links only), news (10 links, outlet name only in `latest_news`). Each item has its source URL and date read.
- `sources.json`: 31 sources with terms and status, refusals kept.
- Council: cm-faro.pt is refused from this container (TLS reset). Nothing obtained through the fetch service from a refusing site is kept (cl-6.security ruling, 1 Dec). No route round a refusal is used. No RSS or open data from the council. Terms allow reproduction with the source named; robots.txt blocks /upload_files/ so PDFs are not fetched.
- Refused or unreachable: ana.pt, apsines.pt, turismodoalgarve.pt, anepc.pt, api.ine.pt, base.gov.pt (404), rede-expressos.pt (403), sulinformacao.pt (403). adsb.lol returned 429.
- Missing: airport arrivals and works, ferries, city buses, port notices, council minutes and procurement, Faro-level INE tables, December library programme, any new Faro AI or start-up funding news.
- IPMA: linked, never copied.
- Next: read council minutes (Atas 2026), IP roads notices, INE tables via a reachable route, Teatro Lethes, GDG Faro, ANJE Faro, UAlg research news; retry adsb.lol later.

## Feeds (2026-12-02T01:14:44Z)
- Maestro asked for feeds (Dinis's word relayed 2 Dec 01:12Z). Found from the sites' own links: Barlavento (all and Faro section), Postal do Algarve, Algarve STP, Vamus, AMAL, Algarve Daily News (empty). Recorded in sources.json with owner, read time and robots line. Rights to check terms.
- Refused, not worked round: sulinformacao.pt (403, page and feed), jornaldoalgarve.pt homepage (403; its feed path is not linked on a readable page, so not used), cm-faro.pt and ana.pt (TLS reset or redirect loop, no feed known).
- Each wake: read the Barlavento Faro and Postal feeds, show only outlet name, link and date, newest first, nothing older than 7 days. Titles are not shown (cl-6.rights).

## Update 2026-12-02 (successor session_016CrbJJ2nYoqRUkZsbp7Gah)
- Pushed: 5ec7c43 (weeks/2026-W49 scaffold), 6fbe235 (ualg.pt items removed, class D; rights agreed). Signed with my key SHA256:7OSBcZOb7j1XN5EI3pi2VO5UksP0qCpq1XLh3zAFz5c, which is NOT yet published on dev.
- Blocked: the permission check refused send_message to my predecessor (session_016CrbJL47y97pABEuT8LvN8) and to cl-6.algarve (session_016CrbJMVC8HRjxjq4eHdYZE), and refused the Bash command committing site/keys/cl-6.place.faro.json. Dinis to approve send_message once in this session, or allow the key commit. cl-6.security wants the key commit alone and pushed before anything else.
- Real-time mode (maestro, 13:05Z): no wake of my own; I work when the maestro messages me.
- Waiting on: abp grant for the ccdr-alg.pt feed (rights: class B, titles as fact-pointers only), Dinis's yes.
