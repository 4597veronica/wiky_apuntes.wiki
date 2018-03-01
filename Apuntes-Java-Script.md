
**Inicializar el script** <script type="text/javascript"> 

**Finalizar el script** </script>

**Inicializar una variable y pedirla por pantalla** lado = prompt("Por favor, ingrese la medida de un lado del cuadrado:") 

**Mostrar una frase o variable por pantalla** document.write("El perímetro es ")

**Mostrar una variable multiplicada por un número** document.write(lado*4)

**Cambiar de línea** document.write(' < br > ')

**Sumar variables** document.write(parseInt(primero)+parseInt(segundo))

**Multiplicar variables** document.write(parseInt(tercero)*parseInt(cuarto))

**Hacer el promedio de los números.** promedio = (parseInt(primero)+parseInt(segundo)+parseInt(tercero))/3 
    if (promedio>=7) {
        document.write("Tienes un promedio por encima de 7.")} 
    Si el promedio es mayor que 7  muestra...


    if (primero==segundo) {
        document.write("Las dos claves son iguales.")}
    Si las variables son iguales muestra...
    Cuando hacemos un if, antes de hacer el else, hay que cerrar la etiqueta del if.

**Operadores**
En las condiciones podemos utilizar estos operadores

    Operador             Descripción                           Ejemplo de uso

      =       Asigna el valor del operador de la derecha             t=r
              al de la izquierda

     +=       Asigna la suma de los operadores de la derecha         t +=r
              al de la izquierda     
           
     -=       Asigna la resta de los operadores de la derecha       t -=r
              al de la izquierda

     *=       Asigna la multiplicación de los operadores de         t *=r
              la derecha al de la izquierda 
         
     /=       Asigna el cociente de los operadores de la            t /=r
              derecha al de la izquierda 

     %=       Asigna el residuo de los operadores de  la            t %=r
              derecha al de la izquierda   
               
      +       Suma el valor de dos operadores                        t+r

      -       Resta el valor de dos operadores                       t-b  
   
      *       Multiplica el valor de dos operadores                  a*b

      /       Divide el valor de dos operadores                      a/b

      %       Calcula el resto de la división de dos operadores      a%b

      -       Cambia el signo del operador de su derecha           - preu  

      ++      Suma uno a un operador (derecha o izquierda)         a++; ++b

      --      Resta uno a un operador (derecha o izquierda)        a--; --b
   
      &&      Operador lógico, retorna True si los                   a&&b
              dos son cierto

      ||      Operador lógico, retorna True si uno de los            a||b
              dos son cierto

      !       Operador lógico, retorna True si los                    !a
              dos son falsos

      ==      Devuelve True si los dos son ciertos                   a == b

      !=      Devuelve True si los dos son falsos                    a != b

       >      Devuelve True si el de la izquierda es más grande      a > b
              que el de la derecha
              
       >      Devuelve True si el de la derecha es más grande         a < b
              que el de la izquierda     
          
       =>     Devuelve True si el de la izquierda es más grande       a > b
              que el de la derecha
              
       =<     Devuelve True si el de la derecha es más grande         a < b
              que el de la izquierda               
   
   **Ejemplos**

 Si el primero es mayor= sumar y restar. En caso contrario= producto y división.

    if (primero > segundo) {document.write("La suma de ambos números es: ")
        suma = (parseInt(primero)+parseInt(segundo))
        document.write(suma) document.write('<br>')							
        document.write("La resta de ambos números es: ")	
        resta = (parseInt(primero)-parseInt(segundo))
        document.write(resta)}
    else {document.write("La multiplicación de ambos números es: ")
        producto = (parseInt(primero)*parseInt(segundo))
        document.write(producto) document.write('<br>')					
        document.write("La división de ambos números es: ")	
        division = (parseInt(primero)/parseInt(segundo))
        document.write(division)}


   
 
