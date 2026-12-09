# Civic Perks

**Make every walk count.** A free civic map game on **OpenStreetMap**: you walk your neighbourhood,
confirm what is already mapped, add what is missing, correct what is wrong — and every one of those
actions makes the open map better for everyone.

[**civic-perks.org**](https://civic-perks.org) · [How it works](https://civic-perks.org/documentation) ·
[About](https://civic-perks.org/about)

---

## Three ways to help, one account

Civic Perks runs on contributions. There is exactly one condition to make them: **sign in with
Google**. That is the whole gate — no invite, no application, no editor role to request. Signed in, you
can do all three of these.

### 1. Confirm the places that are already there

The map you walk is real OpenStreetMap data. When you stand in front of a pharmacy, a water fountain,
a bench, a shelter, a defibrillator, a lift — you can confirm it is there, still open, still correct.
Confirmation is the cheapest and most valuable edit there is: it is the difference between a place that
was mapped once in 2019 and a place a stranger can trust today.

### 2. Add the places nobody has mapped yet

If a shop, a service, a crossing, a ramp, a bin or a landmark exists on the ground and not on the map,
add it here: pick the category, place it where you are standing, name it, and it enters the shared
record with your confirmation behind it. Civic Perks keeps that record itself and never writes to
OpenStreetMap. A place nobody has mapped is added in Civic Perks' own card, at your fix; seven scouts
confirm it, and Civic Perks contributes it to OpenStreetMap itself — you never need an OSM account.

### 3. Correct and enrich what exists

Walk past a place and you can update it: opening hours, accessibility, a phone number, whether it takes
cards, whether the entrance is step-free, whether it is closed for good. Each detail you add is a real
OpenStreetMap tag, and it is what makes the map useful to a wheelchair user, a parent, a courier or a
council.

**What reaches OpenStreetMap.** Only what you publish there yourself. A confirmation, a new place or a
field update is stored by Civic Perks and shown to other scouts; the same sheet links to the place's
OpenStreetMap page, and Civic Perks contributes the places seven scouts confirmed under the ODbL, with the
attribution the licence requires. Nothing you contribute is
locked inside Civic Perks either: every sheet leads back to the open map, where the same fact can live
for good.

## Translate the app and every public page

All of the interface and all of the public links are translatable — the map screens, the sheets, the
alerts, the documentation, the legal desk, the about and support pages. Seventeen languages ship today;
the gaps are visible in the app, and a signed-in account is all you need to close one.

You do not have to be a developer. If you speak the language and you know the street vocabulary a
neighbourhood actually uses, you are the person this needs.

## Quizzes are public, and they get better the same way

The question bank behind the walks is published openly: it is built from the map and from open
reference data, never typed by hand, and it is readable by anyone. Like the translations, it is meant to
be improved by the people who use it — a question that reads badly, a place name in the wrong script, an
answer that is no longer true. Send the correction with the question in it and it goes back into the
bank.

## Send us an OpenStreetMap cell

We accept **OSM cells in JSON format only**, and we update each one as soon as we can — a reviewed cell
becomes part of the shared map, not a file that sits in an inbox. Anything in another format (PDF,
screenshot, spreadsheet, shapefile, a link to a download) cannot be applied and will be returned with
that sentence rather than silently dropped.

Send the file, with the area it covers, to **social @ civicperks.org**.

## What we will not do with your work

The map stays free to read and free to repair. Reporting is never paywalled, credits are never sold,
and no personal data is the product. There are no advertising trackers on the app.

## Get in touch

- General, media, community, cells and corrections: **social @ civicperks.org**
- Business and partnerships: **business @ civicperks.org**
- Privacy and data requests: **privacy @ civicperks.org**
- Security reports: [security.txt](https://civic-perks.org/.well-known/security.txt)

Civic Perks is an independent civic technology project, based in Porto, Portugal. Free to play, funded
by local partners and paid tools.

---

## Where it works, and where it is going

Civic Perks is not a country-by-country product: the same app opens anywhere OpenStreetMap has data.
What changes by country is what the app can answer from its own data instead of a live lookup, and
that is a data job we are doing now — every country already cut keeps its own places and its own cells,
and **the mapping of new countries continues country by country**. The table below is generated from
the published cuts; when one more country is ready, it appears there without anyone editing a list, and the same catalogue is served live at
[`/api/countries`](https://civic-perks.org/api/countries).

What is not claimed: the app is a public website, offered in fourteen languages, operated from one
place. It does not yet have a local company, a local support line or a local data-protection
representative in most of the countries it opens in, and its pages say so.

## The law, country by country

Legal questions are answered on a dedicated page per country, never in a single generic paragraph:
the data-protection framework that applies there (the GDPR inside the European Union and the EEA, and
each country's own statute elsewhere), the authority that enforces it, the OpenStreetMap licence the
data carries, and a plain reading of **why Civic Perks is a solution in that country — and where it is
not**. The index is [Countries, cells and the law](COUNTRIES.md); each row of the table below links its
own page.

The four facts every one of those pages returns to:

1. **The map is OpenStreetMap's**, under the ODbL, and Civic Perks contributes from its own account.
2. **The person is a Google sign-in** — no password, no address, no phone — and the walk stays on the
   phone.
3. **The content is public places only**: a home is never a place the app may add.
4. **The credits are not money**: earned walking, spent inside the app, never cashed out.

Those pages are research entry points written from public sources, not legal advice, and they say so.

## Business and governmental help to expand

Civic Perks is built so a partner can help without owning the app or the data:

- **A city** can publish the places it already knows (its public services, its waste and recycling
  feed, its emergency numbers) and let scouts keep them true; the app reads what the city publishes,
  links the city's own page, and never copies a private record.
- **A business** joins as a partner: an offer in the board, a place on the map, a matching programme
  for the neighbourhood it trades in. Partner listings are reviewed and appear only when approved.
- **A foundation or a public programme** can fund a country's cut, a translation pass or a
  neighbourhood pilot; the money funds the work, never a change in what the app records.
- **A government body** can adopt the published cuts and the civic briefs: everything the app knows
  about a street is already on the open map, and the briefs are public.

The invitation is one page: [Partner note](PARTNER-NOTE.md) for the shape of a partnership,
[Business readiness](BUSINESS-READINESS.md) for what is already built, and the
[support and donations](https://civic-perks.org/support) for the numbers.

## Repositories

| Repository | What it holds |
| --- | --- |
| [`Civic-Perks/civic-perks-osm-data`](https://github.com/Civic-Perks/civic-perks-osm-data) | The world cut: named places and cells the country cuts have not reached |
| [`Civic-Perks/civic-perks-osm-mirror`](https://github.com/Civic-Perks/civic-perks-osm-mirror) | The published datasets, the validator and the world places list |
| `Civic-Perks/civic-perks-osm-<cc>` | One per mapped country: its places and its cells, cut from that country's extract — listed with its legal page below |

<!-- countries:start (generated by scripts/country-coverage.mjs — do not edit by hand) -->

## Where Civic Perks is mapped

**239 countries are mapped today** — 27,817,862 named places cut from OpenStreetMap and published country by country, cells
included. Mapping a new country is a data job, not a new app: the country's extract is cut, its cells
are published with it, and the walk there is answered from our own data instead of a live lookup.
**The mapping of new countries is happening now**, country by country, and the list below is the
generated truth of what is done.

| Country | Named places | Data repository | Legal page |
| --- | --- | --- | --- |
| Afghanistan (`AF`) | 4,449 | [data](https://github.com/Civic-Perks/civic-perks-osm-af) | [law](COUNTRY-AF.md) |
| Åland Islands (`AX`) | 1,193 | [data](https://github.com/Civic-Perks/civic-perks-osm-ax) | [law](COUNTRY-AX.md) |
| Albania (`AL`) | 24,640 | [data](https://github.com/Civic-Perks/civic-perks-osm-al) | [law](COUNTRY-AL.md) |
| Algeria (`DZ`) | 220,845 | [data](https://github.com/Civic-Perks/civic-perks-osm-dz) | [law](COUNTRY-DZ.md) |
| American Samoa (`AS`) | 122 | [data](https://github.com/Civic-Perks/civic-perks-osm-as) | [law](COUNTRY-AS.md) |
| Andorra (`AD`) | 1,712 | [data](https://github.com/Civic-Perks/civic-perks-osm-ad) | [law](COUNTRY-AD.md) |
| Angola (`AO`) | 13,409 | [data](https://github.com/Civic-Perks/civic-perks-osm-ao) | [law](COUNTRY-AO.md) |
| Anguilla (`AI`) | 209 | [data](https://github.com/Civic-Perks/civic-perks-osm-ai) | [law](COUNTRY-AI.md) |
| Antarctica (`AQ`) | 353 | [data](https://github.com/Civic-Perks/civic-perks-osm-aq) | [law](COUNTRY-AQ.md) |
| Antigua and Barbuda (`AG`) | 944 | [data](https://github.com/Civic-Perks/civic-perks-osm-ag) | [law](COUNTRY-AG.md) |
| Argentina (`AR`) | 281,675 | [data](https://github.com/Civic-Perks/civic-perks-osm-ar) | [law](COUNTRY-AR.md) |
| Armenia (`AM`) | 16,905 | [data](https://github.com/Civic-Perks/civic-perks-osm-am) | [law](COUNTRY-AM.md) |
| Aruba (`AW`) | 2,128 | [data](https://github.com/Civic-Perks/civic-perks-osm-aw) | [law](COUNTRY-AW.md) |
| Australia (`AU`) | 326,531 | [data](https://github.com/Civic-Perks/civic-perks-osm-au) | [law](COUNTRY-AU.md) |
| Austria (`AT`) | 244,434 | [data](https://github.com/Civic-Perks/civic-perks-osm-at) | [law](COUNTRY-AT.md) |
| Azerbaijan (`AZ`) | 37,880 | [data](https://github.com/Civic-Perks/civic-perks-osm-az) | [law](COUNTRY-AZ.md) |
| Bahamas (`BS`) | 3,611 | [data](https://github.com/Civic-Perks/civic-perks-osm-bs) | [law](COUNTRY-BS.md) |
| Bahrain (`BH`) | 10,493 | [data](https://github.com/Civic-Perks/civic-perks-osm-bh) | [law](COUNTRY-BH.md) |
| Bangladesh (`BD`) | 86,832 | [data](https://github.com/Civic-Perks/civic-perks-osm-bd) | [law](COUNTRY-BD.md) |
| Barbados (`BB`) | 2,786 | [data](https://github.com/Civic-Perks/civic-perks-osm-bb) | [law](COUNTRY-BB.md) |
| Belarus (`BY`) | 110,322 | [data](https://github.com/Civic-Perks/civic-perks-osm-by) | [law](COUNTRY-BY.md) |
| Belgium (`BE`) | 190,531 | [data](https://github.com/Civic-Perks/civic-perks-osm-be) | [law](COUNTRY-BE.md) |
| Belize (`BZ`) | 7,644 | [data](https://github.com/Civic-Perks/civic-perks-osm-bz) | [law](COUNTRY-BZ.md) |
| Benin (`BJ`) | 16,313 | [data](https://github.com/Civic-Perks/civic-perks-osm-bj) | [law](COUNTRY-BJ.md) |
| Bermuda (`BM`) | 1,177 | [data](https://github.com/Civic-Perks/civic-perks-osm-bm) | [law](COUNTRY-BM.md) |
| Bhutan (`BT`) | 6,425 | [data](https://github.com/Civic-Perks/civic-perks-osm-bt) | [law](COUNTRY-BT.md) |
| Bolivia (`BO`) | 60,302 | [data](https://github.com/Civic-Perks/civic-perks-osm-bo) | [law](COUNTRY-BO.md) |
| Bosnia and Herzegovina (`BA`) | 26,801 | [data](https://github.com/Civic-Perks/civic-perks-osm-ba) | [law](COUNTRY-BA.md) |
| Botswana (`BW`) | 5,091 | [data](https://github.com/Civic-Perks/civic-perks-osm-bw) | [law](COUNTRY-BW.md) |
| Bouvet Island (`BV`) | 27 | [data](https://github.com/Civic-Perks/civic-perks-osm-bv) | [law](COUNTRY-BV.md) |
| Brazil (`BR`) | 608,748 | [data](https://github.com/Civic-Perks/civic-perks-osm-br) | [law](COUNTRY-BR.md) |
| British Indian Ocean Territory (`IO`) | 389 | [data](https://github.com/Civic-Perks/civic-perks-osm-io) | [law](COUNTRY-IO.md) |
| Brunei Darussalam (`BN`) | 5,779 | [data](https://github.com/Civic-Perks/civic-perks-osm-bn) | [law](COUNTRY-BN.md) |
| Bulgaria (`BG`) | 64,998 | [data](https://github.com/Civic-Perks/civic-perks-osm-bg) | [law](COUNTRY-BG.md) |
| Burkina Faso (`BF`) | 13,745 | [data](https://github.com/Civic-Perks/civic-perks-osm-bf) | [law](COUNTRY-BF.md) |
| Burundi (`BI`) | 3,072 | [data](https://github.com/Civic-Perks/civic-perks-osm-bi) | [law](COUNTRY-BI.md) |
| Cambodia (`KH`) | 37,352 | [data](https://github.com/Civic-Perks/civic-perks-osm-kh) | [law](COUNTRY-KH.md) |
| Cameroon (`CM`) | 63,091 | [data](https://github.com/Civic-Perks/civic-perks-osm-cm) | [law](COUNTRY-CM.md) |
| Cape Verde (`CV`) | 3,416 | [data](https://github.com/Civic-Perks/civic-perks-osm-cv) | [law](COUNTRY-CV.md) |
| Cayman Islands (`KY`) | 3,018 | [data](https://github.com/Civic-Perks/civic-perks-osm-ky) | [law](COUNTRY-KY.md) |
| Central African Republic (`CF`) | 2,121 | [data](https://github.com/Civic-Perks/civic-perks-osm-cf) | [law](COUNTRY-CF.md) |
| Chad (`TD`) | 26,680 | [data](https://github.com/Civic-Perks/civic-perks-osm-td) | [law](COUNTRY-TD.md) |
| Chile (`CL`) | 130,596 | [data](https://github.com/Civic-Perks/civic-perks-osm-cl) | [law](COUNTRY-CL.md) |
| Christmas Island (`CX`) | 68 | [data](https://github.com/Civic-Perks/civic-perks-osm-cx) | [law](COUNTRY-CX.md) |
| Cocos (Keeling) Islands (`CC`) | 33 | [data](https://github.com/Civic-Perks/civic-perks-osm-cc) | [law](COUNTRY-CC.md) |
| Colombia (`CO`) | 176,401 | [data](https://github.com/Civic-Perks/civic-perks-osm-co) | [law](COUNTRY-CO.md) |
| Comores (`KM`) | 2,228 | [data](https://github.com/Civic-Perks/civic-perks-osm-km) | [law](COUNTRY-KM.md) |
| Congo (Republic/Brazzaville) (`CG`) | 5,011 | [data](https://github.com/Civic-Perks/civic-perks-osm-cg) | [law](COUNTRY-CG.md) |
| Cook Islands (`CK`) | 537 | [data](https://github.com/Civic-Perks/civic-perks-osm-ck) | [law](COUNTRY-CK.md) |
| Costa Rica (`CR`) | 60,575 | [data](https://github.com/Civic-Perks/civic-perks-osm-cr) | [law](COUNTRY-CR.md) |
| Croatia (`HR`) | 222,890 | [data](https://github.com/Civic-Perks/civic-perks-osm-hr) | [law](COUNTRY-HR.md) |
| Cuba (`CU`) | 51,270 | [data](https://github.com/Civic-Perks/civic-perks-osm-cu) | [law](COUNTRY-CU.md) |
| Curaçao (`CW`) | 3,044 | [data](https://github.com/Civic-Perks/civic-perks-osm-cw) | [law](COUNTRY-CW.md) |
| Cyprus (`CY`) | 24,915 | [data](https://github.com/Civic-Perks/civic-perks-osm-cy) | [law](COUNTRY-CY.md) |
| Czech Republic (`CZ`) | 224,108 | [data](https://github.com/Civic-Perks/civic-perks-osm-cz) | [law](COUNTRY-CZ.md) |
| Democratic Republic of the Congo (`CD`) | 27,918 | [data](https://github.com/Civic-Perks/civic-perks-osm-cd) | [law](COUNTRY-CD.md) |
| Denmark (`DK`) | 465,684 | [data](https://github.com/Civic-Perks/civic-perks-osm-dk) | [law](COUNTRY-DK.md) |
| Djibouti (`DJ`) | 6,632 | [data](https://github.com/Civic-Perks/civic-perks-osm-dj) | [law](COUNTRY-DJ.md) |
| Dominica (`DM`) | 1,763 | [data](https://github.com/Civic-Perks/civic-perks-osm-dm) | [law](COUNTRY-DM.md) |
| Dominican Republic (`DO`) | 51,137 | [data](https://github.com/Civic-Perks/civic-perks-osm-do) | [law](COUNTRY-DO.md) |
| East Timor (`TL`) | 7,131 | [data](https://github.com/Civic-Perks/civic-perks-osm-tl) | [law](COUNTRY-TL.md) |
| Ecuador (`EC`) | 201,003 | [data](https://github.com/Civic-Perks/civic-perks-osm-ec) | [law](COUNTRY-EC.md) |
| Egypt (`EG`) | 100,340 | [data](https://github.com/Civic-Perks/civic-perks-osm-eg) | [law](COUNTRY-EG.md) |
| El Salvador (`SV`) | 40,050 | [data](https://github.com/Civic-Perks/civic-perks-osm-sv) | [law](COUNTRY-SV.md) |
| Equatorial Guinea (`GQ`) | 2,265 | [data](https://github.com/Civic-Perks/civic-perks-osm-gq) | [law](COUNTRY-GQ.md) |
| Eritrea (`ER`) | 4,016 | [data](https://github.com/Civic-Perks/civic-perks-osm-er) | [law](COUNTRY-ER.md) |
| Estonia (`EE`) | 147,197 | [data](https://github.com/Civic-Perks/civic-perks-osm-ee) | [law](COUNTRY-EE.md) |
| Ethiopia (`ET`) | 45,168 | [data](https://github.com/Civic-Perks/civic-perks-osm-et) | [law](COUNTRY-ET.md) |
| Falkland Islands (Malvinas) (`FK`) | 3,419 | [data](https://github.com/Civic-Perks/civic-perks-osm-fk) | [law](COUNTRY-FK.md) |
| Faroe Islands (`FO`) | 13,113 | [data](https://github.com/Civic-Perks/civic-perks-osm-fo) | [law](COUNTRY-FO.md) |
| Fiji (`FJ`) | 13,595 | [data](https://github.com/Civic-Perks/civic-perks-osm-fj) | [law](COUNTRY-FJ.md) |
| Finland (`FI`) | 657,699 | [data](https://github.com/Civic-Perks/civic-perks-osm-fi) | [law](COUNTRY-FI.md) |
| French Guiana (`GF`) | 12,725 | [data](https://github.com/Civic-Perks/civic-perks-osm-gf) | [law](COUNTRY-GF.md) |
| French Southern Territories (`TF`) | 38 | [data](https://github.com/Civic-Perks/civic-perks-osm-tf) | [law](COUNTRY-TF.md) |
| Gabon (`GA`) | 8,372 | [data](https://github.com/Civic-Perks/civic-perks-osm-ga) | [law](COUNTRY-GA.md) |
| Gambia (`GM`) | 4,753 | [data](https://github.com/Civic-Perks/civic-perks-osm-gm) | [law](COUNTRY-GM.md) |
| Georgia (`GE`) | 110,800 | [data](https://github.com/Civic-Perks/civic-perks-osm-ge) | [law](COUNTRY-GE.md) |
| Ghana (`GH`) | 62,372 | [data](https://github.com/Civic-Perks/civic-perks-osm-gh) | [law](COUNTRY-GH.md) |
| Gibraltar (`GI`) | 2,584 | [data](https://github.com/Civic-Perks/civic-perks-osm-gi) | [law](COUNTRY-GI.md) |
| Greece (`GR`) | 381,055 | [data](https://github.com/Civic-Perks/civic-perks-osm-gr) | [law](COUNTRY-GR.md) |
| Greenland (`GL`) | 18,870 | [data](https://github.com/Civic-Perks/civic-perks-osm-gl) | [law](COUNTRY-GL.md) |
| Grenada (`GD`) | 2,192 | [data](https://github.com/Civic-Perks/civic-perks-osm-gd) | [law](COUNTRY-GD.md) |
| Guadeloupe (`GP`) | 18,970 | [data](https://github.com/Civic-Perks/civic-perks-osm-gp) | [law](COUNTRY-GP.md) |
| Guam (`GU`) | 3,485 | [data](https://github.com/Civic-Perks/civic-perks-osm-gu) | [law](COUNTRY-GU.md) |
| Guatemala (`GT`) | 58,436 | [data](https://github.com/Civic-Perks/civic-perks-osm-gt) | [law](COUNTRY-GT.md) |
| Guernsey (`GG`) | 4,998 | [data](https://github.com/Civic-Perks/civic-perks-osm-gg) | [law](COUNTRY-GG.md) |
| Guinea (`GN`) | 21,769 | [data](https://github.com/Civic-Perks/civic-perks-osm-gn) | [law](COUNTRY-GN.md) |
| Guinea-Bissau (`GW`) | 2,236 | [data](https://github.com/Civic-Perks/civic-perks-osm-gw) | [law](COUNTRY-GW.md) |
| Guyana (`GY`) | 8,200 | [data](https://github.com/Civic-Perks/civic-perks-osm-gy) | [law](COUNTRY-GY.md) |
| Haiti (`HT`) | 42,559 | [data](https://github.com/Civic-Perks/civic-perks-osm-ht) | [law](COUNTRY-HT.md) |
| Heard Island and McDonald Islands (`HM`) | 91 | [data](https://github.com/Civic-Perks/civic-perks-osm-hm) | [law](COUNTRY-HM.md) |
| Holy See (Vatican City State) (`VA`) | 8,433 | [data](https://github.com/Civic-Perks/civic-perks-osm-va) | [law](COUNTRY-VA.md) |
| Honduras (`HN`) | 33,778 | [data](https://github.com/Civic-Perks/civic-perks-osm-hn) | [law](COUNTRY-HN.md) |
| Hong Kong (`HK`) | 118,644 | [data](https://github.com/Civic-Perks/civic-perks-osm-hk) | [law](COUNTRY-HK.md) |
| Hungary (`HU`) | 544,876 | [data](https://github.com/Civic-Perks/civic-perks-osm-hu) | [law](COUNTRY-HU.md) |
| Iceland (`IS`) | 44,136 | [data](https://github.com/Civic-Perks/civic-perks-osm-is) | [law](COUNTRY-IS.md) |
| Île de Clipperton (`PF`) | 19 | [data](https://github.com/Civic-Perks/civic-perks-osm-pf) | [law](COUNTRY-PF.md) |
| India (`IN`) | 1,413,365 | [data](https://github.com/Civic-Perks/civic-perks-osm-in) | [law](COUNTRY-IN.md) |
| Indonesia (`ID`) | 691,169 | [data](https://github.com/Civic-Perks/civic-perks-osm-id) | [law](COUNTRY-ID.md) |
| Iran (`IR`) | 407,098 | [data](https://github.com/Civic-Perks/civic-perks-osm-ir) | [law](COUNTRY-IR.md) |
| Iraq (`IQ`) | 203,128 | [data](https://github.com/Civic-Perks/civic-perks-osm-iq) | [law](COUNTRY-IQ.md) |
| Ireland (`IE`) | 446,115 | [data](https://github.com/Civic-Perks/civic-perks-osm-ie) | [law](COUNTRY-IE.md) |
| Isle of Man (`IM`) | 9,092 | [data](https://github.com/Civic-Perks/civic-perks-osm-im) | [law](COUNTRY-IM.md) |
| Israel (`IL`) | 154,588 | [data](https://github.com/Civic-Perks/civic-perks-osm-il) | [law](COUNTRY-IL.md) |
| Ivory Coast (`CI`) | 52,117 | [data](https://github.com/Civic-Perks/civic-perks-osm-ci) | [law](COUNTRY-CI.md) |
| Jamaica (`JM`) | 15,256 | [data](https://github.com/Civic-Perks/civic-perks-osm-jm) | [law](COUNTRY-JM.md) |
| Jersey (`JE`) | 6,721 | [data](https://github.com/Civic-Perks/civic-perks-osm-je) | [law](COUNTRY-JE.md) |
| Jordan (`JO`) | 28,326 | [data](https://github.com/Civic-Perks/civic-perks-osm-jo) | [law](COUNTRY-JO.md) |
| Kazakhstan (`KZ`) | 189,399 | [data](https://github.com/Civic-Perks/civic-perks-osm-kz) | [law](COUNTRY-KZ.md) |
| Kenya (`KE`) | 123,190 | [data](https://github.com/Civic-Perks/civic-perks-osm-ke) | [law](COUNTRY-KE.md) |
| Kiribati (`KI`) | 1,336 | [data](https://github.com/Civic-Perks/civic-perks-osm-ki) | [law](COUNTRY-KI.md) |
| Kosovo (`XK`) | 26,977 | [data](https://github.com/Civic-Perks/civic-perks-osm-xk) | [law](COUNTRY-XK.md) |
| Kuwait (`KW`) | 21,070 | [data](https://github.com/Civic-Perks/civic-perks-osm-kw) | [law](COUNTRY-KW.md) |
| Kyrgyzstan (`KG`) | 50,798 | [data](https://github.com/Civic-Perks/civic-perks-osm-kg) | [law](COUNTRY-KG.md) |
| Laos (`LA`) | 27,692 | [data](https://github.com/Civic-Perks/civic-perks-osm-la) | [law](COUNTRY-LA.md) |
| Latvia (`LV`) | 143,799 | [data](https://github.com/Civic-Perks/civic-perks-osm-lv) | [law](COUNTRY-LV.md) |
| Lebanon (`LB`) | 27,209 | [data](https://github.com/Civic-Perks/civic-perks-osm-lb) | [law](COUNTRY-LB.md) |
| Lesotho (`LS`) | 25,831 | [data](https://github.com/Civic-Perks/civic-perks-osm-ls) | [law](COUNTRY-LS.md) |
| Liberia (`LR`) | 36,200 | [data](https://github.com/Civic-Perks/civic-perks-osm-lr) | [law](COUNTRY-LR.md) |
| Libya (`LY`) | 61,845 | [data](https://github.com/Civic-Perks/civic-perks-osm-ly) | [law](COUNTRY-LY.md) |
| Liechtenstein (`LI`) | 1,003 | [data](https://github.com/Civic-Perks/civic-perks-osm-li) | [law](COUNTRY-LI.md) |
| Lithuania (`LT`) | 137,104 | [data](https://github.com/Civic-Perks/civic-perks-osm-lt) | [law](COUNTRY-LT.md) |
| Luxembourg (`LU`) | 14,628 | [data](https://github.com/Civic-Perks/civic-perks-osm-lu) | [law](COUNTRY-LU.md) |
| Macao (`MO`) | 14,122 | [data](https://github.com/Civic-Perks/civic-perks-osm-mo) | [law](COUNTRY-MO.md) |
| Madagascar (`MG`) | 51,042 | [data](https://github.com/Civic-Perks/civic-perks-osm-mg) | [law](COUNTRY-MG.md) |
| Malawi (`MW`) | 27,239 | [data](https://github.com/Civic-Perks/civic-perks-osm-mw) | [law](COUNTRY-MW.md) |
| Malaysia (`MY`) | 278,630 | [data](https://github.com/Civic-Perks/civic-perks-osm-my) | [law](COUNTRY-MY.md) |
| Maldives (`MV`) | 17,978 | [data](https://github.com/Civic-Perks/civic-perks-osm-mv) | [law](COUNTRY-MV.md) |
| Mali (`ML`) | 48,467 | [data](https://github.com/Civic-Perks/civic-perks-osm-ml) | [law](COUNTRY-ML.md) |
| Malta (`MT`) | 24,766 | [data](https://github.com/Civic-Perks/civic-perks-osm-mt) | [law](COUNTRY-MT.md) |
| Marshall Islands (`MH`) | 1,425 | [data](https://github.com/Civic-Perks/civic-perks-osm-mh) | [law](COUNTRY-MH.md) |
| Martinique (`MQ`) | 11,730 | [data](https://github.com/Civic-Perks/civic-perks-osm-mq) | [law](COUNTRY-MQ.md) |
| Mauritania (`MR`) | 19,673 | [data](https://github.com/Civic-Perks/civic-perks-osm-mr) | [law](COUNTRY-MR.md) |
| Mauritius (`MU`) | 15,388 | [data](https://github.com/Civic-Perks/civic-perks-osm-mu) | [law](COUNTRY-MU.md) |
| Mayotte (`YT`) | 11,224 | [data](https://github.com/Civic-Perks/civic-perks-osm-yt) | [law](COUNTRY-YT.md) |
| Mexico (`MX`) | 694,929 | [data](https://github.com/Civic-Perks/civic-perks-osm-mx) | [law](COUNTRY-MX.md) |
| Micronesia (`FM`) | 1,875 | [data](https://github.com/Civic-Perks/civic-perks-osm-fm) | [law](COUNTRY-FM.md) |
| Moldova (`MD`) | 94,272 | [data](https://github.com/Civic-Perks/civic-perks-osm-md) | [law](COUNTRY-MD.md) |
| Monaco (`MC`) | 2,890 | [data](https://github.com/Civic-Perks/civic-perks-osm-mc) | [law](COUNTRY-MC.md) |
| Mongolia (`MN`) | 58,185 | [data](https://github.com/Civic-Perks/civic-perks-osm-mn) | [law](COUNTRY-MN.md) |
| Montenegro (`ME`) | 32,208 | [data](https://github.com/Civic-Perks/civic-perks-osm-me) | [law](COUNTRY-ME.md) |
| Montserrat (`MS`) | 425 | [data](https://github.com/Civic-Perks/civic-perks-osm-ms) | [law](COUNTRY-MS.md) |
| Morocco (`MA`) | 134,822 | [data](https://github.com/Civic-Perks/civic-perks-osm-ma) | [law](COUNTRY-MA.md) |
| Mozambique (`MZ`) | 31,164 | [data](https://github.com/Civic-Perks/civic-perks-osm-mz) | [law](COUNTRY-MZ.md) |
| Myanmar (`MM`) | 146,401 | [data](https://github.com/Civic-Perks/civic-perks-osm-mm) | [law](COUNTRY-MM.md) |
| Namibia (`NA`) | 36,650 | [data](https://github.com/Civic-Perks/civic-perks-osm-na) | [law](COUNTRY-NA.md) |
| Nauru (`NR`) | 323 | [data](https://github.com/Civic-Perks/civic-perks-osm-nr) | [law](COUNTRY-NR.md) |
| Nepal (`NP`) | 174,861 | [data](https://github.com/Civic-Perks/civic-perks-osm-np) | [law](COUNTRY-NP.md) |
| Netherlands (`NL`) | 1,120,453 | [data](https://github.com/Civic-Perks/civic-perks-osm-nl) | [law](COUNTRY-NL.md) |
| New Caledonia (`NC`) | 20,697 | [data](https://github.com/Civic-Perks/civic-perks-osm-nc) | [law](COUNTRY-NC.md) |
| New Zealand (`NZ`) | 375,543 | [data](https://github.com/Civic-Perks/civic-perks-osm-nz) | [law](COUNTRY-NZ.md) |
| Nicaragua (`NI`) | 60,124 | [data](https://github.com/Civic-Perks/civic-perks-osm-ni) | [law](COUNTRY-NI.md) |
| Niger (`NE`) | 29,330 | [data](https://github.com/Civic-Perks/civic-perks-osm-ne) | [law](COUNTRY-NE.md) |
| Nigeria (`NG`) | 91,342 | [data](https://github.com/Civic-Perks/civic-perks-osm-ng) | [law](COUNTRY-NG.md) |
| Niue (`NU`) | 366 | [data](https://github.com/Civic-Perks/civic-perks-osm-nu) | [law](COUNTRY-NU.md) |
| Norfolk Island (`NF`) | 723 | [data](https://github.com/Civic-Perks/civic-perks-osm-nf) | [law](COUNTRY-NF.md) |
| North Korea (`KP`) | 24,295 | [data](https://github.com/Civic-Perks/civic-perks-osm-kp) | [law](COUNTRY-KP.md) |
| North Macedonia (`MK`) | 28,199 | [data](https://github.com/Civic-Perks/civic-perks-osm-mk) | [law](COUNTRY-MK.md) |
| Northern Mariana Islands (`MP`) | 1,080 | [data](https://github.com/Civic-Perks/civic-perks-osm-mp) | [law](COUNTRY-MP.md) |
| Norway (`NO`) | 697,514 | [data](https://github.com/Civic-Perks/civic-perks-osm-no) | [law](COUNTRY-NO.md) |
| Oman (`OM`) | 37,285 | [data](https://github.com/Civic-Perks/civic-perks-osm-om) | [law](COUNTRY-OM.md) |
| Pakistan (`PK`) | 144,071 | [data](https://github.com/Civic-Perks/civic-perks-osm-pk) | [law](COUNTRY-PK.md) |
| Palau (`PW`) | 1,127 | [data](https://github.com/Civic-Perks/civic-perks-osm-pw) | [law](COUNTRY-PW.md) |
| Palestine (`PS`) | 57,660 | [data](https://github.com/Civic-Perks/civic-perks-osm-ps) | [law](COUNTRY-PS.md) |
| Panama (`PA`) | 45,548 | [data](https://github.com/Civic-Perks/civic-perks-osm-pa) | [law](COUNTRY-PA.md) |
| Papua New Guinea (`PG`) | 27,767 | [data](https://github.com/Civic-Perks/civic-perks-osm-pg) | [law](COUNTRY-PG.md) |
| Paraguay (`PY`) | 84,672 | [data](https://github.com/Civic-Perks/civic-perks-osm-py) | [law](COUNTRY-PY.md) |
| People's Republic of China (`CN`) | 469,917 | [data](https://github.com/Civic-Perks/civic-perks-osm-cn) | [law](COUNTRY-CN.md) |
| Peru (`PE`) | 319,960 | [data](https://github.com/Civic-Perks/civic-perks-osm-pe) | [law](COUNTRY-PE.md) |
| Philippines (`PH`) | 573,344 | [data](https://github.com/Civic-Perks/civic-perks-osm-ph) | [law](COUNTRY-PH.md) |
| Pitcairn Islands (`PN`) | 65 | [data](https://github.com/Civic-Perks/civic-perks-osm-pn) | [law](COUNTRY-PN.md) |
| Portugal (`PT`) | 654,676 | [data](https://github.com/Civic-Perks/civic-perks-osm-pt) | [law](COUNTRY-PT.md) |
| Puerto Rico (`PR`) | 61,620 | [data](https://github.com/Civic-Perks/civic-perks-osm-pr) | [law](COUNTRY-PR.md) |
| Qatar (`QA`) | 25,546 | [data](https://github.com/Civic-Perks/civic-perks-osm-qa) | [law](COUNTRY-QA.md) |
| Réunion (`RE`) | 34,251 | [data](https://github.com/Civic-Perks/civic-perks-osm-re) | [law](COUNTRY-RE.md) |
| Romania (`RO`) | 363,866 | [data](https://github.com/Civic-Perks/civic-perks-osm-ro) | [law](COUNTRY-RO.md) |
| Rwanda (`RW`) | 9,963 | [data](https://github.com/Civic-Perks/civic-perks-osm-rw) | [law](COUNTRY-RW.md) |
| Saint Barthélemy (`BL`) | 359 | [data](https://github.com/Civic-Perks/civic-perks-osm-bl) | [law](COUNTRY-BL.md) |
| Saint Helena, Ascension, and Tristan da Cunha (`SH`) | 1,268 | [data](https://github.com/Civic-Perks/civic-perks-osm-sh) | [law](COUNTRY-SH.md) |
| Saint Kitts and Nevis (`KN`) | 2,809 | [data](https://github.com/Civic-Perks/civic-perks-osm-kn) | [law](COUNTRY-KN.md) |
| Saint Lucia (`LC`) | 5,475 | [data](https://github.com/Civic-Perks/civic-perks-osm-lc) | [law](COUNTRY-LC.md) |
| Saint Martin (French part) (`MF`) | 3,902 | [data](https://github.com/Civic-Perks/civic-perks-osm-mf) | [law](COUNTRY-MF.md) |
| Saint Pierre and Miquelon (`PM`) | 4,931 | [data](https://github.com/Civic-Perks/civic-perks-osm-pm) | [law](COUNTRY-PM.md) |
| Saint Vincent and the Grenadines (`VC`) | 2,675 | [data](https://github.com/Civic-Perks/civic-perks-osm-vc) | [law](COUNTRY-VC.md) |
| Samoa (`WS`) | 5,111 | [data](https://github.com/Civic-Perks/civic-perks-osm-ws) | [law](COUNTRY-WS.md) |
| San Marino (`SM`) | 1,639 | [data](https://github.com/Civic-Perks/civic-perks-osm-sm) | [law](COUNTRY-SM.md) |
| Sao Tome and Principe (`ST`) | 1,205 | [data](https://github.com/Civic-Perks/civic-perks-osm-st) | [law](COUNTRY-ST.md) |
| Saudi Arabia (`SA`) | 134,239 | [data](https://github.com/Civic-Perks/civic-perks-osm-sa) | [law](COUNTRY-SA.md) |
| Senegal (`SN`) | 42,563 | [data](https://github.com/Civic-Perks/civic-perks-osm-sn) | [law](COUNTRY-SN.md) |
| Serbia (`RS`) | 135,307 | [data](https://github.com/Civic-Perks/civic-perks-osm-rs) | [law](COUNTRY-RS.md) |
| Seychelles (`SC`) | 4,581 | [data](https://github.com/Civic-Perks/civic-perks-osm-sc) | [law](COUNTRY-SC.md) |
| Sierra Leone (`SL`) | 18,182 | [data](https://github.com/Civic-Perks/civic-perks-osm-sl) | [law](COUNTRY-SL.md) |
| Singapore (`SG`) | 79,161 | [data](https://github.com/Civic-Perks/civic-perks-osm-sg) | [law](COUNTRY-SG.md) |
| Sint Maarten (Dutch part) (`SX`) | 2,838 | [data](https://github.com/Civic-Perks/civic-perks-osm-sx) | [law](COUNTRY-SX.md) |
| Slovakia (`SK`) | 401,410 | [data](https://github.com/Civic-Perks/civic-perks-osm-sk) | [law](COUNTRY-SK.md) |
| Slovenia (`SI`) | 144,130 | [data](https://github.com/Civic-Perks/civic-perks-osm-si) | [law](COUNTRY-SI.md) |
| Solomon Islands (`SB`) | 5,009 | [data](https://github.com/Civic-Perks/civic-perks-osm-sb) | [law](COUNTRY-SB.md) |
| Somalia (`SO`) | 26,435 | [data](https://github.com/Civic-Perks/civic-perks-osm-so) | [law](COUNTRY-SO.md) |
| South Africa (`ZA`) | 324,791 | [data](https://github.com/Civic-Perks/civic-perks-osm-za) | [law](COUNTRY-ZA.md) |
| South Georgia and the South Sandwich Islands (`GS`) | 934 | [data](https://github.com/Civic-Perks/civic-perks-osm-gs) | [law](COUNTRY-GS.md) |
| South Korea (`KR`) | 897,556 | [data](https://github.com/Civic-Perks/civic-perks-osm-kr) | [law](COUNTRY-KR.md) |
| South Sudan (`SS`) | 10,389 | [data](https://github.com/Civic-Perks/civic-perks-osm-ss) | [law](COUNTRY-SS.md) |
| Spain (`ES`) | 2,604,532 | [data](https://github.com/Civic-Perks/civic-perks-osm-es) | [law](COUNTRY-ES.md) |
| Sri Lanka (`LK`) | 94,612 | [data](https://github.com/Civic-Perks/civic-perks-osm-lk) | [law](COUNTRY-LK.md) |
| Sudan (`SD`) | 46,005 | [data](https://github.com/Civic-Perks/civic-perks-osm-sd) | [law](COUNTRY-SD.md) |
| Suriname (`SR`) | 7,295 | [data](https://github.com/Civic-Perks/civic-perks-osm-sr) | [law](COUNTRY-SR.md) |
| Svalbard and Jan Mayen (`SJ`) | 2,807 | [data](https://github.com/Civic-Perks/civic-perks-osm-sj) | [law](COUNTRY-SJ.md) |
| Swaziland (`SZ`) | 3,463 | [data](https://github.com/Civic-Perks/civic-perks-osm-sz) | [law](COUNTRY-SZ.md) |
| Sweden (`SE`) | 722,100 | [data](https://github.com/Civic-Perks/civic-perks-osm-se) | [law](COUNTRY-SE.md) |
| Switzerland (`CH`) | 202,210 | [data](https://github.com/Civic-Perks/civic-perks-osm-ch) | [law](COUNTRY-CH.md) |
| Syria (`SY`) | 50,940 | [data](https://github.com/Civic-Perks/civic-perks-osm-sy) | [law](COUNTRY-SY.md) |
| Taiwan (`TW`) | 489,838 | [data](https://github.com/Civic-Perks/civic-perks-osm-tw) | [law](COUNTRY-TW.md) |
| Tajikistan (`TJ`) | 32,122 | [data](https://github.com/Civic-Perks/civic-perks-osm-tj) | [law](COUNTRY-TJ.md) |
| Tanzania (`TZ`) | 207,873 | [data](https://github.com/Civic-Perks/civic-perks-osm-tz) | [law](COUNTRY-TZ.md) |
| Thailand (`TH`) | 312,901 | [data](https://github.com/Civic-Perks/civic-perks-osm-th) | [law](COUNTRY-TH.md) |
| Togo (`TG`) | 37,117 | [data](https://github.com/Civic-Perks/civic-perks-osm-tg) | [law](COUNTRY-TG.md) |
| Tokelau (`TK`) | 321 | [data](https://github.com/Civic-Perks/civic-perks-osm-tk) | [law](COUNTRY-TK.md) |
| Tonga (`TO`) | 2,997 | [data](https://github.com/Civic-Perks/civic-perks-osm-to) | [law](COUNTRY-TO.md) |
| Trinidad and Tobago (`TT`) | 17,121 | [data](https://github.com/Civic-Perks/civic-perks-osm-tt) | [law](COUNTRY-TT.md) |
| Tunisia (`TN`) | 59,381 | [data](https://github.com/Civic-Perks/civic-perks-osm-tn) | [law](COUNTRY-TN.md) |
| Turkey (`TR`) | 709,392 | [data](https://github.com/Civic-Perks/civic-perks-osm-tr) | [law](COUNTRY-TR.md) |
| Turkmenistan (`TM`) | 22,363 | [data](https://github.com/Civic-Perks/civic-perks-osm-tm) | [law](COUNTRY-TM.md) |
| Turks and Caicos Islands (`TC`) | 1,565 | [data](https://github.com/Civic-Perks/civic-perks-osm-tc) | [law](COUNTRY-TC.md) |
| Tuvalu (`TV`) | 287 | [data](https://github.com/Civic-Perks/civic-perks-osm-tv) | [law](COUNTRY-TV.md) |
| Uganda (`UG`) | 120,348 | [data](https://github.com/Civic-Perks/civic-perks-osm-ug) | [law](COUNTRY-UG.md) |
| Ukraine (`UA`) | 804,152 | [data](https://github.com/Civic-Perks/civic-perks-osm-ua) | [law](COUNTRY-UA.md) |
| United Arab Emirates (`AE`) | 47,450 | [data](https://github.com/Civic-Perks/civic-perks-osm-ae) | [law](COUNTRY-AE.md) |
| Uruguay (`UY`) | 41,953 | [data](https://github.com/Civic-Perks/civic-perks-osm-uy) | [law](COUNTRY-UY.md) |
| Uzbekistan (`UZ`) | 117,371 | [data](https://github.com/Civic-Perks/civic-perks-osm-uz) | [law](COUNTRY-UZ.md) |
| Vanuatu (`VU`) | 3,729 | [data](https://github.com/Civic-Perks/civic-perks-osm-vu) | [law](COUNTRY-VU.md) |
| Venezuela (`VE`) | 123,928 | [data](https://github.com/Civic-Perks/civic-perks-osm-ve) | [law](COUNTRY-VE.md) |
| Vietnam (`VN`) | 209,730 | [data](https://github.com/Civic-Perks/civic-perks-osm-vn) | [law](COUNTRY-VN.md) |
| Virgin Islands, British (`VG`) | 1,798 | [data](https://github.com/Civic-Perks/civic-perks-osm-vg) | [law](COUNTRY-VG.md) |
| Virgin Islands, U.S. (`VI`) | 3,319 | [data](https://github.com/Civic-Perks/civic-perks-osm-vi) | [law](COUNTRY-VI.md) |
| Wallis et Futuna (`WF`) | 509 | [data](https://github.com/Civic-Perks/civic-perks-osm-wf) | [law](COUNTRY-WF.md) |
| Western Sahara (`EH`) | 4,250 | [data](https://github.com/Civic-Perks/civic-perks-osm-eh) | [law](COUNTRY-EH.md) |
| Yemen (`YE`) | 34,458 | [data](https://github.com/Civic-Perks/civic-perks-osm-ye) | [law](COUNTRY-YE.md) |
| Zambia (`ZM`) | 43,585 | [data](https://github.com/Civic-Perks/civic-perks-osm-zm) | [law](COUNTRY-ZM.md) |
| Zimbabwe (`ZW`) | 28,002 | [data](https://github.com/Civic-Perks/civic-perks-osm-zw) | [law](COUNTRY-ZW.md) |

Every page above is one country's legal material: the data-protection framework that applies, the
authority that enforces it, the OpenStreetMap licence the data carries, and a plain statement of why
Civic Perks fits there — and where it does not. The same reading, country by country, is indexed on
**[Countries, cells and the law](COUNTRIES.md)**.

<!-- countries:end -->
