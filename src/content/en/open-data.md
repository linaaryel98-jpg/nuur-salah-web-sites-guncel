---
title: Open mosque data
description: The OpenStreetMap mosque data bundled in Nuur Salah, published under the ODbL 1.0 licence.
updated: 2026-12-08
---

Nuur Salah's "Find a mosque" feature searches mosque data stored on your device. That data is a database derived from OpenStreetMap, and we publish it here so anyone can use it under the same licence.

## Licence and attribution

Contains information from OpenStreetMap, © **OpenStreetMap contributors**, made available under the [Open Database Licence (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/). See also [openstreetmap.org/copyright](https://www.openstreetmap.org/copyright). The licence text is included in the download.

## Download

- File: [nuur-camii-verisi-2026-12-08.zip](https://github.com/linaaryel98-jpg/nuur-salah-open-data/releases/download/open-data-2026-12-08/nuur-camii-verisi-2026-12-08.zip) (10.6 MB, hosted on GitHub Releases)
- SHA-256: `6ac203b6d769b041a064c3b09c0bb5b69d9de697be21a5bb7c89dff7a8c50b4f`
- Dataset date: 8 December 2026. 308,049 records (mosques and prayer rooms: nodes, and the centre points of ways and relations).
- Repository with README, licence and build scripts: [github.com/linaaryel98-jpg/nuur-salah-open-data](https://github.com/linaaryel98-jpg/nuur-salah-open-data)

## What is in the archive

- `m_*.bin`: the exact files bundled in the app (10° × 10° cells holding gzip-compressed 1° × 1° tiles).
- `records.jsonl.gz`: all records in readable form (id, latitude, longitude, name, names by language, address).
- `README-ODbL.txt`, `ODbL-1.0.txt`, `VERSION.txt`, `SHA256SUMS`.
- `tool/`: the scripts used to download regional extracts and build the files, so the database can be reproduced.

## How the data was made

Regional extracts were downloaded from [Geofabrik](https://download.geofabrik.de/) (versions of 6–7 December 2026) and filtered to objects tagged `amenity=place_of_worship` with `religion=muslim`, or `building=mosque`. Names in Turkish, English, German, French, Arabic and Japanese and the street address are kept when present. For ways and relations the centre of the bounding box of their members is stored. Coordinates are rounded to 5 decimals. Records with the same normalised name within 25 m (typically a node and the building outline of the same mosque) are merged into one: 2,074 of the 310,123 raw records were merged; differently named and unnamed records are kept. We did not add data from other sources.

## Terms of reuse

You may copy, distribute and adapt this database, provided that you (1) credit "© OpenStreetMap contributors", (2) state that the data is under the ODbL and keep the licence notice, and (3) if you publish an adapted database, offer it under the ODbL as well. Works you produce from it, such as maps, are not subject to the ODbL but need the attribution. The data comes without any warranty; it may be incomplete or out of date. Nuur Salah's own source code, design and other content are not part of this download.

To correct a record, edit it on [openstreetmap.org](https://www.openstreetmap.org/); corrections reach the next version of this package. Questions: info@nuursalah.com.
