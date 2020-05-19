**Objetivos iniciales** 

Desde la página web, se podrá hacer la reserva on-line, ya que tenemos catálogo de vehículos que se dispone. Asimismo, introduciendo los datos del cliente (DNI, teléfono de contacto…), la marca del vehículo y el día de recogida, podrá hacerse la reserva, así como cancelarla de la misma manera. Por último se podrá salir y cerrar sesión.

**Objetivos resultantes** 

En la página web, entramos directamente al menú donde, además del banner, nos muestra las diferentes opciones para poder interactuar con ello. Entre esas opciones nos encontramos con el registro, el inicio de sesión, el catálogo (con gran variedad de vehículos), las reservas realizadas por el usuario, un breve anticipo de quién es nuestra empresa y salir del programa. 

**Funcionalidades implementadas**

MENÚ> Primera pantalla al ejecutar el programa.

CATÁLOGO> Dependiendo de tus gustos personales, damos las mejores y más variadas opciones para que el usuario quede satisfecho.

**Funciones implementadas**

Nuestro programa consta de 5 funciones.

En primer lugar, la función _banner_, que genera el dibujo de nuestra compañía.

La siguiente, la función _espacios_ que se utiliza en la hora del registro para cambiar los espacios introducidos en nombre y apellidos y población, por el carácter "_" con el objetivo de facilitar el uso de ficheros.

A continuación, tenemos una tercera llamada _reservas_, que utilizando la estructura de coches en la que se dispone del stock y el número de reservas vigentes con su comprador correspondiente. Esta función selecciona el coche elegido por el usuario (el cual se encuentra en el fichero de stock) lo hace pasar al fichero de reservas junto con el nombre del usuario que ha hecho dicha reserva. Además en futuras entradas al programa podrán verse las propias reservas realizadas.

La función de _correovalido_, devuelve el número de caracteres iguales (elegidos) que hay en una cadena. Se utiliza para comprobar los requisitos impuestos para el registro. 

La última, _contravalida_, es básicamente igual que la anterior, pero detecta los caracteres en un intervalo para que la contraseña introducida por el usuario cumpla los requisitos impuestos (una mayúscula, un número y estar compuesta por más de 5 caracteres).


