En esta sección veremos cómo generar locaciones para poder agregar una locación a un evento.

Primero daremos click en la opción locations.
[![Captura-de-pantalla-de-2019-06-11-17-10-04.png](https://i.postimg.cc/9MG7p8Wy/Captura-de-pantalla-de-2019-06-11-17-10-04.png)](https://postimg.cc/ftRyWvSb)

Luego damos click al botón "añadir location".

[![Captura-de-pantalla-de-2019-06-11-17-15-23.png](https://i.postimg.cc/bNHjhQvL/Captura-de-pantalla-de-2019-06-11-17-15-23.png)](https://postimg.cc/6y3PV4nG)

Ahora agregamos la información name, Lat, Lng, address1 y address2.

[![Captura-de-pantalla-de-2019-06-11-17-16-57.png](https://i.postimg.cc/xCxcgWwJ/Captura-de-pantalla-de-2019-06-11-17-16-57.png)](https://postimg.cc/FdSrHnsN)


El campo name sera usado para desplegar el nombre del lugar en cuestión

El campo address1 es para albergar la calle, numero exterior y numero interior.

El campo address2 es para albergar colonia, codigo postal, ciudad y delegación/municipio.

[![Captura-de-pantalla-de-2019-06-11-17-27-40.png](https://i.postimg.cc/Gh2GGjsS/Captura-de-pantalla-de-2019-06-11-17-27-40.png)](https://postimg.cc/6Tk8Nncd)

Podremos obtener los datos Lng y Lat de una url de google maps como la siguiente.

https://www.google.com/maps/place/R%C3%ADo+Misisipi+49,+Cuauht%C3%A9moc,+06500+Ciudad+de+M%C3%A9xico,+CDMX,+M%C3%A9xico/@19.4275856,-99.1753526,17z/data=!3m1!4b1!4m5!3m4!1s0x85d1ff4b89b6b6f3:0xda0e578e2c36b311!8m2!3d19.4275806!4d-99.1731639?hl=es-ES

Es muy importante tomar en cuenta que **aparece 2 veces latitud y longitud en la url**, el primer par, indica el centro del mapa que se despliega, mientras que el segundo par indica la posición del marcador, es decir la locación que realmente queremos agregar.

google.com/maps/place/R%C3%ADo+Misisipi+49,+Cuauht%C3%A9moc,+06500+Ciudad+de+M%C3%A9xico,+CDMX,+M%C3%A9xico/@**19.4275856,-99.1753526**,17z/data=!3m1!4b1!4m5!3m4!1s0x85d1ff4b89b6b6f3:0xda0e578e2c36b311!8m2!3d**19.4275806!4d-99.1731639**?hl=es-ES

Tambien es muy importante tomar en cuenta que los valores de lng y lat pueden ser negativos, es decir inician con un signo de "-". El par de Lng, Lat que ocuparemos sería, **19.4275806!4d-99.1731639**, por lo tanto en este caso los datos que requerimos son: 

* Lat : **19.4275806**
* Lng : **-99.1731639**