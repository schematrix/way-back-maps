# Way Back maps

Street maps for [Way Back](https://github.com/schematrix/way-back), the offline map app for the Kode Dot.

The app reads `catalog.txt`, shows the list and fetches the map you pick, a part at a time. A line of the catalog is

    id;name;bytes;parts;west;south;east;north

and the map itself is `<id>.000`, `<id>.001` and so on, 16 MB a part.

To add a region, make it with `tools/make_pack.py` of the app, put its parts here and add its line to `catalog.txt`.

## Licence

Map data (c) OpenStreetMap contributors. These files are a database made from OpenStreetMap and are shared under the Open Database License 1.0, https://opendatacommons.org/licenses/odbl/1-0/. See https://www.openstreetmap.org/copyright.
