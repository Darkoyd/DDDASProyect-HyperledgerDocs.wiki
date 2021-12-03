En esta sección, se explican varios conceptos que valen la pena ser resaltados y serán utilizados a lo largo del proyecto.

## Hyperledger
En esta seccion se encuentran los conceptos centrales de la herramienta de blockchain, Hyperledger.


***


### Hyperledger
> Hyperledger es un multiproyecto de fuente abierta auspiciado por la fundación Linux. Estos proyectos son enfocados en redes de grado empresarial centradas en blockchain.
### Fabric
> Hyperledger Fabric es un proyecto puntual de Hyperledger el cual consiste en un framework modular para montar redes y aplicaciones sobre una arquitectura robusta y altamente flexible con posibilidades de ser adaptado a casi cualquier caso de uso empresarial. En cuanto a su funcionamiento, cabe resaltar que provee una red para usuarios con permisos. Todo actor en la red debe tener permisos, contrario al uso mas común de la tecnologia de blockchain, la cual es de uso público y abierto. Esto será cubierto con mayor detalle posteriormente.
### Ledger Distribuido
> El nucleo del blockchain se centra en un ledger distribuido el cual registra toda transacción que sucede en la red. Usualmente es descrito el ledger como decentralizado ya que todos los actores guardan localmente una copia de este y todos contribuyen en su creación y mantenimiento. Ademas de esto, las unicas operaciones permitidas en el ledger son lectura y adición. Esto se logra con tecnicas criptograficas con el fin de nunca poder mutar la información del ledger. Esta inmutabilidad permite poder trazar el origen de cada fragmento de información que se adjunta. Puntualmente en Fabric, este ledger se almacena en un sistema de base de datos centrado en CouchDB. Este sistema de base de datos NoSQL, el cual utiliza JSON, permite distribuir una base de datos en un numero variable de maquinas virtuales. Esto ultimo permite que un cluster de maquinas mantenga solo una copia individual del ledger, requiera solo un proceso de autenticación y puedan ejecutar operaciones como una sola entidad.
### Smart Contract
> Para soportar la actualización constante y consistente de información y habilitar una serie de funciones sobre los datos, tales como consultar y hacer transacciones, se utilizan smart contracts. Estos contratos pueden ser escritos para realizar operaciones automaticas y complejas. Dichos contratos, a la hora de ser implementados, reciben el nombre de **Chaincode** y pueden ser escritos en tres lenguajes de programacion dispolibles, siendo estos Java, Node.js y Go.
### Consenso
> El proceso de mantener las transacciones sincronizadas y validas se llama consenso. Las transacciones tienen que ser escritas en el orden en que ocurren. Para esto se requiere que se estableza un orden y métodos de rechazo de transacciones erroneas o fraudulentas. Para el caso de Fabric, este esta diseñaddo para poder escoger consenso de la manera que mejor represente las relaciones entre los actores, desde redes estructuradas fuertemente o conexiones peer to peer.
### Assets
> En el contexto de Fabric, los assets son ya sea bienes tangibles o intangibles los cuales pueden sermodificados utilizando transacciones con chaincode. Estos assets son representados en Fabric como una coleccion de llave-valor, ya sea en binario o en formato JSON con cada cambio de estado siendo registrado en un ledger de **canal**, este ledger será definido en breve. 
### Canal
> Un canal es un overlay de blockchain que existe entre actores permitiendo aislamiento y confidencialidad ante el resto de actores de la red. Un ledger especifico al canal es compartido entre los **peers** del canal y todos los actores que transaccionan deben estar autenticados ante el canal para interactuar con el ledger.
### Peer
> Entidad de red que mantiene una copia del ledger y ejecuta chaincode (usualmente en contenedores) sobre los datos del ledger. Notese que cada peer debe tener manera de autenticación ante el canal. La autenticación y privacidad será discutida más adelante.
### Servicio Ordenador
> Fabric trae un nodo llamado el ordenador el cual ordena transacciones. Este nodo trabaja junto a más nodos identicos para generar el servicio ordenador, esto permite que Fabric trabaje con algoritmos de consenso deterministico ya que es un externo confiable quien arma el bloque, por lo cual cada bloque es final y correcto. Los ledgers no son capaces de bifurcarse. Además de brindar finalidad a los bloques, separar la ejecución de la aprobación (la cual sucede en los peers) del ordenador trae ventajas en rendimiento y escalabilidad.
### Organización
> Tambien conocidos como miembros, las organizaciónes son invitadas a participar en una red de blockchain por un proveedor de red de blockchain. Una organización se une mediante agregar su MSP a la red. Este MSP define como otros miembros de la red pueden verificar que las firmas fueron generadas por una identidad válida avalada por la organización.
### Políticas
> Una politica es, a groso modo, un set de reglas que definen la estructura de como las decisiones son tomadas y como los resultados son satisfechos. De ese modo, las politicas usualmente definen un **quien** y un **que** con respecto a algun acceso o derechos sobre algún asset. Estas politicas son muy similares a las que se usan en el mundo real sobre las propiedades y bienes que tenemos.  
El uso de politicas es una de las cosas que separa a Fabric de otro tipo de blockchains tales como Ethereum o Bitcoin, donde cualquier nodo de la red, sin importar identidad o pertenencia, puede verificar, usar y transaccionar sobre la red.  
El como implementar y escribir politicas se sale del alcance de este documento, para mayor información se puede consultar la documentacion sobre las politicas [aquí](https://hyperledger-fabric.readthedocs.io/en/latest/policies/policies.html)