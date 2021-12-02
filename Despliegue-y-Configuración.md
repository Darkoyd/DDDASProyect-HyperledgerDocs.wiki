En esta sección se cubren las pautas y pasos a seguir para implementar y desplegar una red de Fabric. Ademas de, se encuentran los dos casos posibles los cuales se puede desplegar la red dependiendo de como se configuren los proxies del cluster de robots de DDDAS.

Se recomienda altamente seguir los [tutoriales](https://hyperledger-fabric.readthedocs.io/en/latest/getting_started.html) de la test network que provee Hyperledger antes de realizar un despliegue.

# Despliegue

Esta guia es solo una guia laxa y no una camisa de fuerza, este documento asume varias cosas sobre el caso de uso y dichas supociciones no deben pasarse por alto a la hora de hacer la implementación formal.

La guia se divide en 5 secciones:
1. Decidir en la configuración de la red
2. Alistar los recursos computacionales
3. Configurar los CAs
4. Usar los CAs para crear identidades y MSPs
5. Desplegar peers y nodos ordenadores.

## 1. Decidir en la configuración de la red
La estructura general de la red va a estar dictada demasiado por el caso de uso que sirve. Aca se plantean varias consideraciones de diseño pensadas en el proyecto DDDAS.
* **Configuración de CAs**  
  
Más allá de cuantos nodos y peers existen, el orden y configuración de los CAs es igual de importante. Se recomienda altamente utilizar TLS para asegurar toca comunicación y esto implica que se tiene que configurar un CA para el TLS. Se discutirá esto más a fondo en el punto 3.
* **Método de despliegue de chaincode**  
  
Se puede decidir si la mejor alternativa es usar el chaincode como un servicio externo, usar el servicio nativo o utilizar algun constructor y desplegador externo.
* **Orquestración de contenedores**  
  
La mayoria de los servicios pueden ser desplegados en contenedores y diferentes componentes de la red pueden usar mas o menos intensamente de la modularización de los componentes como la base de datos, logs, procesos del peer, chaincode y otros o agruparlos y combinar algunos de los procesos.
## 2. Alistar los recursos computacionales
En general, Fabric es bastante flexible y se puede desplegar basicamente donde sea. Siempre y cuando se puedan desplegar contenedores, se podrán conectar y utilizar los servicios de la red.  
Lo recomendable para permitir una red de magnitudes considerables, con alta escalabilidad y modularización, se recomienda el uso de Kubernetes. No obstante, para motivos de sencilleza y tamaño, esta guia se enfocará en los archivos binarios y despliegue en Docker.  
Como sea y donde sea que se quiera realizar el despliegue, hay que asegurarse que existan los suficientes recursos para que los componentes corran de manera efectiva.  Los tamaños dependerán bastante del caso de uso. Como calculo aproximado un peer consume el triple de recursos que un solo nodo ordenador, ademas de esto, se recomienda desplegar de 3 a 5 nodos ordenadores por servicio ordenador. Similarmente, se recomienda usar un decimo de la capacidad de un peer para mantener un CA. Sumado a esto se necesita proveer espacio en disco para el clusted para mantener la base de datos y los MSPs. Los valores exactos no son muy claros y se recomienda altamente ejecutar una red de prueba y realizarle pruebas de carga para tener una idea mas clara de los recursos necesarios.  
Ademas de esto, es importante pensar de antemano como se monitorean los recursos, sobre todo el consumo de CPU y alocacion de memoria ya que tienden a subir considerablemente entre más peers se unan a mas canales. Tambien monitorear el almacenamiento ya que debe escalar a medida que para el tiempo y se pretenda almacenar la blockchain entera.
## 3. Configurar los CAs
El primer componente que debe ser desplegado en la red de Fabric es un CA. Eso es debido a que los certificados asociados a un nodo deben ser creados antes del nodo mismo. Para esto se recomienda altamente usar Fabric CA ya que ademas de crear los CAs, crea las estructuras de MSP que necesitan todos los componentes.  
**En un entorno productivo, se recomienda altamente desplegar al menos un CA por organización y otro CA para TLS**. Dando un ejemplo, Si se despliegan 3 peers asociados a una organización y un noodo ordenador asociado a una organización ordenadora, se necesitan **al menos 4 CAs**, 2 para la organización con los peers y los otros 2 para la organización ordenadora.
La guia completa de despliegue de los CAs, links de descarga de los binarios y paso a paso de la configuración se encuentran en este [link](https://hyperledger-fabric-ca.readthedocs.io/en/latest/deployguide/cadeploy.html)
## 4. Usar los CAs para crear identidades y MSPs
Despues de creados los CAs, se pueden usar para crear los certificados para las identidades y componentes relacionados a la organización, la cual es representada por un MSP. Para cada organización se requiere al menos:

## 5. Desplegar peers y nodos ordenadores.