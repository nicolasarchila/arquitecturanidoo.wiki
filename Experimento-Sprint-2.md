[Volver al sprint 2](https://github.com/nicolasarchila/arquitecturanidoo/wiki/Sprint-2---Escalabilidad)

# Experimento

## Diseño del experimento

### Prueba Blazemeter

* Se realizó una prueba inicial haciendo uso de la herramienta Blazemeter con una concurrencia de 50 usuarios.
* Como resultado se obtuvo un tiempo de respuesta promedio de 188,34ms con un valor máximo de 215ms durante 5 minutos. 
* El resultado de la prueba se visualiza en el siguiente gráfico.

[[/images/sprint2/experimentoBlazemeter50usr.png|Experimento Blazemeter 50 usuarios]]
Concurrencia 50 usuarios / 5 minutos

#### Conclusión prueba Blazemeter

* Bajo las condiciones planteadas, siendo estas una concurrencia máxima de 30 usuarios durante 5 minutos, se comprueba que el servicio de Login se comporta de manera adecuada cumpliendo con el ASR de latencia para la situación probada.
* Se procede a realizar pruebas bajo condiciones más exigentes. 

### Prueba: [Loader.io](https://loader.io/)

* Se realizan pruebas de escalabilidad sobre el ASR de autenticación (10 seg) haciendo uso de la herramienta loader.io obteniendo los resultados presentados a continuación.
* Se aumenta la cantidad de usuarios de manera gradual y se observa el comportamiento del servicio.
* Nota: La concurrencia utilizada para cada prueba se da durante un minuto.

#### Estadísticas: Cumplen con el ASR de autenticación (10 segundos)

Concurrencia con 100 usuarios: http://bit.ly/2PpEVNP (promedio 0.97 segundos) tasa de error 0.0 %
Concurrencia con 300 usuarios: http://bit.ly/2PC4eMI (promedio 1.5 segundos) tasa de error 0.4 %
* Concurrencia con 500 usuarios: http://bit.ly/2PC4eMI (promedio 2.7 segundos) tasa de error 3.38 %

#### Estadísticas: No Cumplen con el ASR de autenticación (10 segundos)

* Concurrencia con 1320 usuarios: http://bit.ly/2QIHv1L (promedio 6 segundos) tasa de error 22 %
* Concurrencia con 2500 usuarios: http://bit.ly/2ycBUKo (promedio 7.9 segundos) tasa de error 47 %
* Concurrencia con 2600 usuarios: http://bit.ly/2Pud1jT (promedio: 5.4 segundos); pero alcanzó el umbral de error
* Concurrencia con 2700 usuarios: http://bit.ly/2QFOska (promedio: 5.5 segundos); pero alcanzó el umbral de error
* Concurrencia con 2800 usuarios: http://bit.ly/2OlmFsM (promedio: 5.2 segundos); pero alcanzó el umbral de error

#### Estadísticas: No Cumplen con el ASR de autenticación (10 segundos)

* Concurrencia con 2900 usuarios: http://bit.ly/2OiWdQg (promedio 5.2 segundos); pero alcanzó el umbral de error 
* Concurrencia con 3000 usuarios: http://bit.ly/2PC19w8 (promedio 5.6 segundos); pero alcanzó el umbral de error
* Concurrencia con 5000 usuarios: http://bit.ly/2Oj9E2W (promedio 6.6 segundos); pero alcanzó el umbral de error
* Concurrencia con 10000 usuarios: http://bit.ly/2QL88mW (promedio 5.4 segundos); pero alcanzó el umbral de error


### Concurrencia con escalabilidad transitoria

#### Cumplen con el ASR de autenticación (10 segundos)
* 1320 usuarios: http://bit.ly/2QKRhka (promedio: 0.97 segundos y 180 clientes)
* 2500 usuarios: http://bit.ly/2PtfIST (promedio: 0.91 segundos y 50 clientes)
* 2800 usuarios: http://bit.ly/2OoJ5Jt (promedio: 0.90 segundos y 55 clientes)
* 8000 usuarios: http://bit.ly/2Pr4K0g (promedio: 0.92 segundos y 150 usuarios)
* 9000 usuarios: http://bit.ly/2ydjglp (promedio: 0.92 segundos y 165 usuarios)
* 10000 usuarios: http://bit.ly/2QHE3Vd (promedio: 0.92 segundos y 189 usuarios)

#### Objetivo

La carga de trabajo que soporta el sistema de autenticación es de 50 peticiones por segundo con un tiempo de respuesta mayor (14 segundos) al que se encuentra en el "ASR", el sistema cumple con este, siempre y cuando se hagan solo 10 peticiones por segundo. El objetivo de este experimento es satisfacer el "ASR" escalando la carga de trabajo durante 1 minuto a mínimo 1320 peticiones por segundo con un tiempo de respuesta menor a 3 segundos, para ello se implementará el estilo "Load Balancer + Shared Nothing Units" y la táctica "Reducir la contienda a través de la replicación", esto con 2 unidades de procesamiento. 

A continuación se presentan los resultados de la carga de trabajo que actualmente soporta el sistema

Carga de trabajo soportada actualmente

* 50 peticiones por segundo, durante 1 minuto, con un tiempo de respuesta de 14 segundos y una tasa de error de 2.4 %
http://bit.ly/2PKlGyU
* 10 peticiones por segundo, durante 1 minuto, con un tiempo de respuesta de 4.1 segundos y una tasa de error de 0.0 %
http://bit.ly/2PRJ7WQ

####Conclusión

Una vez se implementaron el estilo "Load Balancer + Shared Nothing Units" y la táctica "Reducir la contienda a través de la replicación" con 2 unidades de procesamiento, se observa, en las pruebas, que el "ASR" ha sido cumplido, el sistema escala, durante 1 minuto, a 12988 peticiones por segundo con un tiempo de respuesta de "X" segundos. Por esto, se concluye que la decisiones tomadas son correctas y el sistema quedará con el estilo y la táctica planteada.

A continuación se visualizan las pruebas realizadas:

* 12988 peticiones por segundo, durante 1 minuto, con un tiempo de respuesta de X segundos y una tasa de error de 2 peticiones "URL".
* 2634 peticiones por segundo, durante 1 minuto, con un tiempo de respuesta de X segundos y una tasa de error de 2 peticiones "URL".
* 229 peticiones por segundo, durante 1 minuto, con un tiempo de respuesta de X segundos y una tasa de error de 2 peticiones "URL".
