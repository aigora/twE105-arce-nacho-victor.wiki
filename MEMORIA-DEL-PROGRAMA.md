1. EXPLICACIÓN PROGRAMA

Hemos tratado de realizar de realizar un programa que funcione de una manera similar a como funciona una página web de alquiler de viviendas. Contando con un amplio catálogo de viviendas disponibles, el programa aplica unos filtros de búsqueda, preguntando así la temporada que desea, si prefiere chalet o piso, piscina...
Aplicados una vez estos filtros el programa compara las características del piso que el usuario desea con los apartamentos disponibles en el catálogo, y cuando encuentra un apartamento que cumple las exigencias del usurario; el programa lo imprime por pantalla incluyendo el coste de su alquiler. Una vez confirmada la reserva la vivienda se guarda en el fichero, y en catálogo aparece como 'Reservada'. 
Dentro de los objetivos iniciales del programa nos propusimos incluir códigos de descuento, pero al final no ha sido posible incluirlos en el programa

2. FUNCIONES IMPLEMENTADAS

La mayor parte de las funciones implementadas en el programa son aquellas cuyo fin resulta realizar el filtro de búsqueda de apartamentos. Ayudándonos también de funciones para realizar el coste de alquiler:
> float calcularPrecioFinalPorDia(struct Tprecios nuestrosPrecios, struct Tcaracteristica pisoSeleccionado, int temporada);>  

O para leer el contenido de los ficheros:
> void mostrarApartamentoEnFichero(struct Tcaracteristica *pisosDisponibles, int indice, char ciudades[NUMCIUDADES][15]);> 

Las funciones utilizadas para realizar el filtro de búsqueda:
- Elegir la temporada:
![](https://github.com/aigora/twE105-arce-nacho-victor/blob/master/temporada.png)

- PISCINA:




![](https://github.com/aigora/twE105-arce-nacho-victor/blob/master/PISCINA.png)

  3.- GUÍA DE PROGRAMA


El programa es muy intuitivo y sencillo. Partimos del menú principal del programa, donde podemos alquilar, ver el catálogo de apartamentos disponibles, ver las viviendas alquiladas, o salir y cerrar el programa.

![](https://github.com/aigora/twE105-arce-nacho-victor/blob/master/MENU.png)


Si seleccionamos la opción A-ALQUILAR, saldrán por pantalla varios filtros de búsqueda como se ha visto en el apartado anterior. Una vez encontrada una casa al gusto del cliente, muestra el precio y le da la opción de cancelar la reserva:

![](https://github.com/aigora/twE105-arce-nacho-victor/blob/master/RESERVA.png)

Si seleccionamos la opción V-VER CATÁLOGO DE APARTAMENTOS el programa muestra por pantalla todos los apartamentos, con sus características y mostrando su estado, es decir si está libre o reservado.

![](https://github.com/aigora/twE105-arce-nacho-victor/blob/master/CATALOGO.png)

Si seleccionamos la opción R- VER RESERVAS REALIZADAS DE APARTAMENTOS, el programa pedirá el nombre de usuario y la contraseña, y si se introducen de manera correcta en menos de 4 intentos el programa mostrará por pantalla las reservas realizadas, en caso contrario el programa vuelve al menú principal.

![](https://github.com/aigora/twE105-arce-nacho-victor/blob/master/RESERVAS%20USUARIO.png)


Por último si seleccionamos la opción S-SALIR, el programa se cerrará de manera automática.


  4.- EXPLICACIÓN FUNCIONES


  5.- EXPLICACIÓN FICHEROS

