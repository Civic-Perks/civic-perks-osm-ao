# Angola — OpenStreetMap places and cities

The named places and the cities of **Angola** (AO), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 13,409 places in 2 part(s) of this repository
- 4,484 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **21 cities**, **156 towns** and 4,307 smaller settlements, 4,484 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Benguela | city | -12.5790 | 13.4037 |
| Buco-Zau | city | -4.7622 | 12.5389 |
| Cabinda | city | -5.5576 | 12.1920 |
| CENTRALIDADE DO QUIBAÚLA (Sumbe) | city | -11.1024 | 13.9037 |
| Cuíto | city | -12.3849 | 16.9390 |
| Huambo | city | -12.7773 | 15.7347 |
| Lobito | city | -12.3507 | 13.5464 |
| Luanda | city | -8.8494 | 13.2328 |
| Luanda | city | -8.8273 | 13.2439 |
| Lubango | city | -14.9196 | 13.4898 |
| Lucapa | city | -8.4195 | 20.7411 |
| Luena | city | -11.7790 | 19.9123 |
| M'banza Congo | city | -6.2678 | 14.2418 |
| Malanje | city | -9.5484 | 16.3475 |
| Menongue | city | -14.6611 | 17.6820 |
| Moçâmedes | city | -15.1951 | 12.1458 |
| N'dalatando | city | -9.2985 | 14.9145 |
| Ondjiva | city | -17.0705 | 15.7280 |
| Saurimo | city | -9.6589 | 20.3981 |
| Sumbe | city | -11.2019 | 13.8397 |
| Uíge | city | -7.6117 | 15.0564 |
| Alto Dondo | town | -9.6791 | 14.4724 |
| Alto Hama | town | -12.2224 | 15.5501 |
| Ambriz | town | -7.8443 | 13.1065 |
| Andulo | town | -11.4873 | 16.6979 |
| Bailundo | town | -12.1922 | 15.8609 |
| Balombo | town | -12.3542 | 14.7723 |
| Balombo | town | -12.3533 | 14.7752 |
| Bandeira | town | -14.0093 | 15.1817 |
| Bembe | town | -7.0292 | 14.3063 |
| Bibala | town | -14.7603 | 13.3541 |
| Bocoio | town | -12.4690 | 14.1371 |
| Buela | town | -5.9181 | 14.5504 |
| Bundas | town | -14.1119 | 21.4354 |
| Bungo | town | -7.4400 | 15.3867 |
| Cachiungo | town | -12.5669 | 16.2270 |
| Cachoeira | town | -10.9835 | 14.0966 |
| Caconda | town | -13.7388 | 15.0620 |
| Cacongo | town | -5.2215 | 12.1413 |
| Cacuaco | town | -8.7771 | 13.3702 |
| Cacula | town | -14.4946 | 14.1171 |
| Caculama | town | -9.4848 | 16.8525 |
| Cacuso | town | -9.4220 | 15.7407 |
| Cadá | town | -10.8642 | 14.3287 |
| Cafunfo | town | -8.7677 | 18.0014 |
| Cahama | town | -16.2828 | 14.3025 |
| Calai | town | -17.8874 | 19.7693 |
| Calandala | town | -9.1652 | 17.9966 |
| Calandula | town | -9.0895 | 15.9571 |
| Calonda | town | -8.4685 | 20.5508 |
| Caluango | town | -8.2679 | 19.6999 |
| Calucinga | town | -11.3249 | 16.1951 |
| Calulo | town | -10.0009 | 14.8983 |
| Calulo | town | -9.9999 | 14.8935 |
| Caluquembe | town | -13.7871 | 14.6887 |
| Camabatela | town | -8.1887 | 15.3742 |
| Camacupa | town | -12.0224 | 17.4705 |
| Camanongue | town | -11.4343 | 20.1675 |
| Camaxilo | town | -8.3386 | 18.9158 |
| Cambandua | town | -12.5103 | 17.3227 |

The other 117 towns are in the same files, in name order within their part.

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
