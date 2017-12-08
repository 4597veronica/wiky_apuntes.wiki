## Definiciones:

**Variable:** Es un cajón vacío que le ponemos una pegatina fuera y un objeto dentro.

edad=16

edat=>Pegatina

16=>Objeto que está dentro del cajón.

Hay dos tipos de variables; numericas y alfanumericas.

**imput:** Para que lea lo que le introducimos por el teclado solo números

**raw_imput:** Para que lea lo que le introducimos por el teclado solo letras.

**print:** Para que muestre

**#:** Precede a los comentarios, estos normalmente no hacen nada y son meras aclaraciones.
Símbolos

**=** Para asignar las variables

**==** Para hacer una comparación.

**2 ** 3** Elevar un número

**%**Conseguir el resto de una división



### Pasos para programar:
1. Pensar lo que necesitamos

2. Hacer un borrador con lo que queremos

3. Hacer un pseudocodigo 

4. Traducimos el lenguaje; lo escribimos de la forma que lo requiere el idioma.

5. Pasamos el escrito al papel

6. Probamos que hace todo lo que queremos.

7. Solucionamos y probamos todo hasta que funcione correctamente.

### Recomendaciones
1. Al empezar las condiciones siempre ponemos los dos puntos.

2. Si necesitamos comillas o paréntesis abrirlos y cerrarlos a la vez.

3. Para probar un codigo, probar los extremos de fuera y de dentro y los centrales, además de los negativos.

4. El Hard core o números como valor en las condiciones está prohibido. Se debe poner en una variable.  

5. En los grandes códigos, muchas veces se utilizan B.D. En ellas suele haber variables o funciones que se usan en varios códigos de python.

6. Obligatorio poner comentarios al inicio del programa en las condiciones y los bucles y si hay alguna variable extraña o diferente.

7. Poner las variables claras.


### Códigos python:
El python se hace mediante condiciones.

La condición (o expresión booleana) comienza por if. (si)

Los bucles empiezan por while (Mientras, se utiliza en un bucle) o for.

Después tenemos que introducir el texto que queremos que se cumpla.

Para indicar que la condición se ha acabado ponemos **:**

Por último la reacción escrita si se cumple.

Si no se cumple, podemos mostrar una reacción, no hacer nada o poner otra condición.

La condición empieza en el primer carácter de la línea y termina cuando vuelve al primer carácter de líneas de abajo. Excepto si hay un else. Para introducir más condiciones o acción/respuesta tenemos que poner 4 espacios o un tabulador.

#### EJEMPLOS:
    # coding: utf-8 Comentario que sirve para poder leer: ¿,acentos, ¡, ñ,ç

    edad=input("Indique su edad ") introducir una edad para que entre en la condición

    if edad >=15 and edad <=17 or edad = =14:  Condición Una edad entre 15i17 incluidos o 14 los : son OBLIGATORIOS

	    print "Puedes pasar a la sesión de tarde" Respuesta. Muestra lo escrito entre comillas, se debe poner print.

	    print "de 18:00 a 20:00" Respuesta. Muestra lo escrito entre comillas, se debe poner print.

    else: Parte importante de la condición. Si queremos que haga algo, si esta no se cumple Los : son OBLIGATORIOS

	    print "¡No puedes pasar!" Respuesta de lo que queremos que haga si no se cumple la condición

Esta condición pide: Si la edad introducida es entre 15 y 17 años o 14 años muestra por pantalla: puedes pasar a la sesión de tarde; de 18:00 a 20:00. Si la condición no se cumple mostrará: No puedes pasar.
Las acciones que pertenezcan a una condición/bucle/for/etc deben de estar tabuladas debidamente dentro de  condición/bucle/for/etc a la que pertenezcan.

    # coding: utf-8 #Este comentario sirve para escribir caracteres especiales.

    edad=input("Indique su edad ") #Introduce una edad

        if edad >=18 and edad <=23: #Entre 18 y 23 incluidos

           print "Puedes pasar"
           print "Te pertenece la sesión de jóvenes"

        else: #Si no se cumple
        if edad <18: # Si es menor de 18.
            print "Menores, no"
        else: #Si además este no se cumple
            if edad >23: # Si es mayor que 23
                print "Solo entre 18 y 23"

Esta condición dice: Si la edad introducida es entre 18 y 23 incluidos muestra; Puedes pasar; Te pertenece la sesión de jóvenes. Si no se cumple y su edad es menor que 18 muestra; Menores de 18. Si es mayor de 23 muestra; Solo entre 18 y 23.

    year=2010
    while year <= 2016: #Mientras sea menor o igual que 2016
        print "Informe 12 meses", str(year) #muestra; str coge la variable
        year = year + 1 # Suma a la variable de arriba (srt) y suma 1, después repite.
    else:
	while year <=2020:
    	    print "Informe 356 días", str(year)
    	    year = year + 1

Esta condición dice: Si el año antes introducido es menor o igual a 2016 muestra “Informe 12 meses”. Después de esta acción coje esta variable, sumale 1 y repite. Si esta no se cumple y es un año menor o igual que 2020 muestra “Informe 365 días”, acto seguido suma 1 y repite la acción. Este bucle acabaría en el momento en que el año sería mayor que 2016.

    # coding: utf-8
    numero = input("Introduce un numero ")
    #inicializacón definir y poner valor
    while not  ( salir == "s"):#conclusión salida
	#introduce una acción
	if ( 1 = 1):#conclusión salida
    	salir == "s"
	numero = input ("Introduce un numero ")
    #tratamiento final opcional

    texto = raw_input("Introduce una letra ")
    #inicialización definir y poner valor
    while not  ( salir == "s"):#conclusión salida
	#introduce la acción
	if ( 1 = 1):#conclusión salida
    	salir == "s"
	texto = raw_input ("Introduce una letra ")
    #tratamiento final obcional
    #modulo Te muestra si es par o impar.
    num = input("Introduce un numero ")
    if num %2==0 :
        print "El numero" , num , "es par"
    else :
        print "El numero" , num , "es imp



### Módulos
Cuando programamos, a veces necesitamos hacer que un código se repita cada cierto tiempo o que solo  se hagan los pares. Para esto utilizamos el módulo %. Con el podemos sacar el resto de una división. 

 Ejemplo: 

    if numero%10==0:
	print “es múltiplo de diez” 

Cuando dividimos un numero por dos y el resto es 0, significa que este número es par o múltiplo de dos. De la misma manera ocurre si lo dividimos por cualquier otro número. 

    if numero%13==0:
	print “es múltiplo de trece”

Como todo en programación hay muchas formas de hacerlo

    if numero%10==3:
	print “es múltiplo de trece”

    if numero%2==0:
	print “Es un número par”

    Para comprobar si el número es par.
    if numero%2==1:
	print “Es un número impar”

Para comprobar si el número es impar.

### Condiciones dobles:

Cuando programamos, podemos necesitar que se cumplan varias condiciones para que una acción se realice. Esto lo podemos hacer de varias, maneras.

    if numero%2==1 and numero=>0:
	print “Es un número impar positivo”
    if numero%2==1:
	if numero=>0:
		print “Es un número impar positivo”

También es posible que la acción se ejecute cuando una de las condiciones se cumple. Estas son dos maneras de hacerlo.

    if numero%2==1:
	print “Es un número impar”
    if numero=<0:
	print “Es un número positivo”
    if numero%2==1 or numero=<0:
	print “Es un número impar”
	print “Es un número positivo”

### Asignaciones:

Los intercambios de variables son muy comunes en la informática. Cuando necesitamos hacerlas, tenemos que usar una variable más como variable temporal. 

**Asignación:** Cuando asignamos (variable1=variable2), estamos indicando que la variable que escribimos primero (a la izquierda o antes del igual) debe de cambiarse (tenga el valor que tenga) por la variable que escribimos después (a la derecha o tras el igual).

Ejemplos:

    mano_derecha=movil
    mano_izquierda=bocata
    temporal=0

    temporal=mano_derecha
    mano_derecha=mano_izquierda
    mano_izquierda=temporal

### Bucles
Los bucles los usamos cuando la acción debe de repetirse un número indeterminado de veces. Nunca deben de ser infinitos y deben de tener una condición de salida. Muchas veces, los más básicos, pueden ocupar toda la página.

Para hacer un bucle, necesitamos:

1. Una condición de salida
2. Una condición de entrada
3. La acción que debe repetirse.
4. Un contador (opcional)

Plantilla para bucles:
    sortir=False

    while sortir==False:
 
	print “Hola”

	tecla=raw_input(“Introduce una tecla”)

	if tecla==”x” or tecla==”X”:

		sortir=True

Nota Con los bucles anidados, si no queremos que salga de los dos a la vez, tenemos que poner la variable de sortir diferente. 

Nota Los incrementos de variables se hacen al final del bucle. 



### Funciones:
Una función es un trozo de código que devuelve un valor y al cual lo identificamos una etiqueta.
Las funciones sirven para poder ver el código más claro.

Si tenemos que repetir el mismo código más de una vez, con las funciones solo tenemos que poner la etiqueta correspondiente.

Visualmente, la función se diferencia de la variable porque tras ella hay paréntesis.

Una función debe de estar definida antes de que la llamamos. 

Siempre llamamos a una función que está más arriba. 

Al agrupar una parte de un código en una función, esta la colocamos encima del código principal o en su defecto encima de la parte a la que pertenece.

Con las funciones, si hacemos un bucle, este debe ocupar como máximo una página. 

Cuando un código se hace más extenso que una página lo agrupamos y formaremos las funciones.
 
Acabaremos de agrupar cuando el código lo pueda leer en una sola página.

Las variables que utilizamos, para hacer el código más visual, las declaremos todas arriba
Es recomendable separar visualmente los niveles de las funciones. 

El código de las funciones se puede reconocer porque en ellos hay un return.

### Parámetros.
Hay tres tipos de funciones: entrada, salida, entrada y salida.

Algunas funciones están predefinidas y solo hay que importarlas y/o instalarlas. Un ejemplo son estas, crean listas.

    range(50) 
Va del 0 al número que le digas, menos 1. En este caso de 0 a 49

    xrange(50) 
Si te equivocas con un valor pone el 0 por defecto. Va del 0 al número que le digas, menos 1. En este caso de 0 a 49 (va algo más rápido que el range)

    my_range(1,2,1)
Va del numero que tu le digas al que le indiques con el incremento que quieras. Es el más lento pero el más fácil de usar.

    time stant (te hace una captura de la hora actual).

 Se inicia con: 
    start=time.clock
 Se para con: 
    stop=time.colck
 Para ver la diferencia entre el inicio y el final: final=stop-start




### For

El for es bucle en el que sabemos cual es el inicio y cual es el final.

Ejemplos:

    for i in my_range(0,6,1):
	print i

Por defecto en python. cuando hacemos un print nos hace un intro (salto de línea), al final de este. Si en un for, necesitamos escribir, las diferentes vueltas en la misma línea, tenemos que poner: print “hala” , Para hacer un salto de línea después del for (o de un bucle) ponemos print “ “ 

### Listas
Una lista es una variable, donde podemos añadir diferentes elementos. Esta puede crearse vacía o llena. Además podemos añadir más elementos, modificarlos o borrarlos.

**Creamos una lista:**

    dias_semana = [ ]
    Esta lista, la creamos vacía
    dias_semana = [ lunes,martes,miercoles]
    Esta lista la creamos con elementos

**Introducimos un elemento**

    dias_semana.append(lunes)

    Este elemento se introduce al final podemos introducir un elemento como tal o el contenido de una variable.

**Borramos un elemento**

    dias_semana.remove(lunes)

    Borra el primer elemento que encuentra en la lista. Después, si hay alguno más no hará nada.


**Insertamos un elemento**

    dias_semana.insert(3,lunes)

Si tenemos que introducir un elemento, y este no puede, o no queremos que esté al final de la lista, utilizamos insert. Funciona igual que append, pero le añadimos un número antes. Las listas empiezan en 0. 

**Mostrar la lista**

    print dias_semana()

Esto te lo muestra con parentesis y comillas
Si no queremos que salga, utilizamos un for.

    for dia in dias_semana:
        print dia ,

**Borrar más de un elemento igual.**

    for dia in dias_semana:
        if dia==lunes:
            dias_semana.remove(lunes)
        else:
            print lunes , "no existe en la lista"

De esta manera podemos borrar todos los lunes que tenga la lista. Si no ponemos el if, en los elementos que no sean lunes el programa peta.



### Walk

Walk es una función que recorre los directorios del Sistema Operativo y devuelve tres listas.

**root:** la ruta de archivos y directorios

**dirs:** los directorios

**files:** los archivos

Su modo de funcionar es semejante al del comando tree.

Los tres elementos son obligatorios ponerlos. Aun así podemos hacer que nos muestre solo uno de los elementos.
Esta función nos separa los tres elementos para un uso futuro.

    for root , dirs, files in os walk (path_to_explore):
        for name in files:
            print name


### Permisos python

Para cambiar los permisos desde python, no podemos usar el chmod de linux.Resum de funcions per arxius i directoris en python
 
Ver permisos

    permissions = stat.S_IMODE ( os.stat (name_path).st_mode )
    print oct(permissions)

Modificar permisos

    os.chmod(name_path,0770)

Ver la medida en B

    print os.stat(name_path).st_size
    print os.path.getsize(name_path)
 
Ver fecha (creación, última modificación)

    import os.path, time

Fecha último accéso

    print time.ctime(os.path.getatime(ruta_completa))
 
Fecha última modificació

    print time.ctime(os.path.getmtime(ruta_completa))
 
 
