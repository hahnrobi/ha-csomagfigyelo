# Courier logos on the card

## Goal
Show each courier's official logo on the card in place of the text tile (`GLS`, `FOX`, ...).

Non-goals: changing the timeline bar colours, the parser, or the integration's brand icon.

## Approaches
1. **Official logos bundled with the card** (chosen): real logos, work offline. They are trademarks.
2. Self-drawn marks: no third-party files, but approximations.
3. Files supplied by the maintainer: exact artwork, but manual collecting.

Loading logos from outside when the card opens was ruled out: the integration sends nothing out.

## Design
- The logos are embedded in `frontend/csomagfigyelo-card.js` as data URIs, because only that file is served.
- The tile keeps its 42 px size. The logo sits centred on a white background (brand colour where the artwork is white or single-colour), scaled to fit.
- The courier's name is the image's alt and hover text.
- A courier without a logo, or unknown to the card, keeps today's text tile.
- Both row types (incoming and sent) use one shared helper.
- `VERSION` is raised so browsers load the new card.
- README: the card screenshots are not regenerated in this change.

## Sources (sizes as listed by the server)
| Courier | Source | Bytes |
| --- | --- | --- |
| GLS | https://upload.wikimedia.org/wikipedia/commons/a/a6/GLS_Logo_2021.svg | 4795 |
| Express One | https://expressone.hu/assets/images/logo-black.svg | 4285 |
| Foxpost | https://www.foxpost.hu/img/header-logo-square.svg | 5025 |
| MPL (Magyar Posta) | https://upload.wikimedia.org/wikipedia/commons/6/69/Magyar_Posta_logo.svg | 20132 |
| DPD | https://github.com/simple-icons/simple-icons/blob/develop/icons/dpd.svg | 588 |
| Packeta | https://www.packeta.com/favicon.svg | 3773 |
| AlzaBox | https://upload.wikimedia.org/wikipedia/commons/1/1f/Alza.cz_logo.svg | 3573 |
| Gebrüder Weiss | https://upload.wikimedia.org/wikipedia/commons/5/58/Gebr%C3%BCder_Weiss_Transport_und_Logistik_Logo_deutsch.svg | 11181 |
| UPS | https://upload.wikimedia.org/wikipedia/commons/6/6b/United_Parcel_Service_logo_2014.svg | 2357 |
| Temu | https://upload.wikimedia.org/wikipedia/commons/a/a6/Temu_logo.svg | 2926 |
| Eurodis | https://eurodis.com/wp-content/themes/eurodis/layouts/images/logo.png | 8840 |
| Sameday | https://sameday.hu/app/themes/samedaytwo/public/images/favicon/android-icon-192x192.png | 15076 |
| DHL | https://upload.wikimedia.org/wikipedia/commons/a/ac/DHL_Logo.svg | 3074 |
| FedEx | https://upload.wikimedia.org/wikipedia/commons/b/b9/FedEx_Corporation_-_2016_Logo.svg | 2176 |
| Vinted | https://upload.wikimedia.org/wikipedia/commons/b/b8/Vinted_Logo_2022.svg | 3142 |

Total: about 91 KB (about 121 KB once embedded).

## Rights
The Wikimedia files are marked public domain (copyright only), and Simple Icons is CC0. The files taken from
courier websites carry no reuse licence that I have seen. All logos remain their owners' trademarks.

## Verification
Existing tests pass, and the card is rendered in a browser with all 15 couriers plus an unknown one, in both designs.
