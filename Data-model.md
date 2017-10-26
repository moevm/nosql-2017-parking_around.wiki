## ER-модель для реляционной базы данных 
![](https://github.com/moevm/nosql-2017-parking_around/blob/master/ER(parking-around).jpg)
* Описание назначений таблиц, типов данных и сущностей.

Реляционная модель состоит из следующих таблиц:
1. Vertex (24 байта) 
* id - счетчик, 8 байт 
* coordinate_x - decimal, 9 байт(при точности 10-19 символов) 
* coordinate_y- 9 байт(при точности 10-19 символов) 

2. Edge (42 байта) 
* id - счетчик, 8 байт
* start_vertex -счетчик, 8 байт
* end_vertex -счетчик, 8 байт
* name - varchar(20) , 20 байт