De los resultados obtenidos, observamos que el máximo tono al cual el afinador opera adecuadamente es La6, equivalente a 1720 Hz en frecuencia, lo que corresponde al ancho de banda efectivo del sistema. Por otro lado, el mínimo probado fue un La2, que corresponde a 220 Hz en frecuencia, logrando eliminar la banda de ruido de 60Hz exitosamente. Así, la versión actual del proyecto tiene un rango de operación que cubre el espectro típico de la voz humana, tal como se planteó desde el anteproyecto, y brinda soporte a otros instrumentos que producen sonidos de mayor frecuencia, por ejemplo, el violín o incluso la flauta. 

Además, el objetivo de procesamiento en tiempo real fue alcanzado, manteniendo el equilibrio entre cantidad de datos analizados para una detección de mayor exactitud y la tasa de actualización del tono captado.

Cabe destacar que la sensibilidad del micrófono es menor a la deseada, mas es suficiente para realizar las pruebas correctamente a un volumen tolerable por los presentes en el laboratorio.

Al introducir múltiples tonos como entrada al micrófono, el sistema eventualmente detecta el de mayor presencia o componente armónica, o simplemente no es capaz de hacer una medida consistente.

Finalmente, se ha comprobado que la determinación de la frecuencia mediante el algoritmo usado es bastante exacta. Es posible explotar ese hecho para mejorar el afinador musical que hemos presentado, por ejemplo, agregando tres niveles de decisión para cada tono correspondientes a estar un poco por encima, un poco por debajo y en el centro de un tono en particular.


[![Afinador Musical](https://image.ibb.co/hCmMGn/Video.png)](https://github.com/adrihigu/Proyecto-afinador/blob/master/Imagenes/VideoIntro.mp4?raw=true)

**Video de prueba del proyecto. _(Haga click para ver)_**