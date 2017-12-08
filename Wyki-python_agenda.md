## Tareas
#### En esta wiky, explico que he utilizado para hacer la agenda. Lo siguiente es una explicación de las partes más "complicadas" de las tareas.

**import locale.** Para abrir, leer, y escribir en un archivo importamos

 **archivo = open('agenda.txt' , 'r')** Para abrir un archivo en la misma carpeta

**archivo = open('agenda.txt' , 'a')** Para añadir lineas al final con una a.

**archivo = open('agenda.txt' , 'w')** Para escribir de cero lo hacemos con una w.

**horario=archivo.read()** Para leer el archivo

**print horario** Lo mostramos por pantalla

**cadena1= raw_input("¿Que desea introducir?")** Preguntamos que queremos escribir

**archivo.write( cadena1 )** Funcion para escribir

**print(cadena1)** Muestra cadena, que has introducido

Esta parte sirve para escribir en medio del arcvhivo, pero tienes que saber extactamanete donde y ponerlo.

**archivo.seek(0)** Mueve puntero al quinto byte
  
**cadena1 = archivo.read(20)** Lee los siguientes 5 bytes (letras)

**print(archivo.tell())** Muestra posición del puntero 

**archivo.close** Cerramos el archivo, para no ocupar memoria
	


