# Malawi — OpenStreetMap places and cities

The named places and the cities of **Malawi** (MW), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 27,240 places in 2 part(s) of this repository
- 2,590 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- 244 transport stops and 7 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **5 cities**, **70 towns** and 2,515 smaller settlements, 2,590 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Blantyre | city | -15.7863 | 35.0036 |
| Lilongwe | city | -13.9875 | 33.7681 |
| Limbe | city | -15.8074 | 35.0525 |
| Mzuzu | city | -11.4608 | 34.0226 |
| Zomba | city | -15.3863 | 35.3268 |
| Balaka | town | -14.9859 | 34.9605 |
| Bangula | town | -16.5751 | 35.1178 |
| Benga | town | -13.3750 | 34.2589 |
| Bua | town | -13.2926 | 33.5358 |
| Chatoloma | town | -12.7020 | 33.4870 |
| Chikumbeni | town | -15.4404 | 35.2998 |
| Chikwawa | town | -16.0271 | 34.7912 |
| Chilumba | town | -10.4340 | 34.2556 |
| Chintheche | town | -11.8314 | 34.1693 |
| Chipoka | town | -13.9903 | 34.5153 |
| Chiponde | town | -12.0901 | 34.7424 |
| Chipyela | town | -12.0684 | 34.7358 |
| Chisenga | town | -9.9810 | 33.3961 |
| Chitipa | town | -9.7026 | 33.2748 |
| Chobo | town | -16.0528 | 34.8629 |
| Dedza | town | -14.3807 | 34.3282 |
| Domasi | town | -15.2827 | 35.3992 |
| Dowa | town | -13.6577 | 33.9302 |
| Dyeratu | town | -16.0406 | 34.7990 |
| Edingeni | town | -12.0453 | 33.3119 |
| Ekwendeni | town | -11.3723 | 33.8818 |
| Golomoti | town | -14.4277 | 34.5960 |
| Kameme | town | -9.5692 | 33.0926 |
| Kampini Trading Center | town | -14.2941 | 33.7844 |
| Kapichira | town | -16.0154 | 34.7929 |
| Kapoka | town | -9.7893 | 33.4455 |
| Kaporo | town | -9.7645 | 33.8758 |
| Karonga | town | -9.9393 | 33.9271 |
| Kasungu | town | -13.0396 | 33.4784 |
| Katumbi | town | -10.8134 | 33.5222 |
| Lirangwe | town | -15.5287 | 35.0256 |
| Livingstonia | town | -10.6099 | 34.1073 |
| Liwonde | town | -15.0702 | 35.2268 |
| Lobi | town | -14.3825 | 34.0760 |
| Luchenza | town | -16.0052 | 35.3089 |
| Lufita | town | -9.7122 | 33.3550 |
| Machinga | town | -15.1766 | 35.2982 |
| Mangochi | town | -14.4805 | 35.2606 |
| Mapalera | town | -16.1031 | 34.9171 |
| Marka | town | -17.1231 | 35.2281 |
| Mbamba Bay | town | -11.2854 | 34.8034 |
| Mchinji | town | -13.7972 | 32.8875 |
| Misuku | town | -9.6817 | 33.5245 |
| Mitundu | town | -14.2487 | 33.7788 |
| Monkey Bay | town | -14.0831 | 34.9145 |
| Mponela | town | -13.5297 | 33.7371 |
| Msitu | town | -13.9764 | 33.2733 |
| Msundwe | town | -14.0251 | 33.4811 |
| Mtunthama | town | -13.0365 | 33.6798 |
| Mwanza | town | -15.6092 | 34.5234 |
| Mzimba | town | -11.8990 | 33.5952 |
| Nambuma | town | -13.7057 | 33.6046 |
| Namitambo | town | -15.8404 | 35.2697 |
| Namitete | town | -14.0229 | 33.3608 |
| Nchalo | town | -16.2697 | 34.8709 |
| Neno | town | -15.3919 | 34.6541 |
| Ngabu | town | -16.4584 | 34.8866 |
| Nkhata Bay | town | -11.6070 | 34.2984 |
| Nkhotakota | town | -12.9270 | 34.2967 |
| Nsanje | town | -16.9232 | 35.2619 |
| Nsaru | town | -13.8856 | 33.5052 |
| Ntaja | town | -14.8653 | 35.5251 |
| Ntcheu | town | -14.8178 | 34.6383 |
| Ntchisi | town | -13.3576 | 33.9193 |
| Phalombe | town | -15.8066 | 35.6481 |
| Rumphi | town | -11.0160 | 33.8588 |
| Salima | town | -13.7766 | 34.4483 |
| Thyolo | town | -16.0669 | 35.1486 |
| Tsangano | town | -14.7752 | 34.5680 |
| Uliwa | town | -10.4525 | 34.2107 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
