# free-host-phishing-count

How much of a public phishing list sits on free hosting, and which shared servers are behind it. It never connects to the listed sites.

- `count` sorts every address in a feed file by hosting suffix (a hand-made table of 39 free or shared services) and by brand word, and writes totals.
- `verify` draws a random sample (fixed seed) of the shared-hosting addresses and asks urlscan.io's public search what it recorded: last scan, page title, HTTP status.
- `cluster` takes the cPanel temporary-address names (`<label>.1-2-3-4.cpanel.site`), groups them by the server IP in the name, looks each server up in the registration records (RDAP), tests that the wildcard really resolves to that server (DNS over HTTPS), and asks urlscan for every hostname it has seen on it.

Failed lookups are reported as failures, never as "nothing found". Python 3.9+, standard library only.

## Use

```
python freehost.py count   feed.txt --out out
python freehost.py verify  feed.txt --sample 80 --seed 7 --out out
python freehost.py cluster feed.txt --top 3 --out out
```

`feed.txt` is one URL per line. The feed used for the case is in `example/`, taken from [phishunt.io](https://phishunt.io/) (CC0) at 19:08 UTC on 11 December 2026, together with the outputs. Write-up: https://blackhatandco.com/case-free-host-phishing.html

## Limits

- One list, captured once. A different day gives different totals.
- The suffix table and brand words are hand-made. A service missing from the table counts as an own domain, so the shared-hosting share is a floor.
- A listed address is a lead, not a verdict. The list's own terms say so.
- urlscan shows saved page copies only to logged-in users, so the script cannot confirm login forms. `verify --dom` tries and will get HTTP 403 without a login.
- urlscan search returns up to 100 scans per query. Counts for busy servers are minimums.
- "Last scanned" is not "taken down".
- Do not open the addresses it lists.

## Licence

MIT.
