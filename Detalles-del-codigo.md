El codigo del programa esta compuesto por dos archivos .c y uno .h que son codigo.c, libreria.c y libreria.h respectivamente.

## "libreria.h"



En este archivo se usa el #define para introducir una serie de parametros (nº de rutinas, nº de ejercicios, etc) que hacen al codigo flexible. Por ejemplo, si modificamos el valor de NUM_RUT a 5 el programa se adapta perfectamente sin necesidad de hacer ningun otro cambio en este.

Tambien definimos aqui las estructuras y los prototipos de las funciones. En cuanto a estructuras, cada rutina (hay 4 predefinidas con NUM_RUT) tiene nombre y consta de un numero de ejercicios (NUM_EJ) que a su vez tienen nombre propio y un numero de series (NUM_SETS), cada una con un numero de repeticiones.

En cuanto a funciones:

**1. pedirDatos** se encarga de pedir al usuario dos variables tipo float* que son peso y altitud y guarda su posicion de memoria.

**2. calculoIMC** recibe los valores de pedirDatos y devuelve el IMC.

**3. tablaIMC** compara el valor de IMC con valores predefinidos para dar una valoracion al usuario.

**4. rellenarStruct** almacena el contenido de los files Rutinas.txt, Ejercicios.txt y Repeticiones.txt en vectores de estructuras para que luego sean usados en el transcurso del programa.

**5. archivoUsuario** una vez el usuario ha completado el entrenamiento esta funcion recibe un vector de estructuras que contiene los resultados y los almacena en un file cuya ruta sigue este modelo: "Files/Progreso_usuarios/NOMBRE_USUARIOnombre_rutina.txt". Esto permite al usuario guardar los resultados del ultimo entrenamiento de cada una de las rutinas y se actualiza cada vez que se repite la misma rutina.

**6. verificarUsuario** recibe el nombre del usuario que acaba de entrar al programa y determina si coincide con alguno de los ya registrados. Esto solo sirve para dar la opcion a los nuevos de leer un breve resumen del programa.

## "codigo.c"

El programa se encuentra estructurado de la siguiente forma:

**1. Un do while()** que permite al usuario volver al menu de inicio una y otra vez hasta que se desee salir.
**2. Un primer switch()** que te da a elegir entre acceder al area de entrenamientos, calcular tu IMC o salir del programa.
\thola