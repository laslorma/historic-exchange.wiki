# Pasar valores de Dolar Today a H2 database.

* Bajar de dolar today sheet: https://dolartoday.com/historico-dolar/
* Seleccionar celdas de fecha
* Format -> Number -> Date
* Format -> Number - > More formats -> More date and time format y elegir format 2010-06-23
* Cambiar columna de date a nombre en la tabla: JHI_DATE
* Cambiar Columna de DolarToday a: CONVERSIONVALUE

Agregar las columnas vacias necesarias para que quede en este orden

```
ID,JHI_DATE,FROMCURRENCY,TOCURRENCY,CONVERSIONVALUE,SISTEMA,
```

## Importar
### H2
```
INSERT INTO EXCHANGE_RATE SELECT * FROM CSVREAD('/Users/poolebu/Desktop/ErnestoLab/venezuelaApp/historic-exchange/DB/dolarToday.csv');
```

### Mysql
```
LOAD DATA INFILE '/home/development/production/historic-exchange/DB/dolarToday2da.csv' INTO TABLE exchange_rate
  FIELDS TERMINATED BY ','
  LINES TERMINATED BY '\n'
  IGNORE 1 LINES;
```

En google cloud, hacer


Editar 

`sudo emacs /etc/mysql/my.cnf `

Agregar

```
[mysqld]
secure-file-priv = ""
```
Para permitir correr 
```
LOAD DATA INFILE '/home/ernesto/historic-exchange/DB/dolarToday2da.csv' INTO TABLE exchange_rate
  FIELDS TERMINATED BY ','
  LINES TERMINATED BY '\n'
  IGNORE 1 LINES;
```
