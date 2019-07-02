El codigo del programa esta compuesto por dos archivos .c y uno .h que son codigo.c, libreria.c y libreria.h respectivamente.

![](https://github.com/abelbague/SmartProgress/blob/master/wiki/Captura.PNG?raw=true)

## "libreria.h"

En este archivo se usa el #define para introducir una serie de parametros (nº de rutinas, nº de ejercicios, etc) que hacen al codigo flexible. Por ejemplo, si modificamos el valor de NUM_RUT a 5 el programa se adapta perfectamente sin necesidad de hacer ningun otro cambio en este.

![](https://github.com/abelbague/SmartProgress/blob/master/wiki/libreria_h.PNG)

Tambien definimos aqui las estructuras y los prototipos de las funciones. En cuanto a estructuras, cada rutina (hay 4 predefinidas con NUM_RUT) tiene nombre y consta de un numero de ejercicios (NUM_EJ) que a su vez tienen nombre propio y un numero de series (NUM_SETS), cada una con un numero de repeticiones.

## "libreria.c"



En cuanto a funciones:

**1. pedirDatos** se encarga de pedir al usuario dos variables tipo float* que son peso y altitud y guarda su posicion de memoria.

![](https://github.com/abelbague/SmartProgress/blob/master/wiki/pedirdatos.PNG)

**2. calculoIMC** recibe las posiciones de memoria de la funcion pedirDatos y devuelve el IMC.

![](https://github.com/abelbague/SmartProgress/blob/master/wiki/calculoimc.PNG)

**3. tablaIMC** recibe el valor de IMC y lo compara con valores predefinidos para dar una valoracion al usuario.

![](https://github.com/abelbague/SmartProgress/blob/master/wiki/tablaimc.PNG)

**4. rellenarStruct** almacena el contenido de los files Rutinas.txt, Ejercicios.txt y Repeticiones.txt en vectores de estructuras para que luego sean usados en el transcurso del programa.

![](https://github.com/abelbague/SmartProgress/blob/master/wiki/rellenarstruct.PNG)

**5. archivoUsuario** una vez el usuario ha completado el entrenamiento esta funcion recibe un vector de estructuras que contiene los resultados y los almacena en un file cuya ruta sigue este modelo: "Files/Progreso_usuarios/NOMBRE_USUARIOnombre_rutina.txt". Esto permite al usuario guardar los resultados del ultimo entrenamiento de cada una de las rutinas y se actualiza cada vez que se repite la misma rutina.

![](https://github.com/abelbague/SmartProgress/blob/master/wiki/archivousuario.PNG)

**6. verificarUsuario** recibe el nombre del usuario que acaba de entrar al programa y determina si coincide con alguno de los ya registrados. Esto solo sirve para dar la opcion a los nuevos de leer un breve resumen del programa.

![](https://github.com/abelbague/SmartProgress/blob/master/wiki/verificar.PNG)

## "codigo.c"

En la funcion main() encontramos definidos punteros tipo file que abren los .txt donde estan guardadas las rutinas y tambien hay definidas variables auxiliares de la interfaz entre otras cosas.

![](https://github.com/abelbague/SmartProgress/blob/master/wiki/main.PNG)

El programa se encuentra estructurado de la siguiente forma:

**1. Un do while()** que permite al usuario volver al menu de inicio una y otra vez hasta que se desee salir.

**2. Un primer switch()** que te da a elegir entre acceder al area de entrenamientos (case 1), calcular tu IMC (case 2) o salir del programa (case 3).

![](https://github.com/abelbague/SmartProgress/blob/master/wiki/switch1.PNG)

* case 1: Un segundo switch() te da la opcion de entrenar (case 1) o volver atras (case 2). Si eliges entrenar el programa muestra en pantalla las rutinas que hay disponibles. Esta parte se detalla mas en el siguiente apartado llamado "Guia del programa". Una vez acabada la rutina te muestra en pantalla una tabla con los resultados. Estando dentro del entrenamiento puedes salir en cualquier momento siguiendo las indicaciones en pantalla gracias a un getch() y un if().

![](https://github.com/abelbague/SmartProgress/blob/master/wiki/switch_case1.PNG)

* case 2: mediante las funciones pedirDatos, calculoIMC y tablaIMC puedes conocer tu Indice de Masa Corporal.

![](https://github.com/abelbague/SmartProgress/blob/master/wiki/switch_case2.PNG)
