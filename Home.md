Welcome to the hello-world wiki!

# Scanner notes

import java.util.Scanner es para importar la utileria o paquete
Scanner sc = new Scanner(system.in); es para crear el objeto de la clase scanner asociado al dispositivo de entrada.

Para leer usamos el metodo nextXxx, xxx indica en tipo por ejemplo nextInt() para leer un entero
nextDouble() para un double.

Ejemplo de lectura por teclado de un número entero:
int n;
System.out.print("Introduzca un número entero: ");
n = sc.nextInt();

Funcionamiento la clase Java Scanner.
De forma resumida podemos decir que cuando se introducen caracteres por teclado, el objeto Scanner toma toda la cadena introducida y la divide en elementos llamados tokens.
El carácter predeterminado que sirve de separador de tokens es el espacio en blanco.
Por ejemplo, si introducimos:
Esto es un ejemplo, lectura de datos.
Scanner divide la cadena en los siguientes tokens:
Esto
es
un
ejemplo,
lectura
de
datos.

METODO

DESCRIPCIÓN
	nextXxx()
	Devuelve el siguiente token como un tipo básico. Xxx es el tipo. Por ejemplo, nextInt() para leer un entero, nextDouble para leer un double, etc.

	next()
	Devuelve el siguiente token como un String.

	nextLine()
	Devuelve la línea entera como un String. Elimina el final \n del buffer

	hasNext()
	Devuelve un boolean. Indica si existe o no un siguiente token para leer.

	hasNextXxx()
	Devuelve un boolean. Indica si existe o no un siguiente token del tipo especificado en Xxx, por ejemplo hasNextDouble()

	useDelimiter(String)
	Establece un nuevo delimitador de token.
	
	e debe limpiar el buffer de entrada si se van a leer datos de tipo carácter a continuación de la lectura de datos numéricos.

	La forma más sencilla de limpiar el buffer de entrada en Java es ejecutar la instrucción:

	sc.nextLine();
