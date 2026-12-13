# SSSTC Naming Scheme
### Note: This is all speculation.

The SSSTC SSDs follow a specific naming scheme as seen here:

<h2 align="center"><code>X[HV]-[??][CAP]</code></h2>

| Component | Description |
|---|---|
| `X` | Hardware market (`X` OEM likely Xbox Specific) |
| `HV` | Product family (`A1`, `A2`, `B2`) |
| `??` | No idea, however there's 2 different markings (`31`, `3D`) |
| `CAP` | Advertised capacity in GB (`512`, `1024`) |

## Known Product Families
### A1
A1 is the first major variant of the SSD, found in the early (or at least pre-2024 refresh) Xbox models.

#### NAND
The NAND used (at least on TechPowerUp's db) is the SK hynix H25BFT8F5M3R. It uses version 5 of SK hynix's "4D NAND" tech, mass produced around 2018 (old boy).

#### Origin
Just some quick background: SSSTC, the maker of this SSD, was a subsidiary of Lite-On, formerly known as Lite-On Storage SBG before the rebranding to SSSTC. SSSTC was already starting to separate itself from Lite-On before KIOXIA/Toshiba Memory acquired SSSTC, starting with an agreement in August 30th, 2019, and closing on July 1st, 2020.

These SSDs were first made in around 2019-2020, back when SSSTC was being bought out by KIOXIA. This is why when you search up the model number with "Lite-On" at the beginning (e.g. "Lite-On SSSTC XA1-31512"), you get a bit more search results that explicitly list Lite-On, suggesting that these SSDs came from around that time where Lite-On was still somewhat tied with SSSTC. Nowadays, you don't really see Lite-On in search results for newer SSDs.

#### Standard SSD?
Interestingly, some people have taken the liberty to buy a ripped SSD from an Xbox and use them in other devices like the Steam Deck or even as expansion cards for their own Xbox.

This, of course, makes sense. These drives are likely bog standard NVMe SSDs with some slightly modified firmware to work better with the Xbox, but not too custom to work outside of that.

### A2
A2 appears to be a newer revision of the A1. I don't have much info on this.

Reports indicate that this is just a slightly faster version of the A1 with similar compatibility. According to Assurant Technologies, the A2 and A1 SSDs work with (again) the Steam Deck, some Surface tablets and laptops, and "any Dell/HP/Lenovo laptops that use 2230 PCIe NVMe drives". However, the Surface Pro 8 has broken compatibility, and some of the SSDs actually cause the tablet to crash.

All the internal SSDs in Xboxes (including the SSSTC A series and the WD CH SN500 series) actually had firmware pushed to them via system updates that blocked the Xbox from using these drives in the expansion slots at the firmware level. While some SSDs were blocked, others weren't (yet) until Microsoft caught up.

### B2
B2 is the newer revision of the SSDs, potentially from the 2024 Xbox Series refresh. From what I've gathered, there's no info on this version at all outside the repo.

There's not many notable changes (at least known right now so far). It still behaves a bit like a normal NVMe drive, you can plug it into a desktop's NVMe slot and a USB enclosure and the OS will recognize it.
- I don't know if they updated the firmware so you suddenly can't write to it from a normal PC because my drive is stuck in read-only purgatory regardless.

#### NAND
The NAND used (at least on my unit) is the SK hynix H25T2TC88C, not to be confused with the H25T2TD88C. It uses version 7 of SK hynix's "4D NAND" tech, mass produced around 2021, so the drive had to have at least been made in 2021-2022 or later.

## Sources
A1 (NAND) - https://www.techpowerup.com/ssd-specs/ssstc-xa1-31512-512-gb.d2980 \
A1 (estimated start of SK's V5 NAND production) - https://www.cleanroomtechnology.com/news/article_page/Industryfirst_CTFbased_4D_NAND_Flash_hits_the_market/148698 \
A1 (report of working Xbox SSD in Steam Deck) - https://www.reddit.com/r/SteamDeck/comments/xfq5uw/ssd_fetched_from_xbox_series_s/ \
A1 (report of working Xbox SSD in Steam Deck/Expansion) - https://www.reddit.com/r/XboxSeriesS/comments/129uz7p/xa131512_2230_drive_turned_into_expansion/ \
A1/A2 (compatibility list) - https://assuranttech.net/product/1tb-lite-on-ssstc-m-2-2230-nvme-pcie-4-0x2-ssd-solid-xa1-xa2-ch-steamdeck/ \
B2 (estimated start of SK's V7 NAND production) - https://www.tomshardware.com/news/sk-hynix-to-start-volume-production-of-ddr5-in-2h-2021
