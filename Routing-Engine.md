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

## Источники

Для выгрузки данных можно воспользоваться одним из двух способов:

1. [metro extracts](https://mapzen.com/data/metro-extracts/)
2. [OpenStreetMap API](http://wiki.openstreetmap.org/wiki/API_v0.6)

### metro extracts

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

# Теоретические основы

Для дальнейшей