# Introducción

En el presente proyecto implementamos un afinador que indica de forma continua y con un buen grado de precisión, el tono musical que recibe de un micrófono.  Así mismo, el usuario es capaz de seleccionar manualmente el tono musical deseado mediante un potenciómetro rotativo que hace las veces de un “dimmer”.

Se muestran en pantalla un gráfico de barras que se desplaza a medida que son captados nuevos sonidos, así como una barra horizontal que varía su altura de acuerdo a la medida en ese instante. Además, la interfaz le indica al usuario si está por encima, por debajo o en la nota que este fija como referencia, también mediante una barra horizontal cuya altura depende de la rotación del potenciómetro.

Posee cuatro principales funcionalidades o modos de operación que pueden ser controladas a partir de los pulsadores del microprocesador DEMOQE que fue utilizado para la implementación. Se describen a continuación.

- _Modo dinámico:_ inicia en este modo por defecto. Aquí el usuario puede variar libremente el tono de referencia con la detección de tono en tiempo real.
- _Modo estático:_ se enciende y apaga en el primer botón (de izquierda a derecha). Fija el valor del tono de referencia.
- _Afinador para guitarra:_ se enciende y apaga en el segundo botón. Muestra en pantalla seis tonos de referencia, que corresponden al sonido natural de las cuerdas de una guitarra afinado.
- _Afinador para violín:_ se enciende y apaga en el tercer botón. Muestra en pantalla cuatro tonos de referencia, que corresponden al sonido natural de las cuerdas de un violín afinado.
- _Pausa:_ es posible detener el procesamiento de los datos y mantener la imagen de la interfaz de usuario fija para su visualización pulsando el cuarto botón del DEMOQE o presionando la barra espaciadora del teclado.

## **Actividades del Proyecto**

1. Cálculo y selección de parámetros de diseño pertinentes para la implementación del proyecto.
2. Caracterización de los sensores analógicos a utilizar: Micrófono y potenciómetro.
3. Montaje del circuito analógico de acondicionamiento y adquisición de las señales con sus respectivos sensores. [Requiere (1) y (2)]
4. Muestreo, cuantización y codificación de la señal de audio a través del módulo DEMOQE (Etapa de conversión analógico-digital). [Requiere (3)]
5. Muestreo, cuantización y codificación de la señal del potenciómetro a través del módulo DEMOQE (Etapa de conversión analógico-digital). [Requiere (3)]
6. Diseño e implementación de la interfaz de usuario, que se encargará de mostrar al usuario el tono captado en una prueba en específico y el tono indicado por él mismo a través del potenciómetro.
7. Establecer la comunicación entre el módulo DEMOQE y el entorno del PC, mediante el protocolo escogido. [Requiere (4) y (5)]
8. Implementación de fuentes para el procesamiento de la data en el PC receptor y su interacción con la interfaz de usuario.
9. Integración del algoritmo de procesamiento sobre la data recibida del DEMOQE. [Requiere (7) y (8)].
10. Ejecución de pruebas, calibración de sensores y corrección de errores. [Requiere (9)]
11. Demostración de la respuesta del sistema, para una entrada en específico del usuario y presentación final. [Requiere (10)]

## **Cronograma de Actividades**

![](https://image.ibb.co/eZObBc/Cronograma.png)

## **Diagrama de bloques del sistema en general**

![](https://github.com/adrihigu/Proyecto-afinador/blob/master/Imagenes/Captura13_2.png)

**_Diagrama de bloques de todo el sistema en general._**

### **Referencias**
- [Voice Tuner and its Effects (Nitin Sitaraman, Emmanuel Denloye)](https://people.ece.cornell.edu/land/courses/ece4760/FinalProjects/s2009/ns325_eod2/ns325_eod2/index.html)
- [Transmisión de la Voz](http://elastixtech.com/fundamentos-de-telefonia/transmision-de-la-voz/)
- [Frecuencia de las notas musicales](http://latecladeescape.com/h/2015/08/frecuencia-de-las-notas-musicales)