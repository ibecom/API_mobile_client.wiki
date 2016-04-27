# Формат файла данных инициализации IBApi

Данные представлены в формате GeoJSON и содержат в себе сведения о координатах расположения маяков, необходимые для расчета местоположения устройства.

Все маяки во всем файле определяются как коллекция FeatureCollection

```
{
type: "FeatureCollection",
features: []
}
```

а каждый маяк - как объект Feature со следующими ключами (ключ id представляет из себя любой строковый идентификатор, одинаковый для всех маяков в этом файле данных)

```
{
type: "Feature",
geometry: {},
properties: {},
id: "Feature/1427191318615"
},
```

Координаты места расположения маяка задаются в ключе geometry и определяются в метрах в местной прямоугольной системе координат, положительное направление горизонтальной оси X слева направо, положительное направление вертикальной оси Y снизу вверх. Первой задается координата X, второй координата Y.

```
geometry: {
type: "Point",
coordinates: [
282.91829883436026,
30.277883868631328
]
},
```

В ключе properties задаются следующие параметры (параметр type: "node" является константой)

```
properties: {
relations: [],
tags: {},
type: "node"
},
```

Параметр relations определяет принадлежность маяка к зона мониторинга (type: "zone") и этажам или уровням здания (type: "level") в соответствии с их value. В этой структуре данных role, id, name могут быть какими угодно и в данный момент не анализируются.

```
relations: [
{
role: "",
id: "zone/75",
reltags: {
name: "LENTA",
type: "zone",
value: "75"
}
},
{
role: "",
id: "level/136",
reltags: {
name: "",
type: "level",
value: "1"
}
}
],
```

Параметр tags определяет уникальный id маяка, логические характеристики маяка по стандарту iBeacon (PUUID, major, minor) и высоту подвеса маяка height, измеренную в местной системе координат в метрах над уровнем пола этажа, к которому принадлежит маяк. Значения type: "node" и name: "node0" являются константами.

```
tags: {
id: 136,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 42,
minor: 1,
height: "3.80",
type: "node",
name: "node0"
},
```

Полное описание маяка в данном примере имеет вид

```
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
282.91829883436026,
30.277883868631328
]
},
properties: {
relations: [
{
role: "",
id: "zone/75",
reltags: {
name: "LENTA",
type: "zone",
value: "75"
}
},
{
role: "",
id: "level/136",
reltags: {
name: "",
type: "level",
value: "1"
}
}
],
tags: {
id: 136,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 42,
minor: 1,
height: "3.80",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318615"
},
```

### Полный пример файла данных

```
{
type: "FeatureCollection",
features: [
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
282.91829883436026,
30.277883868631328
]
},
properties: {
relations: [
{
role: "",
id: "zone/75",
reltags: {
name: "LENTA",
type: "zone",
value: "75"
}
},
{
role: "",
id: "level/136",
reltags: {
name: "",
type: "level",
value: "1"
}
}
],
tags: {
id: 136,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 42,
minor: 1,
height: "3.80",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318615"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
282.9150650031527,
44.086974419953535
]
},
properties: {
relations: [
{
role: "",
id: "zone/75",
reltags: {
name: "LENTA",
type: "zone",
value: "75"
}
},
{
role: "",
id: "level/137",
reltags: {
name: "",
type: "level",
value: "1"
}
}
],
tags: {
id: 137,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 41,
minor: 1,
height: "3.80",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318615"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
282.88840843788734,
58.993951427437516
]
},
properties: {
relations: [
{
role: "",
id: "zone/75",
reltags: {
name: "LENTA",
type: "zone",
value: "75"
}
},
{
role: "",
id: "level/138",
reltags: {
name: "",
type: "level",
value: "1"
}
}
],
tags: {
id: 138,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 40,
minor: 1,
height: "3.80",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318615"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
282.850736809008,
75.63643702916548
]
},
properties: {
relations: [
{
role: "",
id: "zone/75",
reltags: {
name: "LENTA",
type: "zone",
value: "75"
}
},
{
role: "",
id: "level/139",
reltags: {
name: "",
type: "level",
value: "1"
}
}
],
tags: {
id: 139,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 39,
minor: 1,
height: "3.80",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318615"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
282.915243114338,
92.40660717164104
]
},
properties: {
relations: [
{
role: "",
id: "zone/75",
reltags: {
name: "LENTA",
type: "zone",
value: "75"
}
},
{
role: "",
id: "level/140",
reltags: {
name: "",
type: "level",
value: "1"
}
}
],
tags: {
id: 140,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 38,
minor: 1,
height: "3.80",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318615"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
169.43967523516866,
0.15276168028414608
]
},
properties: {
relations: [
{
role: "",
id: "zone/270",
reltags: {
name: "Бургер Кинг",
type: "zone",
value: "270"
}
},
{
role: "",
id: "level/176",
reltags: {
name: "",
type: "level",
value: "3"
}
}
],
tags: {
id: 176,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 8,
minor: 1,
height: "3.20",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318615"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
34.830835624340736,
55.19608331296619
]
},
properties: {
relations: [
{
role: "",
id: "zone/292",
reltags: {
name: "Декатлон",
type: "zone",
value: "292"
}
},
{
role: "",
id: "level/161",
reltags: {
name: "",
type: "level",
value: "3"
}
}
],
tags: {
id: 161,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 23,
minor: 1,
height: "4.50",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318615"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
34.87870189218694,
45.59193896657448
]
},
properties: {
relations: [
{
role: "",
id: "zone/292",
reltags: {
name: "Декатлон",
type: "zone",
value: "292"
}
},
{
role: "",
id: "level/162",
reltags: {
name: "",
type: "level",
value: "3"
}
}
],
tags: {
id: 162,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 22,
minor: 1,
height: "4.50",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318615"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
34.830835624340736,
34.085982315261646
]
},
properties: {
relations: [
{
role: "",
id: "zone/292",
reltags: {
name: "Декатлон",
type: "zone",
value: "292"
}
},
{
role: "",
id: "level/163",
reltags: {
name: "",
type: "level",
value: "3"
}
}
],
tags: {
id: 163,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 21,
minor: 1,
height: "4.50",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318615"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
146.94889348274347,
31.55628393663502
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/114",
reltags: {
name: "",
type: "level",
value: "1"
}
}
],
tags: {
id: 114,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 59,
minor: 1,
height: "3.20",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
182.5601421896548,
51.0263981396249
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/130",
reltags: {
name: "",
type: "level",
value: "1"
}
}
],
tags: {
id: 130,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 48,
minor: 1,
height: "4.50",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
199.03367688466403,
51.07935437096301
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/131",
reltags: {
name: "",
type: "level",
value: "1"
}
}
],
tags: {
id: 131,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 47,
minor: 1,
height: "4.50",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
215.02739785767648,
51.0263981396249
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/132",
reltags: {
name: "",
type: "level",
value: "1"
}
}
],
tags: {
id: 132,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 46,
minor: 1,
height: "4.50",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
230.75455874400984,
55.8453500290816
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/133",
reltags: {
name: "",
type: "level",
value: "1"
}
}
],
tags: {
id: 133,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 45,
minor: 1,
height: "4.50",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
246.69496769968646,
55.73943977493599
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/134",
reltags: {
name: "",
type: "level",
value: "1"
}
}
],
tags: {
id: 134,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 44,
minor: 1,
height: "4.50",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
263.0618772468291,
55.8453500290816
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/135",
reltags: {
name: "",
type: "level",
value: "1"
}
}
],
tags: {
id: 135,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 43,
minor: 1,
height: "4.50",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
114.21054368518278,
37.538518119429405
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/96",
reltags: {
name: "",
type: "level",
value: "0"
}
}
],
tags: {
id: 96,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 1,
minor: 16,
height: "2.72",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
114.15485833630326,
21.885194606001974
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/97",
reltags: {
name: "",
type: "level",
value: "0"
}
}
],
tags: {
id: 97,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 1,
minor: 17,
height: "2.72",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
130.1364165417516,
37.48320554838176
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/98",
reltags: {
name: "",
type: "level",
value: "0"
}
}
],
tags: {
id: 98,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 1,
minor: 15,
height: "2.72",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
130.2189543782003,
21.86808102470967
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/99",
reltags: {
name: "",
type: "level",
value: "0"
}
}
],
tags: {
id: 99,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 1,
minor: 14,
height: "2.72",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
146.24227743020447,
37.327812202053394
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/100",
reltags: {
name: "",
type: "level",
value: "0"
}
}
],
tags: {
id: 100,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 1,
minor: 13,
height: "2.72",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
146.3814891326109,
21.89573675704995
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/101",
reltags: {
name: "",
type: "level",
value: "0"
}
}
],
tags: {
id: 101,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 1,
minor: 19,
height: "2.72",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
154.4836378198992,
37.35546793415611
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/102",
reltags: {
name: "",
type: "level",
value: "0"
}
}
],
tags: {
id: 102,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 1,
minor: 12,
height: "2.72",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
154.34442611749273,
21.923392489510142
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/103",
reltags: {
name: "",
type: "level",
value: "0"
}
}
],
tags: {
id: 103,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 1,
minor: 11,
height: "2.72",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
170.41269107431998,
21.881781177555634
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/104",
reltags: {
name: "",
type: "level",
value: "0"
}
}
],
tags: {
id: 104,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 1,
minor: 10,
height: "2.72",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
170.45206589140847,
37.52640470651969
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/105",
reltags: {
name: "",
type: "level",
value: "0"
}
}
],
tags: {
id: 105,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 1,
minor: 9,
height: "2.72",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
186.50551978998567,
21.853565939386097
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/106",
reltags: {
name: "",
type: "level",
value: "0"
}
}
],
tags: {
id: 106,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 1,
minor: 8,
height: "2.72",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
186.53428140682192,
37.587770113864586
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/107",
reltags: {
name: "",
type: "level",
value: "0"
}
}
],
tags: {
id: 107,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 1,
minor: 7,
height: "2.72",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
202.66559549684467,
29.94897294456885
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/108",
reltags: {
name: "",
type: "level",
value: "0"
}
}
],
tags: {
id: 108,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 1,
minor: 5,
height: "2.72",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
202.5959885324465,
37.73415055084204
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/109",
reltags: {
name: "",
type: "level",
value: "0"
}
}
],
tags: {
id: 109,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 1,
minor: 6,
height: "2.72",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
210.54420240147607,
35.90228089782704
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/110",
reltags: {
name: "",
type: "level",
value: "0"
}
}
],
tags: {
id: 110,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 1,
minor: 4,
height: "2.72",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
210.60479248711994,
44.19718711835489
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/111",
reltags: {
name: "",
type: "level",
value: "0"
}
}
],
tags: {
id: 111,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 1,
minor: 3,
height: "2.72",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
226.72778210562115,
51.03624146153098
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/112",
reltags: {
name: "",
type: "level",
value: "0"
}
}
],
tags: {
id: 112,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 1,
minor: 2,
height: "2.72",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
226.7951804913219,
44.94130334103063
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/113",
reltags: {
name: "",
type: "level",
value: "0"
}
}
],
tags: {
id: 113,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 1,
minor: 1,
height: "2.72",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
153.90616239543456,
31.701911363093814
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/115",
reltags: {
name: "",
type: "level",
value: "1"
}
}
],
tags: {
id: 115,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 58,
minor: 1,
height: "3.20",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
271.2719880290684,
40.75302952630027
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/116",
reltags: {
name: "",
type: "level",
value: "1"
}
}
],
tags: {
id: 116,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 57,
minor: 1,
height: "4.50",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
263.0618772468291,
39.32323005456785
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/117",
reltags: {
name: "",
type: "level",
value: "1"
}
}
],
tags: {
id: 117,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 56,
minor: 1,
height: "4.50",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
247.22809232582415,
36.72841006155533
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/118",
reltags: {
name: "",
type: "level",
value: "1"
}
}
],
tags: {
id: 118,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 55,
minor: 1,
height: "4.50",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
231.02111994388378,
37.15205439050243
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/119",
reltags: {
name: "",
type: "level",
value: "1"
}
}
],
tags: {
id: 119,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 54,
minor: 1,
height: "4.50",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
214.8141486751383,
40.8059846526482
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/120",
reltags: {
name: "",
type: "level",
value: "1"
}
}
],
tags: {
id: 120,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 53,
minor: 1,
height: "4.50",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
199.08698890199986,
38.952541958486066
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/122",
reltags: {
name: "",
type: "level",
value: "1"
}
}
],
tags: {
id: 122,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 52,
minor: 1,
height: "4.50",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
182.88001763325437,
37.62865384543201
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/127",
reltags: {
name: "",
type: "level",
value: "1"
}
}
],
tags: {
id: 127,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 51,
minor: 1,
height: "4.50",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
164.75379926888607,
36.30476573383872
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/128",
reltags: {
name: "",
type: "level",
value: "1"
}
}
],
tags: {
id: 128,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 50,
minor: 1,
height: "4.50",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
166.67304525131402,
51.0263981396249
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/129",
reltags: {
name: "",
type: "level",
value: "1"
}
}
],
tags: {
id: 129,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 49,
minor: 1,
height: "4.50",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
145.98116420620994,
-4.004498262773932
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/171",
reltags: {
name: "",
type: "level",
value: "3"
}
}
],
tags: {
id: 171,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 10,
minor: 1,
height: "3.20",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
154.12037671795787,
31.548678637054827
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/174",
reltags: {
name: "",
type: "level",
value: "3"
}
}
],
tags: {
id: 174,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 13,
minor: 1,
height: "3.20",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
147.15097954674488,
31.33797271928368
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/175",
reltags: {
name: "",
type: "level",
value: "3"
}
}
],
tags: {
id: 175,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 14,
minor: 1,
height: "3.20",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
155.14744707544855,
-3.9569524297090486
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/170",
reltags: {
name: "",
type: "level",
value: "3"
}
}
],
tags: {
id: 170,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 9,
minor: 1,
height: "3.20",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
154.12037671795787,
12.649432881865849
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/172",
reltags: {
name: "",
type: "level",
value: "3"
}
}
],
tags: {
id: 172,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 11,
minor: 1,
height: "3.20",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
147.13198398883588,
12.768295805578779
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/173",
reltags: {
name: "",
type: "level",
value: "3"
}
}
],
tags: {
id: 173,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 12,
minor: 1,
height: "3.20",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
146.96852690133468,
-2.2981735371443115
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/141",
reltags: {
name: "",
type: "level",
value: "2"
}
}
],
tags: {
id: 141,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 6,
minor: 1,
height: "3.20",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
154.09595544806766,
-2.3889384314067925
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/142",
reltags: {
name: "",
type: "level",
value: "2"
}
}
],
tags: {
id: 142,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 7,
minor: 1,
height: "3.20",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
153.8107471202909,
13.18544389507854
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/143",
reltags: {
name: "",
type: "level",
value: "2"
}
}
],
tags: {
id: 143,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 5,
minor: 1,
height: "3.20",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
146.8432290220825,
13.174098975483206
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/144",
reltags: {
name: "",
type: "level",
value: "2"
}
}
],
tags: {
id: 144,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 4,
minor: 1,
height: "3.20",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
146.80254286139248,
31.54642181661718
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/145",
reltags: {
name: "",
type: "level",
value: "2"
}
}
],
tags: {
id: 145,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 2,
minor: 1,
height: "3.20",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
153.80116585171834,
31.669820496075367
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/146",
reltags: {
name: "",
type: "level",
value: "2"
}
}
],
tags: {
id: 146,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 3,
minor: 1,
height: "3.20",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
45.98354467550614,
29.949543507027286
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/164",
reltags: {
name: "",
type: "level",
value: "3"
}
}
],
tags: {
id: 164,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 20,
minor: 1,
height: "4.50",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
62.11428658334617,
30.900449108168115
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/165",
reltags: {
name: "",
type: "level",
value: "3"
}
}
],
tags: {
id: 165,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 19,
minor: 1,
height: "4.50",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
78.4364924493761,
30.187270461047795
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/166",
reltags: {
name: "",
type: "level",
value: "3"
}
}
],
tags: {
id: 166,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 18,
minor: 1,
height: "4.50",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
96.48186280716598,
28.047732308721677
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/167",
reltags: {
name: "",
type: "level",
value: "3"
}
}
],
tags: {
id: 167,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 17,
minor: 1,
height: "4.50",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
111.94248475752359,
27.144372540663806
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/168",
reltags: {
name: "",
type: "level",
value: "3"
}
}
],
tags: {
id: 168,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 16,
minor: 1,
height: "4.50",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
131.98008994826984,
26.76619524925162
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/169",
reltags: {
name: "",
type: "level",
value: "3"
}
}
],
tags: {
id: 169,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 15,
minor: 1,
height: "4.50",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
231.42553920115608,
55.57060723107789
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/147",
reltags: {
name: "",
type: "level",
value: "3"
}
}
],
tags: {
id: 147,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 37,
minor: 1,
height: "4.50",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
247.3169531093499,
55.57060723107789
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/148",
reltags: {
name: "",
type: "level",
value: "3"
}
}
],
tags: {
id: 148,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 36,
minor: 1,
height: "4.50",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
263.7943695150031,
55.41165670927955
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/149",
reltags: {
name: "",
type: "level",
value: "3"
}
}
],
tags: {
id: 149,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 35,
minor: 1,
height: "4.50",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
278.43573901245225,
55.45104437131789
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/150",
reltags: {
name: "",
type: "level",
value: "3"
}
}
],
tags: {
id: 150,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 34,
minor: 1,
height: "4.50",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
278.7065080890782,
41.53253615198911
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/151",
reltags: {
name: "",
type: "level",
value: "3"
}
}
],
tags: {
id: 151,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 33,
minor: 1,
height: "4.50",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
263.1372728247485,
38.97744770808447
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/152",
reltags: {
name: "",
type: "level",
value: "3"
}
}
],
tags: {
id: 152,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 32,
minor: 1,
height: "4.50",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
248.8541917875869,
36.48959837587578
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/153",
reltags: {
name: "",
type: "level",
value: "3"
}
}
],
tags: {
id: 153,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 31,
minor: 1,
height: "4.50",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
231.3895707604859,
33.59831437385116
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/154",
reltags: {
name: "",
type: "level",
value: "3"
}
}
],
tags: {
id: 154,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 30,
minor: 1,
height: "4.50",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
215.2111050737479,
31.51389971018682
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/155",
reltags: {
name: "",
type: "level",
value: "3"
}
}
],
tags: {
id: 155,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 29,
minor: 1,
height: "4.50",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
198.89725373550198,
30.505311933200744
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/156",
reltags: {
name: "",
type: "level",
value: "3"
}
}
],
tags: {
id: 156,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 28,
minor: 1,
height: "4.50",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
183.46340300948523,
29.02605037741544
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/157",
reltags: {
name: "",
type: "level",
value: "3"
}
}
],
tags: {
id: 157,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 27,
minor: 1,
height: "4.50",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
168.7064749750333,
28.15194193015681
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/158",
reltags: {
name: "",
type: "level",
value: "3"
}
}
],
tags: {
id: 158,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 26,
minor: 1,
height: "4.50",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
62.06642142869487,
57.19298507177831
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/159",
reltags: {
name: "",
type: "level",
value: "3"
}
}
],
tags: {
id: 159,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 25,
minor: 1,
height: "4.50",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
},
{
type: "Feature",
geometry: {
type: "Point",
coordinates: [
42.77654257843762,
58.90461515248139
]
},
properties: {
relations: [
{
role: "",
id: "zone/336",
reltags: {
name: "Координатная зона",
type: "zone",
value: "336"
}
},
{
role: "",
id: "level/160",
reltags: {
name: "",
type: "level",
value: "3"
}
}
],
tags: {
id: 160,
PUUID: "e8dce931-56ec-46b5-b913-775a35a8263b",
major: 24,
minor: 1,
height: "4.50",
type: "node",
name: "node0"
},
type: "node"
},
id: "Feature/1427191318635"
}
]
}
```
