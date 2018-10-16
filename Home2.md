# Estilos y Tácticas de arquitectura

* [Estilo Service Oriented Architecture y táctica balanceadora de carga](https://github.com/nicolasarchila/arquitecturanidoo/wiki/Sprint-0---Vistas-de-Arquitectura#modelo-componente-conector)

* [Publish Suscribe para las notificaciones, utilizado con el cliente pusher]()

[Tácticas de arquitectura para latencia ]()
[]
    1.	Múltiples copias de procesamiento: Modelo de red 
    2.	Incrementar recursos:  
        a.	vista despliegue: Modelo de aplicación y modelo de red.  
        b.	Vista de concurrencia: modelo de asignación de concurrencia 
    3.	Minimizar el uso de recursos compartidos: Diagrama de despliegue o funcional.

## Estilos de arquitectura

Arquitectura LMAX
Diagrama Concurrencia

## Tácticas y estilo para Escalabilidad

Balanceador de carga y múltiples copias de procesamiento

# Puntos de sensibilidad
Autenticación con balanceador de carga

# Vistas
[Modelo de contexto](https://github.com/nicolasarchila/arquitecturanidoo/wiki/Sprint-0---Vistas-de-Arquitectura#modelo-de-contexto)

Funcional

Información:
[Modelo de Dominio](https://github.com/nicolasarchila/arquitecturanidoo/wiki/Sprint-0---Vistas-de-Arquitectura#modelo-de-dominio)

[Componente conector - Flujos de datos o diagramas de estados](https://github.com/nicolasarchila/arquitecturanidoo/wiki/Sprint-0---Vistas-de-Arquitectura#modelo-componente-conector)

[Modelo de Concurrencia](https://github.com/nicolasarchila/arquitecturanidoo/wiki/Sprint-1---Vistas-de-Arquitectura#vista-de-concurrencia-input-disruptor)

Desarrollo (Mecanismo de pruebas, organización módular del software, procesamiento común, estándar de código)

Código 
El código deberá ser hecho en java versión 1.8.
Pruebas
-	 Cada método deberá cumplir una función especifica y se usará JUnit para pruebas unitarias.
-	Las pruebas de carga y de estrés deberán ser ejecutadas con loader.io
Estándares de programación
-	Todo fragmento de código que haga una conexión deberá ir dentro de un try catch.
-	Toda conexión deberá ser cerrada en el finally de cada try catch. 
-	Todos los métodos deberán ser nombrados con camelCase.
-	Toda conexión hacia la base de datos deberá usar el patrón de diseño creacional Fábrica o Fábrica de fábricas.
-	Todo objeto que sea común para dos o más instancias de la aplicación deberá utilizar el patrón de diseño Singleton, esto con el fin de usar de manera eficiente la memoria RAM.
-	Cada variable de texto deberá ser definida como StringBuilder y no como String, esto con el fin de no llenar la memoria innecesariamente.

[Modelo de Despliegue](https://github.com/nicolasarchila/arquitecturanidoo/wiki/Sprint-1---Vistas-de-Arquitectura#modelo-de-despliegue)

# Visión: Modelo de contexto, Modelo con componentes del sistema, Modelo de dominio, Modelo de despliegue