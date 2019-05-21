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

Se han usado una gran variedad de funciones para tener ordenado correctamente el programa y así tener una facilidad en la lectura.Las funciones se han utilizado para descomponer el programa mas fácilmente y poder trabajar cada uno con ellas y subirlas poco a poco.

Se han estructurado para ir obteniendo el filtro de búsqueda del usuario y por si hay alguna modificación, ir directamente a ellas y no en el desarrollo del programa como tal.

Las funciones se podrían dividir para la selección de filtros:

void SeleccionaTemporada(struct Tfiltros *FitrosDelUsuario);

int SeleccionaTipoDeCasa(struct Tfiltros *FitrosDelUsuario);

int SeleccionaPiscina(struct Tfiltros *FiltrosDelUsuario);

int SeleccionaWifi(struct Tfiltros *FiltrosDelUsuario);

int SeleccionaUbicacion(struct Tfiltros *FiltrosDelUsuario);

int SeleccionaNumeroDeHabitaciones(struct Tfiltros *FiltrosDelUsuario);

int SeleccionaValoracion(struct Tfiltros *FiltrosDelUsuario);

También para mostrarlo luego por pantalla:

void mostrarApartamento(struct Tcaracteristica *pisosDisponibles, int indice, char ciudades[NUMCIUDADES][15]);

Queríamos destacar la función existeUsuario:

int existeUsuario(struct Tusuario usuarioValido, char username[], char password[]);

Esta función esta basada en la estructura Tusuario que sirve para hacer la reserva introduciendo un usuario y una contraseña ya definidas. el usuario y la contraseña son "admin" y "1234" respectivamente, basadas en la estructura anteriormente citada.

Algunas funciones tienen ficheros para poder escribir los datos de los filtros en un bloc de notas y así tenerlo todo ordenado. estas son las ultimas que se han implementado ya que es el retoque para que el programa quede perfectamente terminado.



  5.- EXPLICACIÓN FICHEROS

Los ficheros del programa los hemos metido en dos funciones para poder leer luego los filtros desde un archivo de escritura. las funciones con ficheros que hemos usado son:

void mostrarApartamentoEnFichero(struct Tcaracteristica *pisosDisponibles, int indice, char ciudades[NUMCIUDADES][15]);

void leerApartamentoDelFichero();

En ellas hemos creado un archivo de tipo file con el nombre y su puntero. usando la función fopen y comparándola en un if, se podía saber si el fichero se había abierto correctamente si cumplía o no cumplía la condición. 
	
        if (f == NULL) {
		printf("\n\nNo hay apartamentos alquilados por clientes\n\n\n\n");
		system("pause");
	}


A partir de ahí se imprimen los datos directamente en el archivo con la función fprintf y se recorrel archivo entero buscando el final con la función feof.

Para terminar, se utiliza la función fclose y asi cerrar el fichero definitivamente.