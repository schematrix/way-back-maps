# Way Back maps

Street maps for [Way Back](https://github.com/schematrix/way-back), the offline map app for the Kode Dot. Pick a country and a city on the Dot, fetch it once over Wi-Fi, and it works with no network after that.

![Choosing a country, a city, fetching it, and the map on the Dot](docs/preview.png)

## What is here

917 city maps in 21 countries, 2.35 GB in all. Each map is a city and what is around it, down to the street names.

| Country | Folder | Maps | Size |
|---|---|---|---|
| Andorra | `packs/ad/` | 1 | 154 kB |
| Austria | `packs/at/` | 7 | 28 MB |
| Belgium | `packs/be/` | 19 | 106 MB |
| Czechia | `packs/cz/` | 17 | 47 MB |
| Denmark | `packs/dk/` | 12 | 30 MB |
| Finland | `packs/fi/` | 20 | 39 MB |
| France | `packs/fr/` | 76 | 319 MB |
| Germany | `packs/de/` | 131 | 491 MB |
| Ireland | `packs/ie/` | 5 | 16 MB |
| Italy | `packs/it/` | 95 | 179 MB |
| Luxembourg | `packs/lu/` | 1 | 9 MB |
| Monaco | `packs/mc/` | 1 | 60 kB |
| Netherlands | `packs/nl/` | 36 | 217 MB |
| Poland | `packs/pl/` | 73 | 172 MB |
| Portugal | `packs/pt/` | 14 | 29 MB |
| Slovakia | `packs/sk/` | 9 | 17 MB |
| Spain | `packs/es/` | 90 | 127 MB |
| Sweden | `packs/se/` | 21 | 38 MB |
| Switzerland | `packs/ch/` | 10 | 31 MB |
| Türkiye | `packs/tr/` | 154 | 99 MB |
| United Kingdom | `packs/gb/` | 125 | 353 MB |

## How it is laid out

- `catalog.txt` is the list the app reads. A line is

      id;name;bytes;parts;west;south;east;north;country

- `packs/<country>/` holds the maps of a country. A map is `<id>.000`, `<id>.001` and so on, 16 MB a part. The folder is the id up to its first dash, so `de-berlin.000` is in `packs/de/`.

The app shows the list country by country and fetches the map you pick, a part at a time. A fetch that is cut short goes on from where it was.

## Adding a map

Make it with `tools/make_pack.py` and `tools/make_cities.py` of the app, put its parts in the folder of its country and add its line to `catalog.txt`.

## Licence

Map data (c) OpenStreetMap contributors. These files are a database made from OpenStreetMap and are shared under the Open Database License 1.0, https://opendatacommons.org/licenses/odbl/1-0/. See https://www.openstreetmap.org/copyright.
