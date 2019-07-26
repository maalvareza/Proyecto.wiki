# MÓDULO I2S
## Introducción
El módulo I2S(Integrated Interchip Sound) es un estándar eléctrico de bus serial utilizado para interconectar circuitos de audio digital. El  bus de i2s separa las señales de datos y de reloj, lo que resulta en menores cantidades de fluctuación de la señal que en sistemas que recuperan el reloj de la señal de datos.  El bus I2S consiste de un reloj de bit, una línea de selección de palabra y la línea de datos. El protocolo I2S especifica un tipo de comunicación digital tipo PCM con parámetros bien definidos. Dado que el transmisor y el receptor tienen la misma señal de reloj para la transmisión de datos, el transmisor como maestro, tiene que generar el reloj de bits, señal de selección de palabra y datos.
![Diagrama de tiempos](https://github.com/maalvareza/Proyecto/blob/master/docs/senal.png)

Como vemos en la figura 1.1 hay tres señales involucradas en el envío de datos de audio. Un reloj de serie SCK , una señal de luz estroboscópica WS que indica si los datos corresponden al canal izquierdo o al canal derecho, y una señal de datos serie SD . Las señales WS y SD están sincronizadas con la señal SCK y cambian en con el flanco de bajad  de SCK . Los datos se envían desde el más significativo primero. 


## Descripción de la caja funcional
 Solamente el modulo I2S consta de la caja negra que podemos ver en la parte derecha de la Figura 2.1. Observando solo esta mini caja negra podemos detallar que consta de tres entradas , la primera que decidimos obviar pero consiste en un reloj (clk) de entrada,  la segunda que son los datos de entrada (data) los cuales para nuestro modulo poseen un tamaño de 32bits y por último una señal init que se encarga de iniciar el proceso transmisión de datos. Consta de cuatro salidas , la primera es un busy que se encarga de avisar cuando el modulo se encuentra realizando el proceso de transmisión y  por ende es incapaz de recibir datos en la entrada, la segunda salida se trata de SD la cual es simplemente el dato ya que recordamos que es transmisión de paralelo a serial, la tercera salida (SCK) se trata del reloj configurado a l frecuencia a la que necesito que salgan mis datos y la ultima es el Word Select que como esta definido en la Introducción se trata del selector para salida estéreo.
 Para implementar el I2S tuvimos que agregarle un modulo externo (fifo) creando el modulo SimI2S. 
 la fifo cuenta con cuatro entradas , dataIn para los datos que ingresarán de 32bits , rst señal de reset , R para especificar que estamos leyendo los datos y W que nos indica que estamos escribiendo datos en la fifo , esta última va conectada con la salida busy del modulo I2S. Como salidas tenemos full que avisa si la fifo se ha llenado , empty que se encarga de avisar que la fifo esta vacía y  dataOut que son los datos de salida de 32bits pues es paralelo a paralelo.
 Con esto el modulo SimI2S tendría  tres entradas: DataIN, rst, R y  cuatro salidas: full, SD, SCK, WS.
![Unión I2s-fifo](https://github.com/maalvareza/Proyecto/blob/master/docs/i2sfiffo.jpeg)

## Descripción Funcional
 <div style="text-align:center"><img src="https://github.com/maalvareza/Proyecto/blob/master/docs/flujo.jpeg" /></div>

## Descripción Estructural 
### I2S
#### Contador 
Este modulo recibe dos señales de entrada, count y rst, las cuales están conectadas con modulo SHIFT, además
tiene una señal de salida num, Este modulo se encarga de contar bit a bit los 32 que recibe.
#### Divisor
Este modulo tiene dos señales de entrada, clki e init, de las cuales init vienen conectadas con el modulo fifo y
clki que es el reloj, por otra parte también tiene una salida clko, la cual saldrá negada cuando la frecuencia de
salida y la de entrada sean la mitad.
#### Comparador de 16 y 0 
El comparador16 tiene como variable de entrada x y de salida z. Este modulo se encarga de que siempre que x
sea menor a los 16 bits de entrada, z tiene que ser 0 de lo contrario 1, lo cual es una seña utilizada para el
modulo fifo.
#### Shift 
Este modulo tiene tres entradas que son; load, SH, data y una salida SD, las cuales usa para que en cada flanco
de bajada envie el bit mas significativo
### Fifo
Fifo es el modulo el cual se encarga de tomar y pasar los datos del archivo audio.mem, en el cual tenemos
guardado nustro tono, siendo así enviando datos hacía nuestro modulo general I2S.
![Datapath](https://github.com/maalvareza/Proyecto/blob/master/docs/datapad.png)
## Diagrama de Estados
![Diagrama de Estados](https://github.com/maalvareza/Proyecto/blob/master/docs/state.png)
## Arquitectura del Periferico
Se muestra el diagrama de caja funcional para el SimI2S; este modulo tiene como entrada un dataIn de 32bits
pero debido a que el procesador máximo maneja datos de 16bits entonces dividimos en dos registros de 16bits,
i2s_left, i2s_right. la señal load que carga los datos a la fifo, la señal de salida empty y full.
![Arquitectura del Periferico](https://github.com/maalvareza/Proyecto/blob/master/docs/Periferico.png)
## Simulaciones 
![i2S Y Fifo](https://github.com/maalvareza/Proyecto/blob/master/docs/I2S.png)
![SimI2s](https://github.com/maalvareza/Proyecto/blob/master/docs/SimI2S.png)
![Fifo](https://github.com/maalvareza/Proyecto/blob/master/docs/fifo.png)
![Fifo2](https://github.com/maalvareza/Proyecto/blob/master/docs/fifo2.png)
![J1](https://github.com/maalvareza/Proyecto/blob/master/docs/j1.png)
