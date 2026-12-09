# Every OSM repository, and how to fetch one

239 repositories under `Civic-Perks`, 239 countries, 27,817,862 named places and 1,277,808 place cells. **Generated 2026-12-09** from the cuts on this machine; the machine-readable list is `data/osm-repositories.json`.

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
| AD | 1 | [civic-perks-osm-ad](https://github.com/Civic-Perks/civic-perks-osm-ad) | 1,712 | 180 | 1 | 195 | — |
| AE | 1 | [civic-perks-osm-ae](https://github.com/Civic-Perks/civic-perks-osm-ae) | 47,450 | 1,837 | 5 | 2,718 | — |
| AF | 1 | [civic-perks-osm-af](https://github.com/Civic-Perks/civic-perks-osm-af) | 4,449 | 3,865 | 1 | 1,430 | — |
| AG | 1 | [civic-perks-osm-ag](https://github.com/Civic-Perks/civic-perks-osm-ag) | 944 | 126 | 1 | 143 | — |
| AI | 1 | [civic-perks-osm-ai](https://github.com/Civic-Perks/civic-perks-osm-ai) | 209 | 46 | 1 | 46 | — |
| AL | 1 | [civic-perks-osm-al](https://github.com/Civic-Perks/civic-perks-osm-al) | 24,640 | 4,712 | 3 | 2,603 | — |
| AM | 1 | [civic-perks-osm-am](https://github.com/Civic-Perks/civic-perks-osm-am) | 16,905 | 2,493 | 2 | 1,868 | — |
| AO | 1 | [civic-perks-osm-ao](https://github.com/Civic-Perks/civic-perks-osm-ao) | 13,409 | 4,484 | 2 | 1,951 | — |
| AQ | 1 | [civic-perks-osm-aq](https://github.com/Civic-Perks/civic-perks-osm-aq) | 353 | 358 | 1 | 203 | — |
| AR | 1 | [civic-perks-osm-ar](https://github.com/Civic-Perks/civic-perks-osm-ar) | 281,675 | 53,830 | 26 | 30,482 | — |
| AS | 1 | [civic-perks-osm-as](https://github.com/Civic-Perks/civic-perks-osm-as) | 122 | 89 | 1 | 52 | — |
| AT | 1 | [civic-perks-osm-at](https://github.com/Civic-Perks/civic-perks-osm-at) | 244,434 | 52,558 | 22 | 31,890 | — |
| AU | 1 | [civic-perks-osm-au](https://github.com/Civic-Perks/civic-perks-osm-au) | 326,531 | 30,699 | 29 | 45,502 | — |
| AW | 1 | [civic-perks-osm-aw](https://github.com/Civic-Perks/civic-perks-osm-aw) | 2,128 | 134 | 1 | 131 | — |
| AX | 1 | [civic-perks-osm-ax](https://github.com/Civic-Perks/civic-perks-osm-ax) | 1,193 | 331 | 1 | 325 | — |
| AZ | 1 | [civic-perks-osm-az](https://github.com/Civic-Perks/civic-perks-osm-az) | 37,880 | 9,554 | 4 | 5,705 | — |
| BA | 1 | [civic-perks-osm-ba](https://github.com/Civic-Perks/civic-perks-osm-ba) | 26,801 | 14,606 | 3 | 4,566 | — |
| BB | 1 | [civic-perks-osm-bb](https://github.com/Civic-Perks/civic-perks-osm-bb) | 2,786 | 815 | 1 | 265 | — |
| BD | 1 | [civic-perks-osm-bd](https://github.com/Civic-Perks/civic-perks-osm-bd) | 86,832 | 6,588 | 11 | 11,546 | — |
| BE | 1 | [civic-perks-osm-be](https://github.com/Civic-Perks/civic-perks-osm-be) | 190,531 | 15,584 | 16 | 20,285 | — |
| BF | 1 | [civic-perks-osm-bf](https://github.com/Civic-Perks/civic-perks-osm-bf) | 13,745 | 15,584 | 2 | 5,435 | — |
| BG | 1 | [civic-perks-osm-bg](https://github.com/Civic-Perks/civic-perks-osm-bg) | 64,998 | 9,835 | 9 | 7,953 | — |
| BH | 1 | [civic-perks-osm-bh](https://github.com/Civic-Perks/civic-perks-osm-bh) | 10,493 | 118 | 1 | 317 | — |
| BI | 1 | [civic-perks-osm-bi](https://github.com/Civic-Perks/civic-perks-osm-bi) | 3,072 | 1,718 | 1 | 990 | — |
| BJ | 1 | [civic-perks-osm-bj](https://github.com/Civic-Perks/civic-perks-osm-bj) | 16,313 | 13,726 | 2 | 2,478 | — |
| BL | 1 | [civic-perks-osm-bl](https://github.com/Civic-Perks/civic-perks-osm-bl) | 359 | 59 | 1 | 23 | — |
| BM | 1 | [civic-perks-osm-bm](https://github.com/Civic-Perks/civic-perks-osm-bm) | 1,177 | 21 | 1 | 90 | — |
| BN | 1 | [civic-perks-osm-bn](https://github.com/Civic-Perks/civic-perks-osm-bn) | 5,779 | 261 | 1 | 444 | — |
| BO | 1 | [civic-perks-osm-bo](https://github.com/Civic-Perks/civic-perks-osm-bo) | 60,302 | 25,705 | 6 | 10,962 | — |
| BR | 1 | [civic-perks-osm-br](https://github.com/Civic-Perks/civic-perks-osm-br) | 608,748 | 258,174 | 58 | 86,701 | — |
| BS | 1 | [civic-perks-osm-bs](https://github.com/Civic-Perks/civic-perks-osm-bs) | 3,611 | 287 | 1 | 530 | — |
| BT | 1 | [civic-perks-osm-bt](https://github.com/Civic-Perks/civic-perks-osm-bt) | 6,425 | 1,456 | 1 | 1,052 | — |
| BV | 1 | [civic-perks-osm-bv](https://github.com/Civic-Perks/civic-perks-osm-bv) | 27 | 8 | 1 | 21 | — |
| BW | 1 | [civic-perks-osm-bw](https://github.com/Civic-Perks/civic-perks-osm-bw) | 5,091 | 693 | 1 | 1,784 | — |
| BY | 1 | [civic-perks-osm-by](https://github.com/Civic-Perks/civic-perks-osm-by) | 110,322 | 40,864 | 17 | 14,962 | — |
| BZ | 1 | [civic-perks-osm-bz](https://github.com/Civic-Perks/civic-perks-osm-bz) | 7,644 | 833 | 1 | 956 | — |
| CC | 1 | [civic-perks-osm-cc](https://github.com/Civic-Perks/civic-perks-osm-cc) | 33 | 2 | 1 | 14 | — |
| CD | 1 | [civic-perks-osm-cd](https://github.com/Civic-Perks/civic-perks-osm-cd) | 27,918 | 17,902 | 3 | 6,123 | — |
| CF | 1 | [civic-perks-osm-cf](https://github.com/Civic-Perks/civic-perks-osm-cf) | 2,121 | 4,693 | 1 | 1,221 | — |
| CG | 1 | [civic-perks-osm-cg](https://github.com/Civic-Perks/civic-perks-osm-cg) | 5,011 | 1,750 | 1 | 651 | — |
| CH | 1 | [civic-perks-osm-ch](https://github.com/Civic-Perks/civic-perks-osm-ch) | 202,210 | 75,984 | 17 | 22,087 | — |
| CI | 1 | [civic-perks-osm-ci](https://github.com/Civic-Perks/civic-perks-osm-ci) | 52,117 | 11,639 | 5 | 3,505 | — |
| CK | 1 | [civic-perks-osm-ck](https://github.com/Civic-Perks/civic-perks-osm-ck) | 537 | 89 | 1 | 90 | — |
| CL | 1 | [civic-perks-osm-cl](https://github.com/Civic-Perks/civic-perks-osm-cl) | 130,596 | 29,132 | 12 | 15,650 | — |
| CM | 1 | [civic-perks-osm-cm](https://github.com/Civic-Perks/civic-perks-osm-cm) | 63,091 | 13,555 | 5 | 6,773 | — |
| CN | 1 | [civic-perks-osm-cn](https://github.com/Civic-Perks/civic-perks-osm-cn) | 469,917 | 591,822 | 52 | 110,691 | — |
| CO | 1 | [civic-perks-osm-co](https://github.com/Civic-Perks/civic-perks-osm-co) | 176,401 | 64,326 | 16 | 30,438 | — |
| CR | 1 | [civic-perks-osm-cr](https://github.com/Civic-Perks/civic-perks-osm-cr) | 60,575 | 9,497 | 6 | 7,097 | — |
| CU | 1 | [civic-perks-osm-cu](https://github.com/Civic-Perks/civic-perks-osm-cu) | 51,270 | 8,988 | 5 | 4,957 | — |
| CV | 1 | [civic-perks-osm-cv](https://github.com/Civic-Perks/civic-perks-osm-cv) | 3,416 | 762 | 1 | 464 | — |
| CW | 1 | [civic-perks-osm-cw](https://github.com/Civic-Perks/civic-perks-osm-cw) | 3,044 | 394 | 1 | 206 | — |
| CX | 1 | [civic-perks-osm-cx](https://github.com/Civic-Perks/civic-perks-osm-cx) | 68 | 6 | 1 | 21 | — |
| CY | 1 | [civic-perks-osm-cy](https://github.com/Civic-Perks/civic-perks-osm-cy) | 24,915 | 1,042 | 3 | 2,344 | — |
| CZ | 1 | [civic-perks-osm-cz](https://github.com/Civic-Perks/civic-perks-osm-cz) | 224,108 | 58,658 | 21 | 36,820 | — |
| DJ | 1 | [civic-perks-osm-dj](https://github.com/Civic-Perks/civic-perks-osm-dj) | 6,632 | 275 | 1 | 3,746 | — |
| DK | 1 | [civic-perks-osm-dk](https://github.com/Civic-Perks/civic-perks-osm-dk) | 465,684 | 13,420 | 35 | — | — |
| DM | 1 | [civic-perks-osm-dm](https://github.com/Civic-Perks/civic-perks-osm-dm) | 1,763 | 805 | 1 | — | — |
| DO | 1 | [civic-perks-osm-do](https://github.com/Civic-Perks/civic-perks-osm-do) | 51,137 | 5,152 | 5 | 4,435 | — |
| DZ | 1 | [civic-perks-osm-dz](https://github.com/Civic-Perks/civic-perks-osm-dz) | 220,845 | 14,429 | 20 | — | — |
| EC | 1 | [civic-perks-osm-ec](https://github.com/Civic-Perks/civic-perks-osm-ec) | 201,003 | 21,072 | 17 | 20,444 | — |
| EE | 1 | [civic-perks-osm-ee](https://github.com/Civic-Perks/civic-perks-osm-ee) | 147,197 | 9,067 | 12 | — | — |
| EG | 1 | [civic-perks-osm-eg](https://github.com/Civic-Perks/civic-perks-osm-eg) | 100,340 | 11,304 | 10 | — | — |
| EH | 1 | [civic-perks-osm-eh](https://github.com/Civic-Perks/civic-perks-osm-eh) | 4,250 | 165 | 1 | — | — |
| ER | 1 | [civic-perks-osm-er](https://github.com/Civic-Perks/civic-perks-osm-er) | 4,016 | 620 | 1 | — | — |
| ES | 1 | [civic-perks-osm-es](https://github.com/Civic-Perks/civic-perks-osm-es) | 2,604,532 | 679,339 | 200 | 196,325 | — |
| ET | 1 | [civic-perks-osm-et](https://github.com/Civic-Perks/civic-perks-osm-et) | 45,168 | 18,272 | 4 | — | — |
| FI | 1 | [civic-perks-osm-fi](https://github.com/Civic-Perks/civic-perks-osm-fi) | 657,699 | 24,511 | 50 | — | — |
| FJ | 1 | [civic-perks-osm-fj](https://github.com/Civic-Perks/civic-perks-osm-fj) | 13,595 | 629 | 2 | — | — |
| FK | 1 | [civic-perks-osm-fk](https://github.com/Civic-Perks/civic-perks-osm-fk) | 3,419 | 446 | 1 | — | — |
| FM | 1 | [civic-perks-osm-fm](https://github.com/Civic-Perks/civic-perks-osm-fm) | 1,875 | 320 | 1 | — | — |
| FO | 1 | [civic-perks-osm-fo](https://github.com/Civic-Perks/civic-perks-osm-fo) | 13,113 | 2,186 | 1 | — | — |
| GA | 1 | [civic-perks-osm-ga](https://github.com/Civic-Perks/civic-perks-osm-ga) | 8,372 | 1,285 | 1 | 1,650 | — |
| GD | 1 | [civic-perks-osm-gd](https://github.com/Civic-Perks/civic-perks-osm-gd) | 2,192 | 145 | 1 | — | — |
| GE | 1 | [civic-perks-osm-ge](https://github.com/Civic-Perks/civic-perks-osm-ge) | 110,800 | 6,508 | 12 | — | — |
| GF | 1 | [civic-perks-osm-gf](https://github.com/Civic-Perks/civic-perks-osm-gf) | 12,725 | 1,221 | 2 | 1,364 | — |
| GG | 1 | [civic-perks-osm-gg](https://github.com/Civic-Perks/civic-perks-osm-gg) | 4,998 | 60 | 1 | — | — |
| GH | 1 | [civic-perks-osm-gh](https://github.com/Civic-Perks/civic-perks-osm-gh) | 62,372 | 9,554 | 5 | — | — |
| GI | 1 | [civic-perks-osm-gi](https://github.com/Civic-Perks/civic-perks-osm-gi) | 2,584 | 19 | 1 | — | — |
| GL | 1 | [civic-perks-osm-gl](https://github.com/Civic-Perks/civic-perks-osm-gl) | 18,870 | 534 | 2 | — | — |
| GM | 1 | [civic-perks-osm-gm](https://github.com/Civic-Perks/civic-perks-osm-gm) | 4,753 | 1,488 | 1 | — | — |
| GN | 1 | [civic-perks-osm-gn](https://github.com/Civic-Perks/civic-perks-osm-gn) | 21,769 | 12,499 | 2 | — | — |
| GP | 1 | [civic-perks-osm-gp](https://github.com/Civic-Perks/civic-perks-osm-gp) | 18,970 | 1,243 | 2 | 1,222 | — |
| GQ | 1 | [civic-perks-osm-gq](https://github.com/Civic-Perks/civic-perks-osm-gq) | 2,265 | 209 | 1 | 438 | — |
| GR | 1 | [civic-perks-osm-gr](https://github.com/Civic-Perks/civic-perks-osm-gr) | 381,055 | 17,828 | 39 | — | — |
| GS | 1 | [civic-perks-osm-gs](https://github.com/Civic-Perks/civic-perks-osm-gs) | 934 | 231 | 1 | — | — |
| GT | 1 | [civic-perks-osm-gt](https://github.com/Civic-Perks/civic-perks-osm-gt) | 58,436 | 10,841 | 5 | 7,625 | — |
| GU | 1 | [civic-perks-osm-gu](https://github.com/Civic-Perks/civic-perks-osm-gu) | 3,485 | 15 | 1 | — | — |
| GW | 1 | [civic-perks-osm-gw](https://github.com/Civic-Perks/civic-perks-osm-gw) | 2,236 | 1,077 | 1 | 879 | — |
| GY | 1 | [civic-perks-osm-gy](https://github.com/Civic-Perks/civic-perks-osm-gy) | 8,200 | 1,273 | 1 | — | — |
| HK | 1 | [civic-perks-osm-hk](https://github.com/Civic-Perks/civic-perks-osm-hk) | 118,644 | 2,741 | 12 | — | — |
| HM | 1 | [civic-perks-osm-hm](https://github.com/Civic-Perks/civic-perks-osm-hm) | 91 | 24 | 1 | — | — |
| HN | 1 | [civic-perks-osm-hn](https://github.com/Civic-Perks/civic-perks-osm-hn) | 33,778 | 6,530 | 3 | 5,453 | — |
| HR | 1 | [civic-perks-osm-hr](https://github.com/Civic-Perks/civic-perks-osm-hr) | 222,890 | 25,910 | 17 | — | — |
| HT | 1 | [civic-perks-osm-ht](https://github.com/Civic-Perks/civic-perks-osm-ht) | 42,559 | 5,252 | 4 | 4,077 | — |
| HU | 1 | [civic-perks-osm-hu](https://github.com/Civic-Perks/civic-perks-osm-hu) | 544,876 | 20,172 | 45 | — | — |
| ID | 1 | [civic-perks-osm-id](https://github.com/Civic-Perks/civic-perks-osm-id) | 691,169 | 116,764 | 57 | — | — |
| IE | 1 | [civic-perks-osm-ie](https://github.com/Civic-Perks/civic-perks-osm-ie) | 446,115 | 18,157 | 34 | 57,513 | — |
| IL | 1 | [civic-perks-osm-il](https://github.com/Civic-Perks/civic-perks-osm-il) | 154,588 | 3,675 | 17 | — | — |
| IM | 1 | [civic-perks-osm-im](https://github.com/Civic-Perks/civic-perks-osm-im) | 9,092 | 1,353 | 1 | — | — |
| IN | 1 | [civic-perks-osm-in](https://github.com/Civic-Perks/civic-perks-osm-in) | 1,413,365 | 317,265 | 115 | — | — |
| IO | 1 | [civic-perks-osm-io](https://github.com/Civic-Perks/civic-perks-osm-io) | 389 | 12 | 1 | — | — |
| IQ | 1 | [civic-perks-osm-iq](https://github.com/Civic-Perks/civic-perks-osm-iq) | 203,128 | 21,952 | 27 | — | — |
| IR | 1 | [civic-perks-osm-ir](https://github.com/Civic-Perks/civic-perks-osm-ir) | 407,098 | 57,301 | 56 | — | — |
| IS | 1 | [civic-perks-osm-is](https://github.com/Civic-Perks/civic-perks-osm-is) | 44,136 | 1,901 | 4 | — | — |
| JE | 1 | [civic-perks-osm-je](https://github.com/Civic-Perks/civic-perks-osm-je) | 6,721 | 120 | 1 | — | — |
| JM | 1 | [civic-perks-osm-jm](https://github.com/Civic-Perks/civic-perks-osm-jm) | 15,256 | 2,577 | 2 | — | — |
| JO | 1 | [civic-perks-osm-jo](https://github.com/Civic-Perks/civic-perks-osm-jo) | 28,326 | 3,766 | 3 | — | — |
| KE | 1 | [civic-perks-osm-ke](https://github.com/Civic-Perks/civic-perks-osm-ke) | 123,190 | 11,129 | 10 | — | — |
| KG | 1 | [civic-perks-osm-kg](https://github.com/Civic-Perks/civic-perks-osm-kg) | 50,798 | 3,848 | 6 | — | — |
| KH | 1 | [civic-perks-osm-kh](https://github.com/Civic-Perks/civic-perks-osm-kh) | 37,352 | 2,119 | 4 | — | — |
| KI | 1 | [civic-perks-osm-ki](https://github.com/Civic-Perks/civic-perks-osm-ki) | 1,336 | 168 | 1 | — | — |
| KM | 1 | [civic-perks-osm-km](https://github.com/Civic-Perks/civic-perks-osm-km) | 2,228 | 301 | 1 | 284 | — |
| KN | 1 | [civic-perks-osm-kn](https://github.com/Civic-Perks/civic-perks-osm-kn) | 2,809 | 101 | 1 | — | — |
| KP | 1 | [civic-perks-osm-kp](https://github.com/Civic-Perks/civic-perks-osm-kp) | 24,295 | 5,817 | 2 | — | — |
| KR | 1 | [civic-perks-osm-kr](https://github.com/Civic-Perks/civic-perks-osm-kr) | 897,556 | 22,306 | 85 | — | — |
| KW | 1 | [civic-perks-osm-kw](https://github.com/Civic-Perks/civic-perks-osm-kw) | 21,070 | 217 | 3 | — | — |
| KY | 1 | [civic-perks-osm-ky](https://github.com/Civic-Perks/civic-perks-osm-ky) | 3,018 | 94 | 1 | — | — |
| KZ | 1 | [civic-perks-osm-kz](https://github.com/Civic-Perks/civic-perks-osm-kz) | 189,399 | 15,952 | 19 | — | — |
| LA | 1 | [civic-perks-osm-la](https://github.com/Civic-Perks/civic-perks-osm-la) | 27,692 | 6,613 | 3 | — | — |
| LB | 1 | [civic-perks-osm-lb](https://github.com/Civic-Perks/civic-perks-osm-lb) | 27,209 | 2,002 | 3 | — | — |
| LC | 1 | [civic-perks-osm-lc](https://github.com/Civic-Perks/civic-perks-osm-lc) | 5,475 | 553 | 1 | — | — |
| LI | 1 | [civic-perks-osm-li](https://github.com/Civic-Perks/civic-perks-osm-li) | 1,003 | 110 | 1 | 122 | — |
| LK | 1 | [civic-perks-osm-lk](https://github.com/Civic-Perks/civic-perks-osm-lk) | 94,612 | 7,024 | 8 | — | — |
| LR | 1 | [civic-perks-osm-lr](https://github.com/Civic-Perks/civic-perks-osm-lr) | 36,200 | 15,940 | 3 | — | — |
| LS | 1 | [civic-perks-osm-ls](https://github.com/Civic-Perks/civic-perks-osm-ls) | 25,831 | 7,302 | 2 | — | — |
| LT | 1 | [civic-perks-osm-lt](https://github.com/Civic-Perks/civic-perks-osm-lt) | 137,104 | 22,563 | 11 | — | — |
| LU | 1 | [civic-perks-osm-lu](https://github.com/Civic-Perks/civic-perks-osm-lu) | 14,628 | 0 | 2 | — | — |
| LV | 1 | [civic-perks-osm-lv](https://github.com/Civic-Perks/civic-perks-osm-lv) | 143,799 | 77,374 | 11 | — | — |
| LY | 1 | [civic-perks-osm-ly](https://github.com/Civic-Perks/civic-perks-osm-ly) | 61,845 | 1,623 | 8 | — | — |
| MA | 1 | [civic-perks-osm-ma](https://github.com/Civic-Perks/civic-perks-osm-ma) | 134,822 | 15,025 | 13 | — | — |
| MC | 1 | [civic-perks-osm-mc](https://github.com/Civic-Perks/civic-perks-osm-mc) | 2,890 | 12 | 1 | 11 | — |
| MD | 1 | [civic-perks-osm-md](https://github.com/Civic-Perks/civic-perks-osm-md) | 94,272 | 2,318 | 8 | — | — |
| ME | 1 | [civic-perks-osm-me](https://github.com/Civic-Perks/civic-perks-osm-me) | 32,208 | 6,485 | 3 | — | — |
| MF | 1 | [civic-perks-osm-mf](https://github.com/Civic-Perks/civic-perks-osm-mf) | 3,902 | 39 | 1 | — | — |
| MG | 1 | [civic-perks-osm-mg](https://github.com/Civic-Perks/civic-perks-osm-mg) | 51,042 | 21,763 | 5 | 8,837 | — |
| MH | 1 | [civic-perks-osm-mh](https://github.com/Civic-Perks/civic-perks-osm-mh) | 1,425 | 72 | 1 | — | — |
| MK | 1 | [civic-perks-osm-mk](https://github.com/Civic-Perks/civic-perks-osm-mk) | 28,199 | 2,829 | 3 | — | — |
| ML | 1 | [civic-perks-osm-ml](https://github.com/Civic-Perks/civic-perks-osm-ml) | 48,467 | 19,110 | 4 | 13,070 | — |
| MM | 1 | [civic-perks-osm-mm](https://github.com/Civic-Perks/civic-perks-osm-mm) | 146,401 | 62,853 | 15 | — | — |
| MN | 1 | [civic-perks-osm-mn](https://github.com/Civic-Perks/civic-perks-osm-mn) | 58,185 | 1,050 | 6 | — | — |
| MO | 1 | [civic-perks-osm-mo](https://github.com/Civic-Perks/civic-perks-osm-mo) | 14,122 | 63 | 2 | — | — |
| MP | 1 | [civic-perks-osm-mp](https://github.com/Civic-Perks/civic-perks-osm-mp) | 1,080 | 63 | 1 | — | — |
| MQ | 1 | [civic-perks-osm-mq](https://github.com/Civic-Perks/civic-perks-osm-mq) | 11,730 | 679 | 1 | 821 | — |
| MR | 1 | [civic-perks-osm-mr](https://github.com/Civic-Perks/civic-perks-osm-mr) | 19,673 | 3,115 | 2 | — | — |
| MS | 1 | [civic-perks-osm-ms](https://github.com/Civic-Perks/civic-perks-osm-ms) | 425 | 78 | 1 | — | — |
| MT | 1 | [civic-perks-osm-mt](https://github.com/Civic-Perks/civic-perks-osm-mt) | 24,766 | 690 | 2 | 413 | — |
| MU | 1 | [civic-perks-osm-mu](https://github.com/Civic-Perks/civic-perks-osm-mu) | 15,388 | 630 | 2 | — | — |
| MV | 1 | [civic-perks-osm-mv](https://github.com/Civic-Perks/civic-perks-osm-mv) | 17,978 | 43 | 2 | — | — |
| MW | 1 | [civic-perks-osm-mw](https://github.com/Civic-Perks/civic-perks-osm-mw) | 27,239 | 2,590 | 2 | — | — |
| MX | 1 | [civic-perks-osm-mx](https://github.com/Civic-Perks/civic-perks-osm-mx) | 694,929 | 111,249 | 57 | 70,565 | — |
| MY | 1 | [civic-perks-osm-my](https://github.com/Civic-Perks/civic-perks-osm-my) | 278,630 | 17,986 | 23 | — | — |
| MZ | 1 | [civic-perks-osm-mz](https://github.com/Civic-Perks/civic-perks-osm-mz) | 31,164 | 2,644 | 3 | 6,057 | — |
| NA | 1 | [civic-perks-osm-na](https://github.com/Civic-Perks/civic-perks-osm-na) | 36,650 | 1,722 | 3 | — | — |
| NC | 1 | [civic-perks-osm-nc](https://github.com/Civic-Perks/civic-perks-osm-nc) | 20,697 | 615 | 2 | 2,389 | — |
| NE | 1 | [civic-perks-osm-ne](https://github.com/Civic-Perks/civic-perks-osm-ne) | 29,330 | 21,062 | 3 | 9,752 | — |
| NF | 1 | [civic-perks-osm-nf](https://github.com/Civic-Perks/civic-perks-osm-nf) | 723 | 19 | 1 | — | — |
| NG | 1 | [civic-perks-osm-ng](https://github.com/Civic-Perks/civic-perks-osm-ng) | 91,342 | 22,965 | 7 | — | — |
| NI | 1 | [civic-perks-osm-ni](https://github.com/Civic-Perks/civic-perks-osm-ni) | 60,124 | 28,417 | 5 | 15,286 | — |
| NL | 1 | [civic-perks-osm-nl](https://github.com/Civic-Perks/civic-perks-osm-nl) | 1,120,453 | 13,393 | 81 | — | — |
| NO | 1 | [civic-perks-osm-no](https://github.com/Civic-Perks/civic-perks-osm-no) | 697,514 | 218,151 | 53 | — | — |
| NP | 1 | [civic-perks-osm-np](https://github.com/Civic-Perks/civic-perks-osm-np) | 174,861 | 19,638 | 17 | — | — |
| NR | 1 | [civic-perks-osm-nr](https://github.com/Civic-Perks/civic-perks-osm-nr) | 323 | 149 | 1 | — | — |
| NU | 1 | [civic-perks-osm-nu](https://github.com/Civic-Perks/civic-perks-osm-nu) | 366 | 136 | 1 | — | — |
| NZ | 1 | [civic-perks-osm-nz](https://github.com/Civic-Perks/civic-perks-osm-nz) | 375,543 | 6,629 | 29 | 55,763 | — |
| OM | 1 | [civic-perks-osm-om](https://github.com/Civic-Perks/civic-perks-osm-om) | 37,285 | 3,924 | 4 | — | — |
| PA | 1 | [civic-perks-osm-pa](https://github.com/Civic-Perks/civic-perks-osm-pa) | 45,548 | 4,936 | 4 | 5,026 | — |
| PE | 1 | [civic-perks-osm-pe](https://github.com/Civic-Perks/civic-perks-osm-pe) | 319,960 | 90,463 | 28 | 50,710 | — |
| PF | 1 | [civic-perks-osm-pf](https://github.com/Civic-Perks/civic-perks-osm-pf) | 19 | 10 | 1 | 8 | — |
| PG | 1 | [civic-perks-osm-pg](https://github.com/Civic-Perks/civic-perks-osm-pg) | 27,767 | 14,845 | 3 | — | — |
| PH | 1 | [civic-perks-osm-ph](https://github.com/Civic-Perks/civic-perks-osm-ph) | 573,344 | 63,434 | 48 | — | — |
| PK | 1 | [civic-perks-osm-pk](https://github.com/Civic-Perks/civic-perks-osm-pk) | 144,071 | 32,844 | 13 | — | — |
| PM | 1 | [civic-perks-osm-pm](https://github.com/Civic-Perks/civic-perks-osm-pm) | 4,931 | 46 | 1 | 226 | — |
| PN | 1 | [civic-perks-osm-pn](https://github.com/Civic-Perks/civic-perks-osm-pn) | 65 | 7 | 1 | — | — |
| PR | 1 | [civic-perks-osm-pr](https://github.com/Civic-Perks/civic-perks-osm-pr) | 61,620 | 6,161 | 5 | 4,648 | — |
| PS | 1 | [civic-perks-osm-ps](https://github.com/Civic-Perks/civic-perks-osm-ps) | 57,660 | 1,750 | 7 | — | — |
| PT | 1 | [civic-perks-osm-pt](https://github.com/Civic-Perks/civic-perks-osm-pt) | 654,676 | 40,951 | 52 | 44,654 | — |
| PW | 1 | [civic-perks-osm-pw](https://github.com/Civic-Perks/civic-perks-osm-pw) | 1,127 | 58 | 1 | — | — |
| PY | 1 | [civic-perks-osm-py](https://github.com/Civic-Perks/civic-perks-osm-py) | 84,672 | 8,634 | 7 | 9,813 | — |
| QA | 1 | [civic-perks-osm-qa](https://github.com/Civic-Perks/civic-perks-osm-qa) | 25,546 | 149 | 2 | — | — |
| RE | 1 | [civic-perks-osm-re](https://github.com/Civic-Perks/civic-perks-osm-re) | 34,251 | 557 | 3 | 1,539 | — |
| RO | 1 | [civic-perks-osm-ro](https://github.com/Civic-Perks/civic-perks-osm-ro) | 363,866 | 20,173 | 29 | — | — |
| RS | 1 | [civic-perks-osm-rs](https://github.com/Civic-Perks/civic-perks-osm-rs) | 135,307 | 9,265 | 14 | — | — |
| RW | 1 | [civic-perks-osm-rw](https://github.com/Civic-Perks/civic-perks-osm-rw) | 9,963 | 850 | 1 | 2,200 | — |
| SA | 1 | [civic-perks-osm-sa](https://github.com/Civic-Perks/civic-perks-osm-sa) | 134,239 | 17,384 | 14 | — | — |
| SB | 1 | [civic-perks-osm-sb](https://github.com/Civic-Perks/civic-perks-osm-sb) | 5,009 | 482 | 1 | — | — |
| SC | 1 | [civic-perks-osm-sc](https://github.com/Civic-Perks/civic-perks-osm-sc) | 4,581 | 88 | 1 | 360 | — |
| SD | 1 | [civic-perks-osm-sd](https://github.com/Civic-Perks/civic-perks-osm-sd) | 46,005 | 14,755 | 5 | — | — |
| SE | 1 | [civic-perks-osm-se](https://github.com/Civic-Perks/civic-perks-osm-se) | 722,100 | 182,392 | 54 | — | — |
| SG | 1 | [civic-perks-osm-sg](https://github.com/Civic-Perks/civic-perks-osm-sg) | 79,161 | 863 | 7 | — | — |
| SH | 1 | [civic-perks-osm-sh](https://github.com/Civic-Perks/civic-perks-osm-sh) | 1,268 | 115 | 1 | — | — |
| SI | 1 | [civic-perks-osm-si](https://github.com/Civic-Perks/civic-perks-osm-si) | 144,130 | 11,071 | 12 | — | — |
| SJ | 1 | [civic-perks-osm-sj](https://github.com/Civic-Perks/civic-perks-osm-sj) | 2,807 | 77 | 1 | — | — |
| SK | 1 | [civic-perks-osm-sk](https://github.com/Civic-Perks/civic-perks-osm-sk) | 401,410 | 105,115 | 32 | — | — |
| SL | 1 | [civic-perks-osm-sl](https://github.com/Civic-Perks/civic-perks-osm-sl) | 18,182 | 9,400 | 2 | — | — |
| SM | 1 | [civic-perks-osm-sm](https://github.com/Civic-Perks/civic-perks-osm-sm) | 1,639 | 350 | 1 | — | — |
| SN | 1 | [civic-perks-osm-sn](https://github.com/Civic-Perks/civic-perks-osm-sn) | 42,563 | 9,958 | 4 | 6,311 | — |
| SO | 1 | [civic-perks-osm-so](https://github.com/Civic-Perks/civic-perks-osm-so) | 26,435 | 10,068 | 2 | — | — |
| SR | 1 | [civic-perks-osm-sr](https://github.com/Civic-Perks/civic-perks-osm-sr) | 7,295 | 685 | 1 | — | — |
| SS | 1 | [civic-perks-osm-ss](https://github.com/Civic-Perks/civic-perks-osm-ss) | 10,389 | 2,239 | 1 | — | — |
| ST | 1 | [civic-perks-osm-st](https://github.com/Civic-Perks/civic-perks-osm-st) | 1,205 | 435 | 1 | 274 | — |
| SV | 1 | [civic-perks-osm-sv](https://github.com/Civic-Perks/civic-perks-osm-sv) | 40,050 | 5,147 | 4 | 3,922 | — |
| SX | 1 | [civic-perks-osm-sx](https://github.com/Civic-Perks/civic-perks-osm-sx) | 2,838 | 29 | 1 | — | — |
| SY | 1 | [civic-perks-osm-sy](https://github.com/Civic-Perks/civic-perks-osm-sy) | 50,940 | 9,748 | 6 | — | — |
| SZ | 1 | [civic-perks-osm-sz](https://github.com/Civic-Perks/civic-perks-osm-sz) | 3,463 | 497 | 1 | — | — |
| TC | 1 | [civic-perks-osm-tc](https://github.com/Civic-Perks/civic-perks-osm-tc) | 1,565 | 25 | 1 | — | — |
| TD | 1 | [civic-perks-osm-td](https://github.com/Civic-Perks/civic-perks-osm-td) | 26,680 | 22,671 | 3 | 12,310 | — |
| TF | 1 | [civic-perks-osm-tf](https://github.com/Civic-Perks/civic-perks-osm-tf) | 38 | 2 | 1 | — | — |
| TG | 1 | [civic-perks-osm-tg](https://github.com/Civic-Perks/civic-perks-osm-tg) | 37,117 | 1,891 | 3 | 3,816 | — |
| TH | 1 | [civic-perks-osm-th](https://github.com/Civic-Perks/civic-perks-osm-th) | 312,901 | 24,453 | 34 | — | — |
| TJ | 1 | [civic-perks-osm-tj](https://github.com/Civic-Perks/civic-perks-osm-tj) | 32,122 | 3,612 | 4 | — | — |
| TK | 1 | [civic-perks-osm-tk](https://github.com/Civic-Perks/civic-perks-osm-tk) | 321 | 22 | 1 | 105 | — |
| TL | 1 | [civic-perks-osm-tl](https://github.com/Civic-Perks/civic-perks-osm-tl) | 7,131 | 2,865 | 1 | 1,322 | — |
| TM | 1 | [civic-perks-osm-tm](https://github.com/Civic-Perks/civic-perks-osm-tm) | 22,363 | 2,693 | 2 | — | — |
| TN | 1 | [civic-perks-osm-tn](https://github.com/Civic-Perks/civic-perks-osm-tn) | 59,381 | 1,993 | 6 | — | — |
| TO | 1 | [civic-perks-osm-to](https://github.com/Civic-Perks/civic-perks-osm-to) | 2,997 | 305 | 1 | — | — |
| TR | 1 | [civic-perks-osm-tr](https://github.com/Civic-Perks/civic-perks-osm-tr) | 709,392 | 84,317 | 59 | — | — |
| TT | 1 | [civic-perks-osm-tt](https://github.com/Civic-Perks/civic-perks-osm-tt) | 17,121 | 360 | 2 | — | — |
| TV | 1 | [civic-perks-osm-tv](https://github.com/Civic-Perks/civic-perks-osm-tv) | 287 | 23 | 1 | — | — |
| TW | 1 | [civic-perks-osm-tw](https://github.com/Civic-Perks/civic-perks-osm-tw) | 489,838 | 17,665 | 46 | — | — |
| TZ | 1 | [civic-perks-osm-tz](https://github.com/Civic-Perks/civic-perks-osm-tz) | 207,873 | 12,782 | 17 | — | — |
| UA | 1 | [civic-perks-osm-ua](https://github.com/Civic-Perks/civic-perks-osm-ua) | 804,152 | 55,143 | 90 | — | — |
| UG | 1 | [civic-perks-osm-ug](https://github.com/Civic-Perks/civic-perks-osm-ug) | 120,348 | 62,898 | 11 | — | — |
| UY | 1 | [civic-perks-osm-uy](https://github.com/Civic-Perks/civic-perks-osm-uy) | 41,953 | 2,663 | 4 | 5,458 | — |
| UZ | 1 | [civic-perks-osm-uz](https://github.com/Civic-Perks/civic-perks-osm-uz) | 117,371 | 14,106 | 11 | — | — |
| VA | 1 | [civic-perks-osm-va](https://github.com/Civic-Perks/civic-perks-osm-va) | 8,433 | 8 | 1 | — | — |
| VC | 1 | [civic-perks-osm-vc](https://github.com/Civic-Perks/civic-perks-osm-vc) | 2,675 | 115 | 1 | — | — |
| VE | 1 | [civic-perks-osm-ve](https://github.com/Civic-Perks/civic-perks-osm-ve) | 123,928 | 38,595 | 11 | 23,100 | — |
| VG | 1 | [civic-perks-osm-vg](https://github.com/Civic-Perks/civic-perks-osm-vg) | 1,798 | 36 | 1 | — | — |
| VI | 1 | [civic-perks-osm-vi](https://github.com/Civic-Perks/civic-perks-osm-vi) | 3,319 | 391 | 1 | — | — |
| VN | 1 | [civic-perks-osm-vn](https://github.com/Civic-Perks/civic-perks-osm-vn) | 209,730 | 22,639 | 20 | — | — |
| VU | 1 | [civic-perks-osm-vu](https://github.com/Civic-Perks/civic-perks-osm-vu) | 3,729 | 1,024 | 1 | 1,126 | — |
| WF | 1 | [civic-perks-osm-wf](https://github.com/Civic-Perks/civic-perks-osm-wf) | 509 | 70 | 1 | 135 | — |
| WS | 1 | [civic-perks-osm-ws](https://github.com/Civic-Perks/civic-perks-osm-ws) | 5,111 | 645 | 1 | — | — |
| XK | 1 | [civic-perks-osm-xk](https://github.com/Civic-Perks/civic-perks-osm-xk) | 26,977 | 2,209 | 3 | — | — |
| YE | 1 | [civic-perks-osm-ye](https://github.com/Civic-Perks/civic-perks-osm-ye) | 34,458 | 78,455 | 5 | — | — |
| YT | 1 | [civic-perks-osm-yt](https://github.com/Civic-Perks/civic-perks-osm-yt) | 11,224 | 223 | 1 | 344 | — |
| ZA | 1 | [civic-perks-osm-za](https://github.com/Civic-Perks/civic-perks-osm-za) | 324,791 | 9,713 | 25 | 66,104 | — |
| ZM | 1 | [civic-perks-osm-zm](https://github.com/Civic-Perks/civic-perks-osm-zm) | 43,585 | 1,604 | 4 | — | — |
| ZW | 1 | [civic-perks-osm-zw](https://github.com/Civic-Perks/civic-perks-osm-zw) | 28,002 | 1,367 | 3 | — | — |

## The named datasets

| Repository | What it is | Size |
| --- | --- | --- |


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
