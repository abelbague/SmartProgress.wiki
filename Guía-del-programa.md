Al entrar, el programa nos da la **bienvenida** y nos pide que introduzcamos nuestro nombre para personalizar el proceso. El programa convierte todos los nombres a mayúsculas para evitar confusiones y los compara con los ya guardados anteriormente para saber si se trata de un nuevo usuario o de un usuario que ya ha usado antes el programa.

![](https://github.com/abelbague/SmartProgress/blob/master/wiki/guia/bienvenida.PNG)


El fin de esto es dar la posibilidad a los usuarios que usan el programa por primera vez de leer un pequeño **resumen** de las funcionalidades del programa, es decir, lo que puede ofrecer.

![](https://github.com/abelbague/SmartProgress/blob/master/wiki/guia/1vez.PNG)

Si se dice que si aparece en pantalla el siguiente texto introductivo:

![](https://github.com/abelbague/SmartProgress/blob/master/wiki/guia/resumen.PNG)



Ahora pasamos al **Menú principal** donde tenemos las siguientes opciones: 1. Entrenamientos y rutinas, 2. Calcular el IMC y 3. Salir del programa.

![](https://github.com/abelbague/SmartProgress/blob/master/wiki/guia/enquepodemos.PNG)

**1. Entrenamientos y rutinas** en esta opción nos pedirá nuevamente que escojamos entre entrenar o volver atras.

![](https://github.com/abelbague/SmartProgress/blob/master/wiki/guia/entrenamiento.PNG)

Si elegimos **entrenar** nos imprime en pantalla las rutinas que hay disponibles en ese momento (por ahora solo hay cuatro aunque se podrían añadir manualmente más) y nos pide que introduzcamos el nombre de la que queramos, basta con teclear una parte del nombre, por ejemplo si escribo "abdom" el programa sabrá que te refieres a "abdominales" (gracias a la función strncmp() que compara con el mismo numero de caracteres que metamos por teclado) y lo mostrara en pantalla:

![](https://github.com/abelbague/SmartProgress/blob/master/wiki/guia/rutinasdisp.PNG)

Si la rutina que queremos hacer no existe el programa nos imprime en pantalla el siguiente mensaje y nos manda el **menú principal**:

![](https://github.com/abelbague/SmartProgress/blob/master/wiki/guia/noexiste.PNG)

En caso contrario se mostrará en pantalla el nombre de la rutina seleccionada y se nos pedirá los segundos que queremos tener de descanso entre las series:

![](https://github.com/abelbague/SmartProgress/blob/master/wiki/guia/abs.PNG)

Después da comienzo el entrenamiento y por pantalla se nos muestra información muy útil como el numero de repeticiones a hacer, la serie en la que nos encontramos, el numero del ejercicio y el nombre. Aqui vemos como tambien el programa nos da la posibilidad de salir al **menú principal** pulsando la tecla 2:

![](https://github.com/abelbague/SmartProgress/blob/master/wiki/guia/serie1.PNG)

Si elegimos continuar en el entrenamiento y avanzar a la siguiente serie nos encontramos en pantalla el tiempo que debemos descansar (elegido antes por el propio usuario) y también nos preguntará el numero de repeticiones que hemos sido capaces de realizar con éxito en la serie que acaba de terminar. 

![](https://github.com/abelbague/SmartProgress/blob/master/wiki/guia/repes.PNG)

El proceso anterior serie por serie y ejercicio por ejercicio hasta terminar la ultima llegar al final de la rutina, donde se nos imprime en pantalla una tabla con los resultados de la misma (la repeticiones que el usuario ha hecho en cada serie). Estos resultados se guardan tal cual en un file aunque por el momento esta función correctamente:

![](https://github.com/abelbague/SmartProgress/blob/master/wiki/guia/resultados.PNG)

Al continuar volveremos al **menú principal** nuevamente.

**2. Calcular mi IMC**: esta opción nos pide que tecleemos nuestro peso (kg) y nuestra altura (metros) y nos devuelve nuestro IMC a la vez que interpreta ese resultado:

![](https://github.com/abelbague/SmartProgress/blob/master/wiki/guia/imc1.PNG)

![](https://github.com/abelbague/SmartProgress/blob/master/wiki/guia/imc2.PNG)

**3. Salir**: el programa se despide del usuario y termina:

![](https://github.com/abelbague/SmartProgress/blob/master/wiki/guia/final.PNG)