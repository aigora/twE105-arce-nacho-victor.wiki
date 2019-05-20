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


Si seleccionamos la opción A-ALQUILAR, saldrán por pantalla varios filtros de búsqueda como se ha visto en el apartado anterior. Una vez encontrada una casa al gusto del cliente, le da la opción de cancelar la reserva:

![](https://github.com/aigora/twE105-arce-nacho-victor/blob/master/RESERVA.png)
