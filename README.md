# East Central Indiana DMR codeplugs

Codeplugs for the TYT MD-380 (UHF) and MD-UV380 family, built around East Central Indiana DMR repeaters.

| File | Radio | Notes |
|---|---|---|
| `md380uhfonly.rdt` | TYT MD-380 UHF (CPS V1.41 format) | Updated 2026-11-26, see below |
| `uv380codeplug.rdt` | TYT MD-UV380 / MD-UV390 | Unchanged |
| `old/md380uhfonly-2024-12-22.rdt` | TYT MD-380 UHF | The previous MD-380 codeplug, kept for reference |

**Before you program a radio:** set your own Radio ID and Radio Name. The published codeplug uses Radio ID 0 and the name "sample".

## 2026-11-26 update (MD-380)

BrandMeister repeaters and talkgroups were brought up to date from the [indianahamradio.com](https://indianahamradio.com/) open data (`dmrIndiana.json`, checked 2026-11-26), which credits the [BrandMeister DMR Network](https://brandmeister.network/). Talkgroup names come from the BrandMeister talkgroup list.

- **New repeaters, each with its own zone:** WD9EXZ Saratoga (441.175), W9NTP Rushville (441.325), K9PC Valparaiso (442.250, CC15), N9UMJ Bedford (442.250), N9IBQ Petersburg (443.125), NA9VY Seymour (444.150, CC7).
- **Missing talkgroups added** to repeaters already in the codeplug, on the time slot the repeater's static assignment uses: IN Link (31181), IN WX Ops (31183), SIN (31188), Crossroads Statewide (31189, channels named "CrsSW"), Midwest (3169), East Central IL (31177), Parke-Vermillion (31184).
- **Time slots corrected** to the official data on 6 channels: Indianapolis IN WX Ops (TS2), West Lafayette Crossroads Statewide (TS2), and Illinois and Midwest at Attica and Covington (TS1).
- **Muncie W9AMT (441.2875)** channels now have a zone, "Muncie BM".
- **Zones over 16 channels** continue in a second zone ("Attica 2", "Covington 2", "Shelbyville 2", "Kokomo B 2", "W Lafayette 2", "Muncie BM 2").
- **Contacts:** private (individual) contacts were removed, leaving the talkgroups. That leaves room for more talkgroups.

Not included on purpose: another town's "Local" talkgroup on a repeater that is not that town's, and talkgroup numbers that are not in BrandMeister's registered list. Repeaters on other networks (Crossroads, IDHR, Hoosier/SIN) are not changed by this update.

Repeater data changes; check a repeater's current talkgroups (for example on BrandMeister or indianahamradio.com) before relying on this codeplug.
