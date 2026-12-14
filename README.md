# Japan Transport Hub transport data and maps

Selected rail, bus and ferry connections across Japan, with station and place records, route files and maps in eight languages.

- [Japan Transport Hub](https://japantransporthub.com/)
- [Original map and dataset downloads](https://japantransporthub.com/japan-transport-map/)
- [Hugging Face dataset](https://huggingface.co/datasets/JapanTransportHub/japan-transport-data)
- [Live uMap viewer](https://umap.openstreetmap.fr/en/map/japan-transport-hub-rail-bus-and-ferry-map_1497291)
- [Current GeoJSON on Japan Transport Hub](https://japantransporthub.com/data/japan-transport/places.geojson)

GitHub Actions checks the live website every Saturday at 21:17 Bangkok time. It validates the public files before committing changes. The same workflow can refresh the Hugging Face copy when its write secret is configured. The links on both platforms always point to the current website downloads.

Japan Transport Hub licenses its original compilation under CC BY 4.0. Station coordinates are based on National Land Numerical Information railway data from the Ministry of Land, Infrastructure, Transport and Tourism of Japan (MLIT), processed by Japan Transport Hub. See the [licence and source credits](https://japantransporthub.com/data/japan-transport/LICENSE.txt). Route lines are schematic.
