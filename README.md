# East Central Indiana DMR codeplugs

Codeplugs for the TYT MD-380 (UHF) and MD-UV380 family.

| File | Radio | Notes |
|---|---|---|
| `md380uhfonly.rdt` | TYT MD-380 UHF (CPS V1.41 format) | Rebuilt 2026-11-26 from current, verified data (below) |
| `csv/md380uhfonly-*.csv` | — | The MD-380 codeplug's channels, zones, contacts, RX group lists and scan lists as CSV (UTF-8 with BOM, opens in Excel). They import back into the same codeplug byte for byte |
| `uv380codeplug.rdt` | TYT MD-UV380 / MD-UV390 | Unchanged |
| `old/md380uhfonly-2026-11-26-bm-update.rdt` | TYT MD-380 UHF | Earlier 2026-11-26 version (BrandMeister update only) |
| `old/md380uhfonly-2024-12-22.rdt` | TYT MD-380 UHF | The codeplug before the 2026 updates |

**Before you program a radio:** set your own Radio ID and Radio Name. The published codeplug uses Radio ID 0 and the name "sample".

## How the 2026-11-26 rebuild was made and checked

Every DMR repeater was taken from, and checked against, its own network's data:

- **BrandMeister repeaters:** the BrandMeister API record of each repeater (frequency, color code, static talkgroups with their time slots, last seen), fetched 2026-11-27 UTC. Repeaters BrandMeister had not seen for more than 30 days were left out. The repeater cluster talkgroup "Local" (TG 2) is not a BrandMeister talkgroup, so it comes from the Indiana DMR repeater list.
- **Crossroads (IN-1) and stand-alone repeaters:** the [Indiana DMR repeater list](https://www.idhr.info/index.php/indiana-dmr-repeater-list-all-networks/) kept by Indiana Digital Ham Radio, which runs the Crossroads network (page dated September 4, 2026). Talkgroups and slots are read from the page's table, and only repeaters marked on air and connected are included.
- **Tri-State:** Tri-State's own status page lists the Indiana N9IAA repeaters as "RF OK, No Net" (not linked), so they are not included.
- **Analog FM:** the [indianahamradio.com](https://indianahamradio.com/) repeater directory (club-sourced; rows matched to Indiana Repeater Council records), UHF FM machines within about 60 miles of Muncie.
- Repeater lists and talkgroup names also come from [indianahamradio.com](https://indianahamradio.com/) open data, which credits the [BrandMeister DMR Network](https://brandmeister.network/).

Each DMR repeater has its **static talkgroups on their official time slots**, plus a core set where the network offers it: Parrot, TAC 310, TAC 311, Indiana, Midwest, Nationwide, North America and Worldwide. Not included: another repeater's local talkgroup (use that repeater), and talkgroup numbers no source names. The exception is TG 311800, the Muncie W9AMT / Indianapolis N9ALD cluster, which is on both.

## Names

- **Zones:** "Town BM" for BrandMeister and "Town XR" for Crossroads (for example "Muncie BM", "Muncie XR"), and "FM North", "FM Southwest" and so on for analog, by direction from Muncie.
- **Channels:** "Town Talkgroup" in 16 characters (for example "Muncie IN WX", "MuncieX Local 1", "Covngtn Lcl TS2"). "Lcl TS1/TS2" marks a local talkgroup that is on both slots.
- **Contacts:** where networks use different numbers for the same name, the name says which: "Worldwide BM" (91), "Worldwide XR" (1), "Parrot BM" (private call 9990), "Parrot XR" (9998), "XRoads Statewide" (31189, BrandMeister), "Crossroads Net" (8710, Crossroads).

## DMR repeaters

| Zone | Call | Output / input MHz | CC | Network | Talkgroups (slot) |
|---|---|---|---|---|---|
| Saratoga BM | WD9EXZ | 441.17500 / 446.17500 | 1 | BrandMeister | TS1 Worldwide BM (91), TS1 N America BM (93), TS1 TAC 310 (310), TS1 TAC 311 (311), TS1 Nationwide 3100 (3100), TS1 Midwest (3169), TS1 Parrot BM (9990), TS1 Indiana Link (31181), TS2 Indiana (3118), TS2 Indiana WX Ops (31183), TS2 XRoads Statewide (31189), TS2 Saratga Local (314987) |
| Indy BM | N9ALD | 441.20000 / 446.20000 | 1 | BrandMeister | TS1 Worldwide BM (91), TS1 N America BM (93), TS1 TAC 310 (310), TS1 TAC 311 (311), TS1 Nationwide 3100 (3100), TS1 Midwest (3169), TS1 Parrot BM (9990), TS1 Indy/Muncie Lcl (311800), TS2 Indiana (3118), TS2 Indiana WX Ops (31183) |
| Muncie BM | W9AMT | 441.28750 / 446.28750 | 1 | BrandMeister | TS1 Indiana WX Ops (31183), TS2 Worldwide BM (91), TS2 N America BM (93), TS2 TAC 310 (310), TS2 TAC 311 (311), TS2 Nationwide 3100 (3100), TS2 Indiana (3118), TS2 Midwest (3169), TS2 Parrot BM (9990), TS2 Indy/Muncie Lcl (311800) |
| Rushville BM | W9NTP | 441.32500 / 446.32500 | 1 | BrandMeister | TS1 Worldwide BM (91), TS1 N America BM (93), TS1 TAC 310 (310), TS1 TAC 311 (311), TS1 Nationwide 3100 (3100), TS1 Midwest (3169), TS1 Parrot BM (9990), TS1 Rushvl Local (314293), TS2 Indiana (3118), TS2 Indiana Link (31181), TS2 Indiana WX Ops (31183), TS2 SIN (31188), TS2 XRoads Statewide (31189), TS2 KL7ET Alaska (311485) |
| Shelbyville BM | W9NTP | 441.48750 / 446.48750 | 1 | BrandMeister | TS1 Worldwide BM (91), TS1 N America BM (93), TS1 TAC 310 (310), TS1 TAC 311 (311), TS1 Nationwide 3100 (3100), TS1 Midwest (3169), TS1 Parrot BM (9990), TS1 Shelbyv Local (311840), TS2 Indiana (3118), TS2 Indiana Link (31181), TS2 Indiana WX Ops (31183), TS2 SIN (31188), TS2 XRoads Statewide (31189), TS2 KL7ET Alaska (311485) |
| Evansville BM | K9EPD | 442.18750 / 447.18750 | 1 | BrandMeister | TS1 Local (2), TS1 Worldwide BM (91), TS1 N America BM (93), TS1 TAC 310 (310), TS1 TAC 311 (311), TS1 Nationwide 3100 (3100), TS1 Indiana (3118), TS1 Midwest (3169), TS1 Parrot BM (9990), TS1 Evansvl Local (311836) |
| Valparaiso BM | K9PC | 442.25000 / 447.25000 | 15 | BrandMeister | TS1 Worldwide BM (91), TS1 N America BM (93), TS1 TAC 310 (310), TS1 TAC 311 (311), TS1 Nationwide 3100 (3100), TS1 Indiana (3118), TS1 Midwest (3169), TS1 Parrot BM (9990), TS1 Indiana WX Ops (31183), TS1 Parrot 310997 (310997), TS1 Valpo Local (314920) |
| Bedford BM | N9UMJ | 442.25000 / 447.25000 | 1 | BrandMeister | TS1 Worldwide BM (91), TS1 N America BM (93), TS1 TAC 310 (310), TS1 TAC 311 (311), TS1 Nationwide 3100 (3100), TS1 Indiana (3118), TS1 Midwest (3169), TS1 Parrot BM (9990), TS1 Indiana WX Ops (31183), TS2 SIN (31188) |
| Kokomo BM | KB9CRA | 442.40000 / 447.40000 | 1 | BrandMeister | TS1 Indiana Link (31181), TS2 Worldwide BM (91), TS2 N America BM (93), TS2 TAC 310 (310), TS2 TAC 311 (311), TS2 Nationwide 3100 (3100), TS2 Indiana (3118), TS2 Midwest (3169), TS2 Parrot BM (9990), TS2 Indiana WX Ops (31183), TS2 XRoads Statewide (31189) |
| Columbia City BM | N9MTF | 442.80000 / 447.80000 | 1 | BrandMeister | TS1 Local (2), TS1 Worldwide BM (91), TS1 N America BM (93), TS1 TAC 310 (310), TS1 TAC 311 (311), TS1 Nationwide 3100 (3100), TS1 Midwest (3169), TS1 Parrot BM (9990), TS1 Indiana Link (31181), TS1 Indiana WX Ops (31183), TS1 ColCity Local (311815), TS2 Local (2), TS2 Indiana (3118) |
| Attica BM | WC9IN | 442.97500 / 447.97500 | 1 | BrandMeister | TS1 Worldwide BM (91), TS1 N America BM (93), TS1 TAC 310 (310), TS1 TAC 311 (311), TS1 Nationwide 3100 (3100), TS1 Illinois (3117), TS1 Midwest (3169), TS1 Parrot BM (9990), TS1 East Central IL (31177), TS1 Indiana Link (31181), TS1 Indiana WX Ops (31183), TS1 Parke-Vermillion (31184), TS1 SIN (31188), TS2 Local (2), TS2 Indiana (3118), TS2 XRoads Statewide (31189) |
| Frankfort BM | W9SMJ | 443.37500 / 448.37500 | 1 | BrandMeister | TS1 Worldwide BM (91), TS1 N America BM (93), TS1 TAC 310 (310), TS1 TAC 311 (311), TS1 Nationwide 3100 (3100), TS1 Parrot BM (9990), TS1 Indiana Link (31181), TS1 Indiana WX Ops (31183), TS2 Local (2), TS2 Indiana (3118), TS2 Midwest (3169), TS2 XRoads Statewide (31189) |
| W Lafayette BM | W9YB | 443.60000 / 448.60000 | 1 | BrandMeister | TS1 Midwest (3169), TS1 Indiana Link (31181), TS1 Indiana WX Ops (31183), TS2 Local (2), TS2 Worldwide BM (91), TS2 N America BM (93), TS2 TAC 310 (310), TS2 TAC 311 (311), TS2 Nationwide 3100 (3100), TS2 Indiana (3118), TS2 Parrot BM (9990), TS2 XRoads Statewide (31189) |
| Covington BM | WC9IN | 443.98750 / 448.98750 | 1 | BrandMeister | TS1 Local (2), TS1 Worldwide BM (91), TS1 N America BM (93), TS1 TAC 310 (310), TS1 TAC 311 (311), TS1 Nationwide 3100 (3100), TS1 Illinois (3117), TS1 Midwest (3169), TS1 Parrot BM (9990), TS1 East Central IL (31177), TS1 Indiana Link (31181), TS1 Indiana WX Ops (31183), TS1 Parke-Vermillion (31184), TS1 SIN (31188), TS2 Local (2), TS2 Indiana (3118), TS2 XRoads Statewide (31189) |
| Terre Haute BM | K9IKQ | 442.08750 / 447.08750 | 1 | BrandMeister | TS1 Worldwide BM (91), TS1 N America BM (93), TS1 TAC 310 (310), TS1 TAC 311 (311), TS1 Nationwide 3100 (3100), TS1 Midwest (3169), TS1 Parrot BM (9990), TS1 Indiana WX Ops (31183), TS1 XRoads Statewide (31189), TS2 Local (2), TS2 Indiana (3118) |
| Petersburg BM | N9IBQ | 443.12500 / 448.12500 | 1 | BrandMeister | TS1 Worldwide BM (91), TS1 N America BM (93), TS1 TAC 310 (310), TS1 TAC 311 (311), TS1 Nationwide 3100 (3100), TS1 Indiana (3118), TS1 Midwest (3169), TS1 Parrot BM (9990), TS1 SIN (31188), TS1 Petrsbg Local (313779) |
| Seymour BM | NA9VY | 444.15000 / 449.15000 | 7 | BrandMeister | TS1 Worldwide BM (91), TS1 N America BM (93), TS1 TAC 310 (310), TS1 TAC 311 (311), TS1 Nationwide 3100 (3100), TS1 Indiana (3118), TS1 Midwest (3169), TS1 Parrot BM (9990), TS1 Indiana WX Ops (31183), TS1 Seymour Local (314346), TS2 SIN (31188) |
| Evansvl 444 BM | K9EPD | 444.25000 / 449.25000 | 1 | BrandMeister | TS1 Local (2), TS1 Worldwide BM (91), TS1 N America BM (93), TS1 TAC 310 (310), TS1 TAC 311 (311), TS1 Nationwide 3100 (3100), TS1 Indiana (3118), TS1 Midwest (3169), TS1 Parrot BM (9990), TS2 Evv444 Local (313159) |
| Hartford City BM | K9VND | 444.47500 / 449.47500 | 1 | BrandMeister | TS1 Indiana Link (31181), TS2 Worldwide BM (91), TS2 N America BM (93), TS2 TAC 310 (310), TS2 TAC 311 (311), TS2 Nationwide 3100 (3100), TS2 Indiana (3118), TS2 Midwest (3169), TS2 Parrot BM (9990), TS2 Indiana WX Ops (31183), TS2 XRoads Statewide (31189) |
| Auburn BM | KD9QDL | 441.96250 / 446.96250 | 1 | BrandMeister | TS1 NIARA (313382), TS2 Worldwide BM (91), TS2 N America BM (93), TS2 TAC 310 (310), TS2 TAC 311 (311), TS2 Nationwide 3100 (3100), TS2 Indiana (3118), TS2 Midwest (3169), TS2 Parrot BM (9990), TS2 Indiana WX Ops (31183), TS2 XRoads Statewide (31189) |
| Brookville BM | KD9COF | 441.93125 / 446.93125 | 1 | BrandMeister | TS1 Worldwide BM (91), TS1 N America BM (93), TS1 TAC 310 (310), TS1 TAC 311 (311), TS1 Nationwide 3100 (3100), TS1 Indiana (3118), TS1 Midwest (3169), TS1 Parrot BM (9990), TS2 Brookvl Local (310963) |
| Cloverdale BM | N9NDS | 441.81250 / 446.81250 | 1 | BrandMeister | TS1 Local (2), TS1 Indiana (3118), TS1 Indiana WX Ops (31183), TS2 Local (2), TS2 Worldwide BM (91), TS2 N America BM (93), TS2 TAC 310 (310), TS2 TAC 311 (311), TS2 Nationwide 3100 (3100), TS2 Midwest (3169), TS2 Parrot BM (9990), TS2 Indiana Link (31181), TS2 XRoads Statewide (31189) |
| Marion BM | W9EBN | 443.40000 / 448.40000 | 1 | BrandMeister | TS2 Worldwide BM (91), TS2 N America BM (93), TS2 TAC 310 (310), TS2 TAC 311 (311), TS2 Nationwide 3100 (3100), TS2 Indiana (3118), TS2 Midwest (3169), TS2 Parrot BM (9990), TS2 XRoads Statewide (31189) |
| Upland BM | KB9CRA | 443.82500 / 448.82500 | 1 | BrandMeister | TS1 Indiana Link (31181), TS2 Worldwide BM (91), TS2 N America BM (93), TS2 TAC 310 (310), TS2 TAC 311 (311), TS2 Nationwide 3100 (3100), TS2 Indiana (3118), TS2 Midwest (3169), TS2 Parrot BM (9990), TS2 Indiana WX Ops (31183), TS2 XRoads Statewide (31189) |
| Culver XR | N9GPY | 443.92500 / 448.92500 | 1 | Crossroads | TS1 N America XR (3), TS1 TAC 310 (310), TS1 Nationwide 3100 (3100), TS1 Parrot XR (9998), TS1 Indiana Link (31181), TS1 Indiana WX Ops (31183), TS2 Local (2), TS2 Indiana (3118), TS2 Midwest (3169), TS2 Crossroads Net (8710) |
| Elkhart XR | K9DEW | 444.05000 / 449.05000 | 1 | Crossroads | TS1 Local 1 (3181), TS1 Parrot XR (9998), TS1 Indiana Link (31181), TS1 Indiana WX Ops (31183), TS2 Local (2), TS2 Indiana (3118), TS2 Crossroads Net (8710) |
| Ferdinand XR | K9CFM | 444.17500 / 449.17500 | 1 | Crossroads | TS1 N America XR (3), TS1 Nationwide 1776 (1776), TS1 Midwest (3169), TS1 Local 1 (3181), TS1 Parrot XR (9998), TS2 TAC 310 (310), TS2 TAC 311 (311), TS2 Indiana (3118), TS2 Local 2 (3166), TS2 Crossroads Net (8710) |
| Fort Wayne XR | K9MMQ | 443.10000 / 448.10000 | 1 | Crossroads | TS1 N America XR (3), TS1 Midwest (3169), TS1 Local 1 (3181), TS1 Parrot XR (9998), TS1 Indiana Link (31181), TS1 Indiana WX Ops (31183), TS2 Worldwide XR (1), TS2 TAC 310 (310), TS2 TAC 311 (311), TS2 Indiana (3118), TS2 Local 2 (3166), TS2 Crossroads Net (8710) |
| Galveston XR | W9SMJ | 441.85000 / 446.85000 | 1 | Crossroads | TS1 N America XR (3), TS1 Local 1 (3181), TS1 Parrot XR (9998), TS1 Indiana Link (31181), TS2 Indiana (3118), TS2 Local 2 (3166), TS2 Midwest (3169), TS2 Crossroads Net (8710) |
| LaGrange XR | NT9M | 441.67500 / 446.67500 | 1 | Crossroads | TS1 N America XR (3), TS1 TAC 310 (310), TS1 Nationwide 3100 (3100), TS1 Local 1 (3181), TS1 Parrot XR (9998), TS1 Indiana WX Ops (31183), TS2 Local (2), TS2 TAC 311 (311), TS2 Indiana (3118), TS2 Midwest (3169), TS2 Crossroads Net (8710) |
| Marion XR | KB9CRA | 442.75000 / 447.75000 | 1 | Crossroads | TS1 Parrot XR (9998), TS1 Indiana Link (31181), TS1 SIN (31188), TS2 Indiana (3118), TS2 Crossroads Net (8710), TS2 Indiana WX Ops (31183) |
| Muncie XR | N9CZV | 441.30000 / 446.30000 | 1 | Crossroads | TS1 N America XR (3), TS1 Nationwide 1776 (1776), TS1 Midwest (3169), TS1 Local 1 (3181), TS1 Parrot XR (9998), TS1 Indiana Link (31181), TS1 Indiana WX Ops (31183), TS2 Worldwide XR (1), TS2 TAC 310 (310), TS2 TAC 311 (311), TS2 Indiana (3118), TS2 Local 2 (3166), TS2 Crossroads Net (8710) |
| Plymouth XR | N9GPY | 444.92500 / 449.92500 | 1 | Crossroads | TS1 N America XR (3), TS1 TAC 310 (310), TS1 Nationwide 3100 (3100), TS1 Parrot XR (9998), TS1 Indiana Link (31181), TS1 Indiana WX Ops (31183), TS2 Local (2), TS2 Indiana (3118), TS2 Midwest (3169), TS2 Crossroads Net (8710) |
| Reynolds | KC9PQA | 441.95625 / 446.95625 | 1 | none (local) | TS1 Local (2), TS2 Local (2) |

Also kept from the previous codeplug, trimmed to the core talkgroups: Chicago IL, Cincinnati OH, Danville IL, Edgewood KY, Oblong IL, Owensboro KY, and Kirksville, Kokomo 444.600, LaGrange 443.675, Lynn 441.5125 and Foster (DMR repeaters confirmed by the Indiana Repeater Council, with no published talkgroup list).

Left out as offline on BrandMeister (last seen more than 30 days before the check): Anderson W2NAP, Connersville KB9JDB, Freetown NA9VY.

## Analog FM

| Town | MHz (offset) | Tone | Miles from Muncie | Owner |
|---|---|---|---|---|
| Muncie | 444.3750 (+5.0) | None | 1 | Muncie Area Amateur Radio Club (MAARC) |
| Anderson | 442.2750 (+5.0) | 151.4 | 18 | Scrapper System |
| Anderson | 443.3500 (+5.0) | 110.9 | 18 | Madison County EMA |
| Anderson | 444.6750 (+5.0) | None | 18 | Chief Anderson Repeater Club |
| Portland | 443.4750 (+5.0) | 100 | 27 | Jay County Amateur Radio Club (W9JCA) |
| Preble County | 442.9000 (+5.0) | 100.0 | 34 | Whitewater Valley Amateur Radio Club (N9JM) |
| Preble County | 444.0250 (+5.0) | 74.4 | 34 | Whitewater Valley Amateur Radio Club (N9JM) |
| NE of Greenfield | 444.4500 (+5.0) | D465N | 34 | Hancock Amateur Radio Club (W9ATG) |
| Hamilton County | 443.5500 (+5.0) | 77.0 | 35 | Hamilton County ARES (N9EOC) |
| Tipton | 443.1250 (+5.0) | 131.8 | 35 | Tipton County Amateur Radio Club (K9TRC) |
| Richmond | 444.5500 (+5.0) | 110.9 | 36 | Whitewater Valley Amateur Radio Club (N9JM) |
| Sharpsville | 443.7000 (+5.0) | 131.8 | 39 | Tipton County Amateur Radio Club (K9TRC) |
| Bluffton | 443.8750 (+5.0) | 141.3 | 40 | Wells County Amateur Radio Club (W9AYW) |
| Rush County | 442.6000 (+5.0) | 127.3 | 40 | Blue River Valley Amateur Radio Society (W9NTP) |
| Hortonville | 443.9500 (+5.0) | 77.0 | 42 | Central Indiana Amateur Radio Association (CIARA) (N9EOC) |
| Russiaville | 442.5250 (+5.0) | 131.8 | 49 | West Central Indiana Amateur Radio (WC9IN) |
| Shelbyville | 444.9750 (+5.0) | None | 49 | Blue River Valley Amateur Radio Society (W9NTP) |
| Peru | 443.1750 (+5.0) | 131.8 | 53 | Miami County Amateur Radio Club (K9ZEV) |
| Greenwood | 443.5250 (+5.0) | 151.4 | 56 | Mid-State Amateur Radio Club (W9MID) |
| Greensburg | 444.5250 (+5.0) | None | 59 | Amateur Radio of Decatur County (N9LQP) |

Repeater data changes; check a repeater's current status before relying on this codeplug.
