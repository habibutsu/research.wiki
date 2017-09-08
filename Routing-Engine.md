Как написать свой routing engine за пару часов

# Подготовка данных

## Инструментарий

Для подготовки и предварительной обработки данных можно использовать следующие утилиты

* [osmconvert](http://wiki.openstreetmap.org/wiki/Osmconvert) - утилита для конвертирования OpenStreetMap файлов
* [osmfilter](http://wiki.openstreetmap.org/wiki/Osmfilter)
* [osm2pgsql](http://wiki.openstreetmap.org/wiki/Osm2pgsql) - утилита для конвертирования и загрузки OpenStreetMap данных в [PostgreSQL](https://www.postgresql.org/) с установленным расширением [postGIS](http://postgis.net/)
* [osmium](http://osmcode.org/osmium/) - утилита для конвертирования и объединения OpenStreetMap файлов

Для установки может быть выполнена следующая команда

```
apt-get install -y osm2pgsql osmctools osmium-tool
```

## Данные

### GIS-данные

Для выгрузки данных можно воспользоваться одним из двух способов:

1. [metro extracts](https://mapzen.com/data/metro-extracts/)
2. [OpenStreetMap API](http://wiki.openstreetmap.org/wiki/API_v0.6)

#### metro extracts

Предоставляет еженедельную выгрузку городов

Пример:
```
wget https://s3.amazonaws.com/metro-extracts.mapzen.com/minsk_belarus.osm.pbf
```

### OpenStreetMap API

API к OpenStreetMap данным. Кроме всего прочего также позволяет выгружать определенные области, например [Минск](https://www.openstreetmap.org/relation/59195) можно выгрузить следующим образом:
```
wget https://www.openstreetmap.org/api/0.6/relation/59195/full -O minsk_belarus.osm
```

### Поездки

data-set с поездками можно взять на https://data.cityofnewyork.uss или http://www.nyc.gov

Пример
```
wget \
    https://data.cityofnewyork.us/api/views/2np7-5jsg/rows.csv?accessType=DOWNLOAD \
    2014_Green_Taxi_Trip_Data.csv
```

Или на странице
http://www.nyc.gov/html/tlc/html/about/trip_record_data.shtml

### Трафик

http://data.beta.nyc/dataset/nyc-real-time-traffic-speed-data-feed-archived

# Теоретические основы

Для того чтобы двигаться дальше нужно знать некоторые базовые алгоритмы которые будут использоваться

* [EfficientRoutePlanningSS2012](http://ad-wiki.informatik.uni-freiburg.de/teaching/EfficientRoutePlanningSS2012)
* [Contraction hierarchies](https://en.wikipedia.org/wiki/Contraction_hierarchies)
* [Contraction Hierarchies: Faster and Simpler
Hierarchical Routing in Road Networks](http://algo2.iti.kit.edu/schultes/hwy/contract.pdf)
* [Contraction Hierarchies path finding algorithm, illustrated using three.js](https://www.mjt.me.uk/posts/contraction-hierarchies/)
* [Hidden Markov model](https://en.wikipedia.org/wiki/Hidden_Markov_model)
* [Hidden Markov Map Matching Through Noise and Sparseness](http://research.microsoft.com/en-us/um/people/jckrumm/Publications%202009/map%20matching%20ACM%20GIS%20camera%20ready.pdf)
* [Online map-matching based on Hidden Markov model for real-time traffic sensing applications](http://www.mit.edu/~jaillet/general/map_matching_itsc2012-final.pdf)
* [R-tree](https://en.wikipedia.org/wiki/R-tree)
