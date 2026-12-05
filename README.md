# Project Walrus
A research project attempting to document the Xbox Series SSDs
Primarily focusing on the SSSTC XB2-31512 with a little bit of information about the other variants (XA1 series, XA1-31512/XA1-311024). 99% of the files in this repo will be pulled from or centered around the XB2-31512.

## Other shit I feel like dumping here

### Inconsistent Identifiers

The SSD identifies itself differently depending on where you look (look at the naming scheme thing so you know what I'm talking about).
- Silkscreen reads XA1-311024 Rev 22, probably because SSSTC reused old PCBs. This was likely one of the last versions of XA1 before XB2.
- lspci in Linux identifies it as 1E95:100B, which is listed as "XB2-311024 NVMe SSD M.2 (DRAM-less)". This is only a 512 GB SSD though, so if we go by the naming scheme in the repo, its supposed to be 31512!
- nvme id ctrl returns "SSSTC XB2-31512". Now THIS is the only one you could trust, since this also appears on the sticker that they stuck to the back side