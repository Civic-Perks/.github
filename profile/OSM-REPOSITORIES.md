# Every OSM repository, and how to fetch one

104 repositories under `Civic-Perks`, 101 countries, 9,318,336 named places and 1,098,420 place cells. **Generated 2026-12-07** from the GitHub API; the machine-readable list is `data/osm-repositories.json`.

Every repository is public, is ODbL 1.0 and carries © OpenStreetMap contributors. A country is one
repository — `civic-perks-osm-<cc>` — and `-2`, `-3` … is the next gigabyte of the same country, not
a second country.

## What every country repository holds

| Path | What it is |
| --- | --- |
| `index.json` | the totals, the licence, the cities block and one row per part |
| `places/part-0001.json` | `[id, lat, lon, name, kind]` for every named place the map can draw |
| `cities/part-0001.json` | the same row for every settlement, with `place/<value>` as its kind |
| `osm-cells/<band>/<cell>.json` | the same places re-cut by the 0.01° cell they stand in |

## Countries

| ISO | vol. | Repository | Places | Cities | Parts | Cells | Size |
| --- | --- | --- | --- | --- | --- | --- | --- |
| AD | 1 | [civic-perks-osm-ad](https://github.com/Civic-Perks/civic-perks-osm-ad) | 1,712 | 180 | 1 | 195 | 162 KB |
| AE | 1 | [civic-perks-osm-ae](https://github.com/Civic-Perks/civic-perks-osm-ae) | 47,450 | 1,837 | 5 | 2,718 | 2,779 KB |
| AF | 1 | [civic-perks-osm-af](https://github.com/Civic-Perks/civic-perks-osm-af) | 4,449 | 3,865 | 1 | 1,430 | 703 KB |
| AG | 1 | [civic-perks-osm-ag](https://github.com/Civic-Perks/civic-perks-osm-ag) | 944 | 126 | 1 | 143 | 82 KB |
| AI | 1 | [civic-perks-osm-ai](https://github.com/Civic-Perks/civic-perks-osm-ai) | 209 | 46 | 1 | 46 | 23 KB |
| AL | 1 | [civic-perks-osm-al](https://github.com/Civic-Perks/civic-perks-osm-al) | 24,640 | 4,712 | 3 | 2,603 | 1,868 KB |
| AM | 1 | [civic-perks-osm-am](https://github.com/Civic-Perks/civic-perks-osm-am) | 16,905 | 2,493 | 2 | 1,868 | 1,518 KB |
| AO | 1 | [civic-perks-osm-ao](https://github.com/Civic-Perks/civic-perks-osm-ao) | 13,409 | 4,484 | 2 | 1,951 | 1,350 KB |
| AQ | 1 | [civic-perks-osm-aq](https://github.com/Civic-Perks/civic-perks-osm-aq) | 353 | 358 | 1 | 203 | 63 KB |
| AR | 1 | [civic-perks-osm-ar](https://github.com/Civic-Perks/civic-perks-osm-ar) | 281,675 | 53,830 | 26 | 30,482 | 22,199 KB |
| AS | 1 | [civic-perks-osm-as](https://github.com/Civic-Perks/civic-perks-osm-as) | 122 | 89 | 1 | 52 | 19 KB |
| AT | 1 | [civic-perks-osm-at](https://github.com/Civic-Perks/civic-perks-osm-at) | 244,434 | 52,558 | 22 | 31,890 | 20,670 KB |
| AU | 1 | [civic-perks-osm-au](https://github.com/Civic-Perks/civic-perks-osm-au) | 326,531 | 30,699 | 29 | 45,502 | 24,725 KB |
| AW | 1 | [civic-perks-osm-aw](https://github.com/Civic-Perks/civic-perks-osm-aw) | 2,128 | 134 | 1 | 131 | 136 KB |
| AX | 1 | [civic-perks-osm-ax](https://github.com/Civic-Perks/civic-perks-osm-ax) | 1,193 | 331 | 1 | 325 | 124 KB |
| AZ | 1 | [civic-perks-osm-az](https://github.com/Civic-Perks/civic-perks-osm-az) | 37,880 | 9,554 | 4 | 5,705 | 2,936 KB |
| BA | 1 | [civic-perks-osm-ba](https://github.com/Civic-Perks/civic-perks-osm-ba) | 26,801 | 14,606 | 3 | 4,566 | 2,339 KB |
| BB | 1 | [civic-perks-osm-bb](https://github.com/Civic-Perks/civic-perks-osm-bb) | 2,786 | 815 | 1 | 265 | 211 KB |
| BD | 1 | [civic-perks-osm-bd](https://github.com/Civic-Perks/civic-perks-osm-bd) | 86,832 | 6,588 | 11 | 11,546 | 7,321 KB |
| BE | 1 | [civic-perks-osm-be](https://github.com/Civic-Perks/civic-perks-osm-be) | 190,531 | 15,584 | 16 | 20,285 | 14,033 KB |
| BF | 1 | [civic-perks-osm-bf](https://github.com/Civic-Perks/civic-perks-osm-bf) | 13,745 | 15,584 | 2 | 5,435 | 1,607 KB |
| BG | 1 | [civic-perks-osm-bg](https://github.com/Civic-Perks/civic-perks-osm-bg) | 64,998 | 9,835 | 9 | 7,953 | 5,375 KB |
| BH | 1 | [civic-perks-osm-bh](https://github.com/Civic-Perks/civic-perks-osm-bh) | 10,493 | 118 | 1 | 317 | 551 KB |
| BI | 1 | [civic-perks-osm-bi](https://github.com/Civic-Perks/civic-perks-osm-bi) | 3,072 | 1,718 | 1 | 990 | 305 KB |
| BJ | 1 | [civic-perks-osm-bj](https://github.com/Civic-Perks/civic-perks-osm-bj) | 16,313 | 13,726 | 2 | 2,478 | 1,473 KB |
| BL | 1 | [civic-perks-osm-bl](https://github.com/Civic-Perks/civic-perks-osm-bl) | 359 | 59 | 1 | 23 | 25 KB |
| BM | 1 | [civic-perks-osm-bm](https://github.com/Civic-Perks/civic-perks-osm-bm) | 1,177 | 21 | 1 | 90 | 83 KB |
| BN | 1 | [civic-perks-osm-bn](https://github.com/Civic-Perks/civic-perks-osm-bn) | 5,779 | 261 | 1 | 444 | 367 KB |
| BO | 1 | [civic-perks-osm-bo](https://github.com/Civic-Perks/civic-perks-osm-bo) | 60,302 | 25,705 | 6 | 10,962 | 5,056 KB |
| BR | 1 | [civic-perks-osm-br](https://github.com/Civic-Perks/civic-perks-osm-br) | 608,748 | 258,174 | 58 | 86,701 | 52,603 KB |
| BS | 1 | [civic-perks-osm-bs](https://github.com/Civic-Perks/civic-perks-osm-bs) | 3,611 | 287 | 1 | 530 | 295 KB |
| BT | 1 | [civic-perks-osm-bt](https://github.com/Civic-Perks/civic-perks-osm-bt) | 6,425 | 1,456 | 1 | 1,052 | 491 KB |
| BV | 1 | [civic-perks-osm-bv](https://github.com/Civic-Perks/civic-perks-osm-bv) | 27 | 8 | 1 | 21 | 6 KB |
| BW | 1 | [civic-perks-osm-bw](https://github.com/Civic-Perks/civic-perks-osm-bw) | 5,091 | 693 | 1 | 1,784 | 551 KB |
| BY | 1 | [civic-perks-osm-by](https://github.com/Civic-Perks/civic-perks-osm-by) | 110,322 | 40,864 | 17 | 14,962 | 10,804 KB |
| BZ | 1 | [civic-perks-osm-bz](https://github.com/Civic-Perks/civic-perks-osm-bz) | 7,644 | 833 | 1 | 956 | 560 KB |
| CC | 1 | [civic-perks-osm-cc](https://github.com/Civic-Perks/civic-perks-osm-cc) | 33 | 2 | 1 | 14 | 7 KB |
| CD | 1 | [civic-perks-osm-cd](https://github.com/Civic-Perks/civic-perks-osm-cd) | 27,918 | 17,902 | 3 | 6,123 | 2,609 KB |
| CF | 1 | [civic-perks-osm-cf](https://github.com/Civic-Perks/civic-perks-osm-cf) | 2,121 | 4,693 | 1 | 1,221 | 362 KB |
| CG | 1 | [civic-perks-osm-cg](https://github.com/Civic-Perks/civic-perks-osm-cg) | 5,011 | 1,750 | 1 | 651 | 378 KB |
| CH | 1 | [civic-perks-osm-ch](https://github.com/Civic-Perks/civic-perks-osm-ch) | 202,210 | 75,984 | 17 | 22,087 | 15,468 KB |
| CI | 1 | [civic-perks-osm-ci](https://github.com/Civic-Perks/civic-perks-osm-ci) | 52,117 | 11,639 | 5 | 3,505 | 2,938 KB |
| CK | 1 | [civic-perks-osm-ck](https://github.com/Civic-Perks/civic-perks-osm-ck) | 537 | 89 | 1 | 90 | 49 KB |
| CL | 1 | [civic-perks-osm-cl](https://github.com/Civic-Perks/civic-perks-osm-cl) | 130,596 | 29,132 | 12 | 15,650 | 9,778 KB |
| CM | 1 | [civic-perks-osm-cm](https://github.com/Civic-Perks/civic-perks-osm-cm) | 63,091 | 13,555 | 5 | 6,773 | 3,731 KB |
| CN | 1 | [civic-perks-osm-cn](https://github.com/Civic-Perks/civic-perks-osm-cn) | 469,917 | 591,822 | 52 | 110,691 | 55,068 KB |
| CO | 1 | [civic-perks-osm-co](https://github.com/Civic-Perks/civic-perks-osm-co) | 176,401 | 64,326 | 16 | 30,438 | 13,884 KB |
| CR | 1 | [civic-perks-osm-cr](https://github.com/Civic-Perks/civic-perks-osm-cr) | 60,575 | 9,497 | 6 | 7,097 | 4,512 KB |
| CU | 1 | [civic-perks-osm-cu](https://github.com/Civic-Perks/civic-perks-osm-cu) | 51,270 | 8,988 | 5 | 4,957 | 3,697 KB |
| CV | 1 | [civic-perks-osm-cv](https://github.com/Civic-Perks/civic-perks-osm-cv) | 3,416 | 762 | 1 | 464 | 277 KB |
| CW | 1 | [civic-perks-osm-cw](https://github.com/Civic-Perks/civic-perks-osm-cw) | 3,044 | 394 | 1 | 206 | 204 KB |
| CX | 1 | [civic-perks-osm-cx](https://github.com/Civic-Perks/civic-perks-osm-cx) | 68 | 6 | 1 | 21 | 10 KB |
| CY | 1 | [civic-perks-osm-cy](https://github.com/Civic-Perks/civic-perks-osm-cy) | 24,915 | 1,042 | 3 | 2,344 | 1,748 KB |
| CZ | 1 | [civic-perks-osm-cz](https://github.com/Civic-Perks/civic-perks-osm-cz) | 224,108 | 58,658 | 21 | 36,820 | 19,014 KB |
| DJ | 1 | [civic-perks-osm-dj](https://github.com/Civic-Perks/civic-perks-osm-dj) | 6,632 | 275 | 1 | 3,746 | — |
| DO | 1 | [civic-perks-osm-do](https://github.com/Civic-Perks/civic-perks-osm-do) | 51,137 | 5,152 | 5 | 4,435 | 3,128 KB |
| EC | 1 | [civic-perks-osm-ec](https://github.com/Civic-Perks/civic-perks-osm-ec) | 201,003 | 21,072 | 17 | 20,444 | 12,508 KB |
| ES | 1 | [civic-perks-osm-es](https://github.com/Civic-Perks/civic-perks-osm-es) | 2,604,532 | 679,339 | 200 | 196,325 | 140,818 KB |
| GA | 1 | [civic-perks-osm-ga](https://github.com/Civic-Perks/civic-perks-osm-ga) | 8,372 | 1,285 | 1 | 1,650 | — |
| GF | 1 | [civic-perks-osm-gf](https://github.com/Civic-Perks/civic-perks-osm-gf) | 12,725 | 1,221 | 2 | 1,364 | — |
| GP | 1 | [civic-perks-osm-gp](https://github.com/Civic-Perks/civic-perks-osm-gp) | 18,970 | 1,243 | 2 | 1,222 | — |
| GQ | 1 | [civic-perks-osm-gq](https://github.com/Civic-Perks/civic-perks-osm-gq) | 2,265 | 209 | 1 | 438 | 166 KB |
| GT | 1 | [civic-perks-osm-gt](https://github.com/Civic-Perks/civic-perks-osm-gt) | 58,436 | 10,841 | 5 | 7,625 | 3,904 KB |
| GW | 1 | [civic-perks-osm-gw](https://github.com/Civic-Perks/civic-perks-osm-gw) | 2,236 | 1,077 | 1 | 879 | 218 KB |
| HN | 1 | [civic-perks-osm-hn](https://github.com/Civic-Perks/civic-perks-osm-hn) | 33,778 | 6,530 | 3 | 5,453 | 2,393 KB |
| HT | 1 | [civic-perks-osm-ht](https://github.com/Civic-Perks/civic-perks-osm-ht) | 42,559 | 5,252 | 4 | 4,077 | — |
| KM | 1 | [civic-perks-osm-km](https://github.com/Civic-Perks/civic-perks-osm-km) | 2,228 | 301 | 1 | 284 | — |
| LI | 1 | [civic-perks-osm-li](https://github.com/Civic-Perks/civic-perks-osm-li) | 1,003 | 110 | 1 | 122 | 82 KB |
| LU | 1 | [civic-perks-osm-lu](https://github.com/Civic-Perks/civic-perks-osm-lu) | 14,628 | 0 | 2 | — | 1,707 KB |
| MC | 1 | [civic-perks-osm-mc](https://github.com/Civic-Perks/civic-perks-osm-mc) | 2,890 | 12 | 1 | 11 | 110 KB |
| MG | 1 | [civic-perks-osm-mg](https://github.com/Civic-Perks/civic-perks-osm-mg) | 51,042 | 21,763 | 5 | 8,837 | — |
| ML | 1 | [civic-perks-osm-ml](https://github.com/Civic-Perks/civic-perks-osm-ml) | 48,467 | 19,110 | 4 | 13,070 | — |
| MQ | 1 | [civic-perks-osm-mq](https://github.com/Civic-Perks/civic-perks-osm-mq) | 11,730 | 679 | 1 | 821 | — |
| MT | 1 | [civic-perks-osm-mt](https://github.com/Civic-Perks/civic-perks-osm-mt) | 24,766 | 690 | 2 | 413 | 1,052 KB |
| MX | 1 | [civic-perks-osm-mx](https://github.com/Civic-Perks/civic-perks-osm-mx) | 694,929 | 111,249 | 57 | 70,565 | 41,989 KB |
| MZ | 1 | [civic-perks-osm-mz](https://github.com/Civic-Perks/civic-perks-osm-mz) | 31,164 | 2,644 | 3 | 6,057 | 2,093 KB |
| NC | 1 | [civic-perks-osm-nc](https://github.com/Civic-Perks/civic-perks-osm-nc) | 20,697 | 615 | 2 | 2,389 | — |
| NE | 1 | [civic-perks-osm-ne](https://github.com/Civic-Perks/civic-perks-osm-ne) | 29,330 | 21,062 | 3 | 9,752 | — |
| NI | 1 | [civic-perks-osm-ni](https://github.com/Civic-Perks/civic-perks-osm-ni) | 60,124 | 28,417 | 5 | 15,286 | 4,922 KB |
| PA | 1 | [civic-perks-osm-pa](https://github.com/Civic-Perks/civic-perks-osm-pa) | 45,548 | 4,936 | 4 | 5,026 | 2,785 KB |
| PE | 1 | [civic-perks-osm-pe](https://github.com/Civic-Perks/civic-perks-osm-pe) | 319,960 | 90,463 | 28 | 50,710 | 21,924 KB |
| PF | 1 | [civic-perks-osm-pf](https://github.com/Civic-Perks/civic-perks-osm-pf) | 19 | 10 | 1 | 8 | — |
| PM | 1 | [civic-perks-osm-pm](https://github.com/Civic-Perks/civic-perks-osm-pm) | 4,931 | 46 | 1 | 226 | — |
| PR | 1 | [civic-perks-osm-pr](https://github.com/Civic-Perks/civic-perks-osm-pr) | 61,620 | 6,161 | 5 | 4,648 | 3,375 KB |
| PT | 1 | [civic-perks-osm-pt](https://github.com/Civic-Perks/civic-perks-osm-pt) | 654,300 | 40,939 | 52 | 44,646 | 91,714 KB |
| PY | 1 | [civic-perks-osm-py](https://github.com/Civic-Perks/civic-perks-osm-py) | 84,672 | 8,634 | 7 | 9,813 | 5,179 KB |
| RE | 1 | [civic-perks-osm-re](https://github.com/Civic-Perks/civic-perks-osm-re) | 34,251 | 557 | 3 | 1,539 | — |
| RW | 1 | [civic-perks-osm-rw](https://github.com/Civic-Perks/civic-perks-osm-rw) | 9,963 | 850 | 1 | 2,200 | — |
| SC | 1 | [civic-perks-osm-sc](https://github.com/Civic-Perks/civic-perks-osm-sc) | 4,581 | 88 | 1 | 360 | — |
| SN | 1 | [civic-perks-osm-sn](https://github.com/Civic-Perks/civic-perks-osm-sn) | 42,563 | 9,958 | 4 | 6,311 | — |
| ST | 1 | [civic-perks-osm-st](https://github.com/Civic-Perks/civic-perks-osm-st) | 1,205 | 435 | 1 | 274 | 108 KB |
| SV | 1 | [civic-perks-osm-sv](https://github.com/Civic-Perks/civic-perks-osm-sv) | 40,050 | 5,147 | 4 | 3,922 | 2,393 KB |
| TD | 1 | [civic-perks-osm-td](https://github.com/Civic-Perks/civic-perks-osm-td) | 26,680 | 22,671 | 3 | 12,310 | — |
| TG | 1 | [civic-perks-osm-tg](https://github.com/Civic-Perks/civic-perks-osm-tg) | 37,117 | 1,891 | 3 | 3,816 | — |
| TK | 1 | [civic-perks-osm-tk](https://github.com/Civic-Perks/civic-perks-osm-tk) | 321 | 22 | 1 | 105 | 32 KB |
| TL | 1 | [civic-perks-osm-tl](https://github.com/Civic-Perks/civic-perks-osm-tl) | 7,131 | 2,865 | 1 | 1,322 | 582 KB |
| UY | 1 | [civic-perks-osm-uy](https://github.com/Civic-Perks/civic-perks-osm-uy) | 41,953 | 2,663 | 4 | 5,458 | 2,661 KB |
| VE | 1 | [civic-perks-osm-ve](https://github.com/Civic-Perks/civic-perks-osm-ve) | 123,928 | 38,595 | 11 | 23,100 | 8,997 KB |
| VU | 1 | [civic-perks-osm-vu](https://github.com/Civic-Perks/civic-perks-osm-vu) | 3,729 | 1,024 | 1 | 1,126 | — |
| WF | 1 | [civic-perks-osm-wf](https://github.com/Civic-Perks/civic-perks-osm-wf) | 509 | 70 | 1 | 135 | — |
| YT | 1 | [civic-perks-osm-yt](https://github.com/Civic-Perks/civic-perks-osm-yt) | 11,224 | 223 | 1 | 344 | — |

## The named datasets

| Repository | What it is | Size |
| --- | --- | --- |
| [civic-perks-osm-data](https://github.com/Civic-Perks/civic-perks-osm-data) | cells | 340,738 KB |
| [civic-perks-osm-mirror](https://github.com/Civic-Perks/civic-perks-osm-mirror) | mirror | 28,768 KB |
| [civic-perks-osm-quiz](https://github.com/Civic-Perks/civic-perks-osm-quiz) | quiz | 15,185 KB |

## Fetch a country's data

```bash
npm run osm:repos                                     # dry run: the totals
npm run osm:repos -- --write                          # rewrite the list and this page
npm run osm:repos -- --offline                        # no API: the cuts on this machine
npm run osm:fetch -- --country PT                     # index.json and every part
npm run osm:fetch -- --country PT --cells              # and the cell index
npm run osm:fetch -- --country PT --country BR --dry  # what would be read
npm run osm:fetch -- --list                           # which countries can be fetched
```

`osm:fetch` reads one repository into `mirror/countries-fetched/<name-without-prefix>/` (git-ignored),
checks each part's own `count` against the rows it holds, and writes a `_source.json` naming the
repository, the branch and the day. It never writes to GitHub, never needs a token for a public
repository, and never fetches a `.pbf`.

The cells builder reads the same layout, so a fetched country can be cut into cells without the
original extract:

```bash
node mirror/scripts/build-place-cells.mjs --country PT --countries-root mirror/countries-fetched
```

The named datasets are read by their own routes in the Worker; `osm:fetch` accepts a repository name
with `--repo` for those.
