![](https://github.com/pacuenca/Utilizaci-n-de-algoritmo-para-analisis-de-imagenes-similares/blob/master/img/caratula.JPG)
# **Objetivo**
Investigación e implementación de algoritmos para detectar imagenes similares consumidas desde Twitter.

# **Desarollo**
Es un proyecto el cual consiste en analizar imágenes y detectar cuales son similares a partir de un archvio en formato Json.

## El conjunto de imágenes se encuentran alojadas en un archivo de formato Json.
![](https://github.com/pacuenca/Utilizaci-n-de-algoritmo-para-analisis-de-imagenes-similares/blob/master/img/json.JPG)

## Para el cual utilizamos algunas librerias que vamos a describir a continuación, las cuales son importadas en netbeans.
*** 
 >- ###### `import java.awt.image.BufferedImage;`
          Esta librería se usa para mantener una representación de una imagen en memoria dentro de una aplicación Java,
          de modo que la puedes modificar o guardar en cualquiera de los formatos estándar propios de imágenes.
***
***
  >- ###### `import java.io.IOException;`
          Esta librería nos señala que se ha producido una excepción de E / S de algún tipo. Esta clase es la clase 
          general de excepciones producidas por operaciones de E / S fallidas o interrumpidas. 
***
***
  >- ###### `import javax.imageio.ImageIO;`
          Esta librería que contiene métodos de conveniencia estáticas para localizar ImageReaders y ImageWriters, y 
          ejecución de la codificación simple y decodificación.
***
***
  >- ###### `import java.io.FileReader;`
          Las clases FileReader y FileWriter permiten leer respectivamente, en un fichero. Lo primero que 
          debemos hacer es importar estas clases y las que controlan las excepciones.
***
***
  >- ###### `import java.net.URL;`
          Java nos proporciona la clase URL del paquete java.net para representar objetos URL y acceder a ellos. 
***
***
  >- ###### `import java.util.ArrayList;`
          Esta librería que permite almacenar datos en memoria de forma similar a los Arrays, con la ventaja de 
          que el numero de elementos que almacena, lo hace de forma dinámica, es decir, que no es necesario declarar 
          su tamaño como pasa con los Arrays.
***
***
  >- ###### `import java.util.Objects;`
          Esta librería utilitaria compuesta en su totalidad de métodos estáticos que aunque lucen bastante simples,
          si que resultan de ayuda ahorrándonos algo de trabajo (tedioso), entre estos encontramos algunos para realizar
          comparaciones así como para el calculo del hash de un objeto, o también para evitar asignar null a objetos.
***
***
  >- ###### `import org.json.simple.JSONArray;`
  >- ###### `import org.json.simple.JSONObject;`
          Es una sencilla librería para trabajar JSON con Java. El JSONArray nos permite crear un array a partir de un 
          objeto que obtenemos de un archivo en formato Json, y JSONObject nos permite crear un array a partir de un 
          objeto que obtenemos de un archivo en formato Json.
***
***
  >- ###### `import org.json.simple.parser;*;`
          Para leer JSON del archivo, tenemos que usar la org.json.simple.parser.JSONParserclase. El parse método 
          JSONParser devuelve JSONObject. Entonces podemos recuperar valores pasando nombres clave.
***

## Métodos utilizados en el código realizado en ****JAVA****
***
#### Método Principal
![](https://github.com/pacuenca/Utilizaci-n-de-algoritmo-para-analisis-de-imagenes-similares/blob/master/img/estructura%20json.JPG)
- Lectura del Json y lo colocamos en un dato tipo objeto.
- Con JSONObject obtenemos el objeto que se encuentra dentro del archivo Json.
- Utilizamos JSONArray para obtener el array de elementos que se encuentran dentro del JSONObject anterior.
- En una variable ArrayList guardamos el resultado del primero método utilizado que es para obtener un listado de los indices de las imágenes candidatas a ser similares.
- Utilizamos el segundo método de verificaciónen cual obtenemos los resultados fianles.
***

***
#### Método de primer Filtro
![](https://github.com/pacuenca/Utilizaci-n-de-algoritmo-para-analisis-de-imagenes-similares/blob/master/img/primera.JPG)
- Cree un método que recibe como parametro el JSONArray.
- Realizamos el recorrido del JSONArray.
- Comparamos los tamaños de los elementos de cada uno de los JSONArray, para obtener un ArrayList de los indices de los posibles candidatos.
- Este método nos retorna dicho ArrayList de indices.
***

***
#### Método de Segunda Verificación
![](https://github.com/pacuenca/Utilizaci-n-de-algoritmo-para-analisis-de-imagenes-similares/blob/master/img/segunda.JPG)
- Este método recibe como parametros un JSONArray y un ArrayList.
- Recorremos el ArrayList, para poder obtener la ubicación del JSONObject en el JSONArray, con los indices que estan almacenados en el ArrayList.
- Cargamos en un BufferedImage a los urls de ls imágenes.
- Utilizamos las imágenes con los métodos finales para encontrar el resultado.
***
***
#### Método llamado getDifferencePercent
![](https://github.com/pacuenca/Utilizaci-n-de-algoritmo-para-analisis-de-imagenes-similares/blob/master/img/metodo2_1.JPG)
- Recibe como parametros los BufferedImage obtenidos en el método anterior.
- Esta librería nos permite obtener el tamaño de las imágenes, para realizar una primera comparación que deben cumplir para pasar al otro paso.
- Transformamos en matrices a las imágenes para poderlas recorrer con un ciclo repetitivo, y así poder obtener los RGB de los pixeles de la imágen.
- Enviamos estos RGB obtenidos al siguiente método llamado pixelDiff.
***
***
#### Método llamado pixelDiff
![](https://github.com/pacuenca/Utilizaci-n-de-algoritmo-para-analisis-de-imagenes-similares/blob/master/img/metodo2_2.JPG)
- Recibe como parametros los RGB.
- Realizamos los calculos necesarios para obtener el resultado final.
***
##### Ejemplo:
`int rx = (rgbx >> 16) & 0xff;`

###### ("rgbx >> 16"), estamos cambiando la variable "rgbx" a la derecha por "#derecha 16" bits.
###### ("0xff"), es el número hexadecimal FF que tiene un valor entero de 255 . Y la representación binaria de FF es 00000000000000000000000011111111 (en el entero de 32 bits).
###### ("& 0xff"), enmascara efectivamente la variable por lo que deja solo el valor en los últimos 8 bits e ignora el resto de los bits.
***
***
***

# **Resultados**
![](https://github.com/pacuenca/Utilizaci-n-de-algoritmo-para-analisis-de-imagenes-similares/blob/master/img/salida.JPG)
- Mostramos en consola como fueron los resultados de la ejecución del programa desarrollado en Java.
- En el cual nos presenta el porcentaje de diferencia que existen entre 2 imagenes comparadas, las cuales las obtenemos en los métodos explicados anteriromente.
- Y también presentamos las url respectivas de cada imágen, que tiene un cuadro de similitud alta.