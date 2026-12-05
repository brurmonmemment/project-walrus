# Xbox SSD Naming Scheme
### WARNING: This is speculation. None of this is confirmed but I have theories

The Xbox SSDs follow a specific naming scheme as seen here:

<h2 align="center"><code>X[HV]-31[CAP]</code></h2>

| Component | Description |
|---|---|
| `X` | Hardware family, X for Xbox |
| `HV` | Major hardware variant (`A1`, `B2`) |
| `31` | Not sure :D |
| `CAP` | Advertised capacity in GB (`512`, `1024`) |

## Known Variants
### A1
A1 is the first major variant of the SSD, found in the early (or at least pre-2024 refresh) Xbox models.

Just some quick background: SSSTC (Solid State Storage Technology Corp.), the maker of this SSD, was a subsidiary of Lite-On, formerly known as Lite-On Storage SBG before the rebranding to SSSTC. SSSTC was already starting to separate itself from Lite-On before KIOXIA/Toshiba Memory acquired SSSTC, starting with an agreement in August 30th, 2019, and closing on July 1st, 2020.

These SSDs were first made in around 2019-2020, back when SSSTC was being bought out by KIOXIA. This is why when you search up the model number with "Lite-On" at the beginning (e.g. "Lite-On SSSTC XA1-31512"), you get a bit more search results that explicitly list Lite-On, suggesting that these SSDs came from around that time where Lite-On was still somewhat tied with SSSTC. Nowadays, you don't really see Lite-On in search results for newer SSDs.

Interestingly, some people have taken the liberty to buy a ripped SSD from an Xbox and use them in other devices like the Steam Deck or even as expansion cards for their own Xbox.
https://www.reddit.com/r/SteamDeck/comments/xfq5uw/ssd_fetched_from_xbox_series_s/
https://www.reddit.com/r/XboxSeriesS/comments/129uz7p/xa131512_2230_drive_turned_into_expansion/

This, of course, makes sense. These drives are likely bog standard NVMe SSDs with some slightly modified firmware to work better with the Xbox, but not too custom to work outside of that.

### B2
B2 is the newer revision of the SSDs, potentially from the 2024 Xbox Series refresh. From what I've gathered, there's no info on this version at all outside the repo.

The NAND used (at least on my unit) is the SK hynix H25T2TC88C, not to be confused with the H25T2TD88C. It uses version 7 of SK hynix's "4D NAND" tech, mass produced around 2021, so the drive had to have at least been made in 2021-2022 or later.

There's not many notable changes (at least known right now so far). It still behaves a bit like a normal NVMe drive, you can plug it into a desktop's NVMe slot and a USB enclosure and the OS will recognize it.
- I don't know if they updated the firmware so you suddenly can't write to it from a normal PC because my drive is stuck in read-only purgatory regardless.