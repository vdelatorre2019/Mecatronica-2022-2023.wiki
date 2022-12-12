Welcome to the Mecatronica-2022-2023 wiki!

# Encabezado nivel 1 de mi wiki

Ahora vamos a practicar con ficheros en Markdown añadiendo simplemente al final del fichero la extensión .md.
y que a su vez se pueden exportar en pdf:

[test.md](https://github.com/vdelatorre2019/Mecatronica-2022-2023/raw/main/test.md)

[test.pdf](https://github.com/vdelatorre2019/Mecatronica-2022-2023/files/9709588/test.pdf)


Esto es una prueba

**Este texto está en negrita**

![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/raw/main/Logo-urjc.png)

## Encabezado nivel 2

# Mi CV
En primer lugar mencionaré la formación y los títulos que tengo a día de hoy:

1. El certificado de inglés First, el cual equivale a un B2.
2. ESO, bachillerato de ciencias(técnico).
3. En mi último año de carrera, ingeniería robótica software , en la cual he aprendido las bases 
sobre la programación en el ámbito de la róbotica.

Mis redes sociales para más información en este [enlace](https://www.instagram.com/victorresss_/).

# Mi bitácora

# Primer nivel de encabezado
## Segundo nivel de encabezado
### Tercer nivel de encabezado

#Texto

Estoy en la primera linea.
Sigo en la primera.

Con dos espacios de linea salto a otra linea.

#Crear una lista no ordenada con palabras en cursiva

* Colores favoritos:
  * *Azul*
  * Amarillo
  * *Verde*


#Crear una lista ordenada con palabras en negrita 

Colores favoritos:
  1. **Azul**
  2. Amarillo
  3. **Verde**

# Código en lenguaje c++

```c++
#include <iostream>

int main() {
    std::cout << "Hello World!";
    return 0;
}
```

# Código en lenguaje python

```python
# -- Ejemplo de código en python
a = 2
print("Programa en python")
print(f"La variable a vale {a}")
```

# Código en cualquier lenguaje 

```
#include <iostream>

int main() {
    std::cout << "Hello World!";
    return 0;
}
```

# Código en una linea

Esto es una ecuación en phython `x+y=5`.

# Enlaces 

## Enlaces externos

En wikipedia encontramos más información sobre [markdown](https://es.wikipedia.org/wiki/Markdown)

## Enlaces internos

Aquí hay información sobre [los enlaces](#Enlaces) en markdwon

# Imágenes

Ponerlas siempre primero en nuestro repositorio.

![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/raw/main/Logo-urjc.png)

O con la URL de la imagen directamente de Internet(copiar dirección de imagen).


![](https://www.regmurcia.com/servlet/integra.servlets.Imagenes?METHOD=VERIMAGEN_101949&nombre=Pato_de_granja_[Pato]_res_300.jpg)

# Citas de Newton:

> Todo cuerpo preserva su estado de reposo o movimiento uniforme y rectilíneo a no ser que sea obligado a cambiar su estado por fuerzas impresas sobre él.

# Tablas

|         | Col 1 | Col 2| Col 3| Col4 |
|---------|-------|------|------|------|
|  Fila 1 |   1   |   2  |   3  |  4   |
|  Fila 2 |   2   |   4  |   6  |  8   |
|  Fila 3 |   3   |   6  |   9  |  12  |

|          |  node.js  | Django | Flask | Electron |
|----------|-----------|--------|-------|----------|
| Lenguaje | Js        | Python | Python| js       |
| URL      | [link](https://nodejs.org/es/) | [link](https://www.djangoproject.com/)  | [Link](https://flask.palletsprojects.com/en/1.1.x/) | [Link](https://www.electronjs.org/) |
| Versión  |  14.15.5  | 3.1.6  | 1.1.2 | 11.2.3 |


# Diseño 2D

Podemos usar el formato SVG para la definición de gráficos 2D vectoriales.

Estos tipos de ficheros en SVG están en formato XML. En este ejemplo vemos como este código nos permite dibujar un círculo
azul:

```
<svg viewBox="0 0 20 20" xmlns="http://www.w3.org/2000/svg" >
    <title>Estructura basica del SVG</title>
    <style>
        .circle {fill: blue}
    </style>
    <circle class="circle" cx="5" cy="5" r="5" />
</svg>
``` 

![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L2-bis/example1.svg)
# Inkscape

Este programa de dibujo en 2D nos permite dibujar sobre todo dibujos artísticos en archivos con formato svg,
pero no es una herramienta específica de Dibujo técnico.

Si pulsamos en el icono de la esquina inferior izquierda y luego nos fijamos en la parte superior izquierda
podremos modifcar el tamaño de nuestra página:

![Captura de pantalla de 2022-10-04 20-34-51](https://user-images.githubusercontent.com/90764556/193898404-5fb50f33-7785-4c8e-b649-1006c3340e20.png)

Para practicar las diferentes técnicas de dibujo procederemos con los siguientes retos:

## Cabeza de un robot

Este dibujo lo haremos sin utilizar la técnica de calcado, por lo que las dimensiones no importan.

![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L2-bis/reto1.svg)

## Eslabón utilizando guías y ajustes a elementos

Este eslabón está compuesto por la unión de dos círculos y un rectángulo. En este ejercicio ha sido necesario utilizar tanto
guías verticales como horizontales para ser geométricamente perfecto.
![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L2-bis/reto2.svg)

## Eslabón con medidas

Este eslabón está dibujado con medidas exactas. Las flechas y las líneas auxiliares las he creado presionando primero 
el botón derecho sobre la línea dibujada, luego relleno y borde y en estilo de trazo podemos seleccionar en guiones y 
marcadores el patrón de las rayas auxiliares y el tipo de flecha respectivamente.
![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L2-bis/reto3.svg)

## Cadena cinemática
![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L2-bis/reto4.svg)

## Técnica de calcado / Imágenes

Con esta técnica podemos dibujar prácticamente cualquier cosa u objeto con su imagen original. También podemos pegar cualquier 
imagen que queramos simplemente arrastrándola hacia nuestra página de documento desde cualquier carpeta.

![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L2-bis/dise%C3%B1o_calcado.svg)

# Operaciones fundamentales con croquis

Los diseños 3D se pueden realizar a partir de dibujos 2D, que llamamos croquis 

## Reto 1: Moneda Corazón SVG

Para hacer esta moneda con un vaciado en forma de corazon, primero dibujamos un corazon y la base de la moneda en 2D con Inkscape 


![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-10-12%2018-06-27.png)




Cuadramos la base y el corazón para que tengan el mismo origen y lo importamos a FreeCad.

![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-10-12%2018-06-59.png)



Una vez importado aplicamos la operación de extrusión, como por ejemplo una extrusión normal, para tener altura en el eje z.

![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-10-12%2018-07-27.png)

Por último, utilizando la operación de diferencia hacemos el vaciado en forma de corazón.

![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-10-12%2018-07-58.png)

![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-10-12%2018-08-36.png)


## Reto 2: Cabeza de robot

Primero hacemos un boceto de la cabeza del robot utilizando el sketcher y activando la rejilla(grid).

![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-10-12%2019-03-29.png)


![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-10-12%2019-04-16.png)

Una vez tenemos el boceto dibujado, lo transformamos a 3D extruyendo desde Parts y dándole altura en el eje z y le damos color.

![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-10-12%2019-04-35.png)

![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-10-12%2019-09-38.png)

## Reto 3: Pieza de mecano

Para dibujar una pieza de mecano de 5 agujeros, dibujamos primero su propio croquis.

![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-10-12%2020-16-23.png)

Utilizando las restricciones de igualdad para que todos los taladros sean iguales y las restricciones de simetría para que las posiciones de los botones de la derecha sean las mismas que los de la izquierda y lo extruimos 3mm en dirección normal nos queda la pieza final:

![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-10-12%2020-25-04.png)
![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-10-12%2020-30-22.png)

## Reto 4: Soporte para móvil

Para dibujar un soporte para móvil, lo primero que hacemos es su respectivo croquis colocando el boceto
en el plano zy y lo extruimos 28 mm a lo largo del eje:

![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-10-16%2021-32-55.png)
![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-10-16%2021-33-35.png)
![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-10-16%2021-34-15.png)

## Reto 5: Ficha

Para constuir esta ficha en 3D, para jugar a juegos de mesa dibujamos su croquis en primer lugar sobre el 
plano zx y usamos una extrusión de revolución alrededor del eje z:

![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-10-16%2021-58-34.png)
![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-10-16%2021-59-32.png)

## Reto 6: Tope con tornillo y tuerca

Para diseñar este tope de eje con tornillo y alojamiento para tuerca, utilizamos el banco de prueba Part Design.
Definimos primero el croquis del cuerpo y lo extruimos.

![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-10-16%2022-17-46.png)
![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-10-16%2022-19-58.png)

Hacemos ahora el croquis del hueco del tornillo y su respectivo vaciado con la herramienta de agujero:
![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-10-17%2010-11-51.png)
![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-10-17%2010-13-44.png)

Ahora hacemos el vaciado del hueco de la tuerca con su croquis con la herramienta de vaciado:

![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-10-17%2010-31-37.png)
![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-10-17%2010-35-38.png)
![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-10-17%2010-35-49.png)
![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-10-17%2010-37-22.png)

# Diseño de una pinza simple pasiva

Para poder diseñar una pinza parecida a nuestra mano y llevarla a 3D, lo primero que hacemos es tomar fotos nuestra mano abierta y cerrada,
la importamos a 2D con Inkscape, y gracias a la técnica de calcado tenemos la forma de nuestra mano para poder trabajar sobre ella: 

![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-10-19%2020-44-56.png)
![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-10-19%2020-47-33.png)

Obtenemos los puntos principales: centro de rotación, extremos de los dedos y límites del dibujo en general y 
a partir de esos puntos hacemos un boceto de las piezas que formarán la pinza. Haz también un escalado para que el dibujo esté a tamaño real:

![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-10-19%2021-02-13.png)
![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-10-30%2018-17-07.png)
![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-10-30%2018-24-03.png)

Importamos las piezas (svg) en Freecad y las extruimos para darles volúmen. Finalmente, usando geometría constructiva creamos las piezas para tener el ensamblaje de la pinza real, que se pueda construir:

![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-10-30%2018-32-41.png)
![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-10-30%2018-58-57.png)
![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-10-30%2018-59-42.png)


# FPGAs

Una vez hemos comprobado que nuestra FPGA Alhambra II funciona correctamente y ha pasado todos los test de comprobación, nos 
instalamos las colecciones iceK, iceWires, iceIO, iceGates, iceMux, iceCoders, iceFF y Jedi:

![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-11-07%2023-05-04.png)


Abrimos ahora el circuito del ejemplo 1 de la colección por defecto para encender un led y activamos la opción para ver los recursos que consume nuestra FPGA en la parte inferior una vez cargado un circuito. Para poder ejecutar un programa primero hay que darle a sintetizar y luego a cargar en 
la parte inferior derecha:

![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-11-07%2023-16-27.png)


Los ficheros fuente de los circuitos de Icestudio son ficheros de texto en formato JSON(.ice):

![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-11-07%2023-17-45.png)

## Reto 1: Encender un LED


Para poder encender un led simplemente necesitamos un bit constante a 1 conectado a un bloque básico de salida en el que seleccionaremos
el led que queramos encender de la placa. Los pines de salida se colocarán en la derecha y los de entrada a la izquierda. También 
podemos añadir texto con un bloque básico de información.

![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-11-07%2023-23-22.png)
![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-11-07%2023-27-21.png)

## Reto 2: Encender dos LEDs

En este segundo reto se nos pide encender dos leds y no puede haber dos salidas iguales, por lo que hay que conectar las salidas a pines
diferentes

![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-11-08%2000-02-12.png)

### Ejercicio 2-1: Encender 4 LEDs

![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-11-08%2000-29-04.png)

### Ejercicio 2-2: Encennder 8 LEDs

![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-11-08%2000-30-40.png)

## Reto 3: Encendiendo un LED con etiquetas 

Podemos hace uso de etiquetas de entrada y salida también para que haya conexión entre bloques sin necesidad de tirar cables.

![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-11-08%2000-07-45.png)


# Entradas y pulsadores
## Reto 4: Pulsador controlando un LED

Para hacer un control directo del botón al LED, definimos un pulsador de entrada: SW1 conectado directamente al led y 
si no está pulsado entra un 0 y si está pulsado entra un 1

![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-11-08%2000-18-37.png)
## Reto 5: Dos pulsadores controlando un LED cada uno

Hacemos ahora un copy & paste del circuito anterior controlar diferentes leds mediante dos pulsadores independientes, teniendo 
finalmente dos circuitos en paralelo e independientes.

![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-11-08%2000-18-49.png)

### Ejercicio 5-1: Conectar un pulsador a los LEDs pares (con la etiqueta Boton1). Conectar el otro pulsador a los LEDs impares (con la etiqueta Boton2)

![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-11-08%2000-40-22.png)

# Modificando un Bit: NOT
Para la manipulación de bits podemos hacer uso de la puerta NOT, en la que un 1 se convierte en 0 y un 0 se convierte en 1.

## Reto 6: Pulsador invertido

En este reto se nos pide el comportamiento inverso, tener un LED encendido y al apretar el pulsador se apaga. Por otra 
parte conectamos el otro pulsador a otro LED, sin NOT, para comparar

![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-11-08%2000-42-23.png)

## Reto 7: Dos LEDs en oposición de fase

Se nos pide hacer un circuito de un pulsador conectado a dos LEDs. Los LEDs siempre están en estados diferentes: cuando uno encendido, el otro apagado, y vice-versa

![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-11-08%2000-50-53.png)

### Ejercicio 7-1: Con un único pulsador hacer que se enciendan los LEDs pares al apretarlo, y los impares al soltarlo

![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-11-08%2000-56-33.png)

# Buses

Los buses son muy útiles en los casos en los que por ejemplo tengamos uno o varios botones que enciendan numerosos leds, pues tendríamos que 
tirar numerosos cables a cada led y tardaríamos mucho. En cambio podríamos agrupar los botones en un bus y los leds en otro bus y 
conectar ambos buses con un solo cable.
## Reto 8: Dos leds y dos pulsadores en buses

![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-11-14%2020-20-44.png)

## Reto 9: Etiquetas y buses

En este reto, el botón 1 encenderá el led 0 y 2 y el botón 2 el led 1 y 3.

![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-11-14%2020-26-57.png)

## Reto 10: Mostrando un número en los 8 LEDs


![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-11-14%2020-34-18.png)

## Reto 11: Separando y juntando buses

Separamos la constante de 8 bits del anterior reto en 2 de 4 y la volvemos a juntar con join y mostramos el resultado en 8 leds.

![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-11-14%2020-41-50.png)

# Sensores binarios

Creamos pulsos de señales y si encendemos un led a una frecuencia de 50 Hz no será apreciable al ojo humano, habría que bajarlo.

## Reto 1: Detector IR sonoro

Se nos pide diseñar un circuito que emita un pitido cuando el sensor IR detecte el color negro, y que se apague cuando detecte blanco y  enviando también un pulso de señal de 1 cada 1000 Hz.

![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-11-14%2021-15-23.png)

## Reto 2: Encoder con IR

Diseñamos un circuito que cada vez que se interrumpa el infrarrojo se emita un pitido en el zumbador



![](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/L4-bis/Captura%20de%20pantalla%20de%202022-11-14%2021-19-08.png)

# Señales y tiempo

Un contador de dos bits se encuentra en la colección jedi-master, varios y contadores y seleccionamos el de dos bits. Si conecto un 
botón al pin del contador, cuando pulso el botón se genera un nuevo evento(pulso).

En la parte de arriba del pin, está la señal conectada al reloj del sistema y si me llega un tic incremento el contador en 1 hasta 7(2 bits) y si llega a 7 e incremento se pone a 0.

## Biestables 

Si diseñamos un generador de señal de 50Hz y hacemos los cálculos, incrementando el contador del sistema con los datos correspondientes, podremos ver que no se enciende el led al que lo hayamos conectado, ya que necesitamos más energía y para ello haremos uso de biestables.

Los biestables me dan más energía pero me divide la frecuencia a la mitad, en este caso a 25 Hz por lo que tendremos que diseñar un generador con el doble de la frecuencia de la que yo necesito.

# Proyecto

## Arduino vs Raspberry

Primero necesitamos pensar que micro controlador será el que mejor se adapte a nuestro proyecto o usar por ejemplo una Raspberry Pi.
Las razones principales por las que sería mejor usar un micro controlador como un Arduino en lugar de una Raspberry Pi es que la primera ejecuta inmediatamente la tarea para la que la hemos programado y con una simple batería podremos cargar nuestro programa y ejecutarlo en cualquier sitio, mientras que la segunda requiere de un sistema operativo completo para poder utilizarla de una u otra manera, por lo que su inicio es un poco más lento.

Esto tiene una repercusión directa en los proyectos de electrónica. Tareas que pueden realizarse simplemente añadiendo unas líneas de código como hacer que un LED se encienda es muy sencillo en Arduino, en cambio, para hacer lo mismo en una Raspberry Pi hay que descargar e instalar las librerías para controlar los puertos donde lo vayas a conectar, compilar el programa y ejecutarlo.

También al disponer de micro servos hay que tener en cuenta el tamaño ya que con mucho peso no podrán ser capaces de desplazarse de manera óptima, por lo que usar un Arduino Nano es la mejor opción en este aspecto debido a su pequeño tamaño en comparación con una Raspberry Pi.

## Piezas

### Pieza base
Para que pueda desplazarse sin ningún problema, una opción sería hacer una base con forma de esfera, de tal manera que se vaya deslizando por el suelo y quede mejor estéticamente. Teniendo en cuenta que no pueden ser medidas muy grandes porque sino los servos no tendrían suficiente potencia para soportar las piezas, he decidido hacer una [base](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/proyecto/base.png) de unos 5 cm.

### [Pieza agarre](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/proyecto/base_con_agarre.png)

Necesitamos ahora que esta base vaya enganchada a un agarre que se adapte al servo que estemos usando y con una parte abierta para que no interfiera en la salida de cada cable que salen de los servos.
Las medidas usadas para la [pieza](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/proyecto/diagrama_base.png) final con el agarre son las [siguientes](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/proyecto/medidas_base_agarre.png).

### Pieza aspa

El siguiente paso será diseñar una pieza que vaya conectada al siguiente servo para posteriormente tener una pieza común que una ambas, conseguir un movimiento lineal y simultáneo entre todos los servos.
Esta pieza deberá ir enganchada a la aspa del servo continuo que consistirá en un pequeño rectángulo extruido con la forma incrustada del aspa en el que irá colocado con varios tornillos, por lo que las medidas dependerán del servo que estemos usando, ya que las aspas de cada modelo son distintas. 

Un problema al que nos vamos a tener que en disponemos de distintos modelos de servos y por consiguiente diferentes aspas. Esto se puede solucionar simplemente haciendo la forma del aspa general un poco más grande para que se ajuste a cada uno y atornillar la pieza así de la mejor manera posible.

### Primera aproximación 

Para esta [primera](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/proyecto/primera_pieza11.jpg) [pieza](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/proyecto/primera_pieza22.jpg) [impresa](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/proyecto/primera_pieza33.jpg), el principal problema fue que en la base y en la cavidad para poner el aspa de los servos, el laminador 
se tenía que apoyar sobre una base para imprimir bien esas partes por lo que se tuvo que quitar esa base con una herramienta que corte
y así la base se pueda apoyar bien y se puedan atornillar bien los tornillos en esa cavidad.

### Pieza base placa Arduino 


Por otra parte, también será necesaria una pieza que sujete la placa del Arduino Nano. Para que este eslavón se pueda deslizar fácilmente, tendrá incorporada una base esférica para que pueda rotar, ya que esta estará conectada al primer servo-motor. Esta base tendrá un radio 
de 4 cm por lo que tendrá más altura que las demás bases y habría que realizar simplemente operaciones de resta hasta que encajen en altura
todas las bases. 

Finalmente, irá unida a la pieza que va conectada al aspa del servo, que por otra parte se tuvo que quitar la cavidad en la que iba situada
el aspa, ya que disponíamos de servos diferentes con aspas de distinto tamaño y quitando esta cavidad y atornillando directamente el aspa
de cualquier servo, se soluciona este problema. La pieza diseñada tendrá la siguiente [forma](https://github.com/vdelatorre2019/Mecatronica-2022-2023/blob/main/proyecto/base_arduino.png).






