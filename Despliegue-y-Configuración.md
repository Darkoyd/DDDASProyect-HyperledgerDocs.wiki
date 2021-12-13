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

## 1. Decidir la configuración de la red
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
* Registrar e inscribir a un administrador y crear un MSP
> Despues de crear el CA que será asociado con la organización, este se puede utilizar para registrar un usuario e inscribir una identidad de administración. Una vez registrada la identidad, esta puede ser inscrita usando un usuario y contraseña definidos por el administrador. El CA entonces genera dos certificados para esta identidad, uno publico, conocido por todos los miembros de la red y uno privado almacenado en la carpeta `keystore` utilizado para firmar acciones que realiza esta identidad. El CA ademas generará un ser de carpetas llamadas MSP conteniendo el certificado publico de ese CA y emitiendo el certificado y la raiz de confianza de ese CA. Este MSP se puede ver como la definicion de la organización asociada a esa identidad. En los casos en los que el admin de la organización sea tambien el admin del nodo (lo cual es muy usual), **se debe crear la identidad de administrador de la organización antes de crear el MSP local del nodo ya que el certificado del del administrador del nodo debe ser usado para crear el MSP local**
* Registrar e inscribir identidades del nodo.
> Al igual que el administrador, se tienen que inscribir el resto de las identidades, de ser necesario.
  
El flujo de autenticación, instrucciones puntuales de creacion de usuarios y administradores puede ser encontrada en el siguiente [link](https://hyperledger-fabric-ca.readthedocs.io/en/latest/deployguide/use_CA.html)
## 5. Desplegar peers y nodos ordenadores.
Una vez se tienen todos los certificados y MSPs necesarios, se esta casi listo para desplegar nodos.  
Existen 3 maneras principales para modificar la configuración:
* Editar el archivo YAML adjunto a los binarios de los nodos
> Esta primera opción tiene la ventaja de que los cambios persisten a la hora de montar y desmontar el nodo y la desventaja de que se tiene que reescribir todo el archivo cada vez que se decida actualizar los binarios.
* Usar variables de entorno a la hora del despliegue
* Especificar los comandos con banderas en el CLI
  
Para las pautas especificas de creación, configuración y despliegue de los nodos en un entorno productivo, refierase a este [link](https://hyperledger-fabric.readthedocs.io/en/latest/deployment_guide_overview.html#creating-a-peer)  
  
  
***
## Despliegue enfocado a DDDAS
Para el proyecto se discutieron varios estilos de arquitectura posibles llegando a dos casos posibles descritos a continuación.  
* Caso 1  
En este primer caso se asume que todos los robots de la flota utilizan solo un proxy y escriben todos los datos a un solo sitio. Siendo este el caso, se requere entonces despliegue de un solo peer para los robots, un peer para la estación y un servicio ordenador.  
![Diagrama Caso 1](https://i.postimg.cc/QddLf5z7/Arquitectura-DDDAS-Caso-1-drawio.png)
* Caso 2  
En este segundo caso se asume que cada robot dispone de su propio proxy. En este caso se requiere entonces un peer por robot, todos conectados al mismo canal con la estación.
![Diagrama Caso 2](https://i.postimg.cc/FsZ5bGTm/Arquitectura-DDDAS-Caso-2-drawio.png)  

En ambos casos, las credenciales y certificados se mantienen constantes ya que se puede modelar el cluster de robots como una organización, usando asi la misma cantidad de CAs en ambos casos. En el caso 1, el peer del cluster tendria más carga al tener que recopilar y ordenar toda la información proviniente del cluster entero. En el caso 2, por contraparte, es el caso extremo en el que se sobrecarga considerablemente más la red y alocando mas recursos en tener una mayor disponibilidad y menor carga a cada peer.  
Es posible (y hasta recomendable) encontrar un punto medio donde no se gaste tantos recursos en reservar una maquina para cada robot y se pueda mantener una alta disponibilidad de los datos al no estar bloqueando las transacciones mediante esperar a que cada robot responda.

## Pruebas

Para las pruebas que se realizaron se utilizó:

* El proyecto test-network de Hyperledger Fabric, este se encuentra en repositorio de tutoriales de Fabric
* Comandos nativos de Linux
* Archivo de ejecición de pruebas


### Paso 1
Desplegar la red de prueba. Estos pasos están descritos en detalle en el tutorial de despliegue de la red de prueba encontrado a [continuación](https://hyperledger-fabric.readthedocs.io/en/latest/test_network.html).
Una vez desplegada la red, es necesario crear un canal y desplegar el chaincode de prueba titulado `asset-transfer-basic`. Este chaincode está escrito en Go, Java y JavaScript. Las pruebas dan resultados bastante similares con diferentes chaincodes. Despues de desplegar el chaincode, se requere configurar las variables de entorno. Este proceso es tambien descrito en el tutorial mencionado previamente.  

### Paso 2
Es necesario generar el archivo de ejecución de pruebas. Este archivo es bastante sencillo ya que solo contiene comandos ejecutables para la red. En el reposirotio se encuentra un script en JavaScript el cual puede generar el archivo con el numero de transacciones que se desee por parametro. Para correr el script se utiliza el comando `node generateTestFile.js x` donde x es el numero de transacciones que se necesite probar.  
Una vez generado el archivo es necesario convertirlo en un ejecutable con el comando `chmod` de la siguiente manera:  
`chmod +x testfile.sh`  
Una vez realizado esto, el archivo es ejecutable por medio del comando `./testfile.sh`

### Paso 3
En una nueva ventana en la maquina virtual se puede correr algun comando de visualización de recursos de la maquina a escogencia personal. Entre los mas utilizados y recomendados para este caso son:
* `top i`
* `mpstat` (requiere instalación) (`mpstat` da solo un snapshot de los recursos, para un stream mas continuo de datos de puede usar `mpstat x y` donde `x` es el intervalo en segundos y `y` el numero de snapshots que se requiere)
* `nmon` (requiere instalación)  

Una vez se tiene el sistema de monitoreo, ya es necesario solo correr el archivo de pruebas el cual crea assets en el ledger en paralelo.