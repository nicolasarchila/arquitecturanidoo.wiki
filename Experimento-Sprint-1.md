[Volver al sprint 1](https://github.com/nicolasarchila/arquitecturanidoo/wiki/Sprint-1---Latencia)

## Estilo de arquitectura seleccionado

Se seleccionó el estilo de arquitectura LMAX debido a su utilidad para procesar un alto número de transacciones que no implican el procesamiento de un gran volumen de información.

## Tácticas de arquitectura utilizadas 

 1.	**Múltiples copias de procesamiento**

    De acuerdo con las decisiones de diseño que se han tomado hasta el momento, es necesario contar con un servicio que gestione integralmente las operaciones de control de acceso de usuarios autorizados en la plataforma (ASR HU-L1). Esto, nos permite proponer la implementación del procedimiento de autenticación Single Sign On (SSO).

    Debido a que las peticiones de autenticación se pueden hacer secuencialmente se implementará un balanceador de carga con la función de distribuir el procesamiento entre los webservices que instancian el SSO.

    Duplicar las instancias del Single Sign On para evitar cuellos de botella cuando las peticiones de autenticación se hagan secuencialmente.

2.	**Incrementar recursos**

    Entorno a procesador y memoria RAM

3.	**Minimizar el uso de recursos compartidos**

    En lo posible se hace uso de servicios externos. Para evitar que se sature el servidor principal, se va a manejar la autenticación por medio de un servicio externo.

## Modelos y vistas diseñadas durante este sprint

1.	Múltiples copias de procesamiento: [Modelo de red](https://github.com/nicolasarchila/arquitecturanidoo/wiki/Sprint-1---Vistas-de-Arquitectura#modelo-de-red)
2.	Incrementar recursos: 
    a.	vista despliegue: Modelo de aplicación y modelo de red. 
    b.	Vista de concurrencia: modelo de asignación de concurrencia
3.	Minimizar el uso de recursos compartidos: Diagrama de despliegue o funcional.

Modelos y vistas diseñadas durante este sprint (Despliegue, Modelo app y modelo de red, modelo de concurrencia, modelo de componentes)

## Pruebas de latencia

Se realizaron las pruebas de desempeño/latencia utilizando los siguientes elementos:
* Servidor SSO configurado a través del servicio Keycloak.
    * http://190.27.246.243:8080/auth/
    * https://www.keycloak.org/
* Programa java encargado de realizar el llamado al servicio de autenticación.
