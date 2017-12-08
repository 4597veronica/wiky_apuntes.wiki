### Variables
Para pasar por parámetros una variable, tenemos que ponerlo seguido del nombre del script. 
Para introducir una variable y que el programa lo lea utilizamos read
La primera variable es $0, que se refiere al nombre del script.
La segunda $1 se refiere al primer parámetro introducido

    $# Te muestra el número TOTAL de argumentos
    $* Te muestra una lista de los argumentos
    $@ Te muestra una lista de los argumentos
    “${#cadena1}” Para ver la longitud de una cadena

Si queremos introducir un comando en una variable lo indicamos así directorio=`pwd`

***
### If
Una comparación con if es:  if [ “$INICIO” -eq 5 ] 
Hay que respetar los espacios, ya que de otra manera nos dará error.

    read OBCION
    if [ “$OBCION” -eq 5 ]; then
        exit 1
    fi

    if [ “$OBCION” -eq 5 ]
    then
        exit1
    fi

***
### Case
Case sirve para escoger una lista de opciones
    case $opcion in
    1)
         echo “Has escogido  la primera opción” $1
    ;;
    2)  
        echo “Has escogido  la segunda opción” $2
    ;;
    *) 
        echo “Escoge una opción”
    ;;
    esac

Si utilizo un case solo tengo que poner $ y el número de la variable.
Si utilizo un if utilizamos comillas dobles.
Un problema que tenemos con el case, es que solo lee la primera opción/parámetro que le introducimos. Para solucionarlo utilizamos el while con geottops. Esta opción se puede utilizar para hacer comandos.

    while geottops “htc:” opcion; do 
        case $opcion in
        h)
            hecho “Opción h”
        ;;
        c)
            hecho “Opción c”
        ;;
        t)
            hecho “Opción t”
        ;;
        esac

Nota Las letras htc se pueden cambiar

***
### While
Un bucle con while es while[ numero1 -le numero1 ]; do
    while [ -n $palabra ]; do
        echo $palabra
        read palabra
    done

    while [ -n $palabra ]
    do
        echo $palabra
        read palabra
    done

***
### Comparación y operaciones

    Operación            bash         Significado

    >=                   -ge          greater or equal

    =                    -eq          equal

    <=                   -le          lower or equal

    !=                   -ne          non equal

    <                    -lt          lower

    >                    -gt          greater 

    and                   &&          esto Y esto

    or                    ||          esto O esto


sumar total=$((variable1+variable2))

restar total=$((variable1-variable2))

multiplicar total=$((variable1*variable2))

dividir total=$((variable1/variable2))

resto total=$((variable1%variable2))

***
### Listas bash
Crear la lista: valores=(“primer” “segon” “tercer”)

Muestro la lista echo “${valores[*]}”

Modificó la lista valores[0]=”algo”

Cuento las posiciones de la lista echo“${#valores[*]}”

Añado valores al final valores[${#valores[*]}]=“algo” solo funciona si la lista está bien hecha.

Hacer una lista de posiciones echo “${!valores[*]}”

Nota Si tenemos una lista de tres elementos y en vez de poner el cuarto elemento seguido, lo ponemos en la quinta posición directamente, saltandonos la cuarta posición. Se colocará igualmente, dando por vacía la cuarta posición (hasta que añadamos algo). En este caso al no tener bien hecha la lista la fórmula para añadir valores al final no funcionará. 

***
### Colores en el bash
Podemos hacer que los echos aparezcan con colores.
echo -e \e[código color   Lo que debe aparecer en terminal  \e[0m

Ejemplo

    echo " /¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨\ "
    echo -e " :\e[0;31m CONVERSION DE BITS A BYTES \e[om:"
    echo " \                            / "
    echo "  ¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨  "


