# Pasar valores de Dolar Today a H2 database.

* Bajar de dolar today sheet
* Seleccionar celdas de fecha
* Format -> Number -> Date
* Format -> Number - > More formats -> More date and time format
* Cambiar columna de date a nombre en la tabla: JHI_DATE
* Cambiar Columna de DolarToday a: CONVERSIONVALUE

## Importar

`INSERT INTO EXCHANGE_RATE SELECT * FROM CSVREAD('/Users/poolebu/Desktop/ErnestoLab/venezuelaApp/historic-exchange/DB/dolarToday.csv');`
