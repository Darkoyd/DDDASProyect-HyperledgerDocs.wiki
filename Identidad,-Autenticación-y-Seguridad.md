En esta sección se discuten todos los aspectos relevantes a seguridad, identidad de actores, integridad de la información y confidencialidad que existe en Hyperledger Fabric y debe tenerse en cuenta a la hora de desplegar una red.  


### ¿Qué es identidad?
Los diferentes actores en una red de blockchain incluyen peers, servicios ordenadores, aplicaciónes de cliente, administradores y más. Cada actor tiene una identidad encapsulada en un certificado digital [X.509](https://es.wikipedia.org/wiki/X.509). Estas identidades son relevantes ya que estan ligadas a los permisos sobre los recursos y acceso a la información que cada actor puede llegar a tener.  
Adicional a esto, Fabric usa atributos adicionales para para determinar permisos y agrupa la identidad y estos atributos bajo el nombre de **principal**.
Un principal es justo como ID pero mas flexible ya que puede contener propiedades adicionales del actor tal como la organización a la que pertenece, el rol, o incluso la identidad especifica del actor mismo.  

Para que una identidad sea verificable, debe venir de una autoridad confiable. El **Membership Service Provider (MSP)** es dicha autoridad confiable en Fabric. Mas especificamente, un MSP es un componente que define las reeglas que gobiernan a las identidades validas dentro de la organización. Por defecto, los MSPs implementan el certificado X.509, adoptando una infraestructura tradicional de llaves publicas (PKI).

### PKIs
Una Public Key Infrastructure es una coleccion de tecnologias que proveen conexiones seguras en una red.  
Existen 4 elementos importantes:  
* Certificados Digitales
* Llaves Públicas y Privadas
* Autoridades Certificadas
* Listas de Revocación Certificadas
Se va a profundizar estos elementos en cuanto sea relevante.

### Autoridades Certificadas (CAs)
Fabric provee un componente por defecto para el uso, gestión y generación de CAs llamado Fabric CA. Este componente es un proveedor de CAs capaz de manejar identidades digitales dentro de Fabric los cuales tengan un certificado X.509 válido. Notese que, de ser necesario, se puede utilizar un proveedor de CA distinto al nativo.

### MSPs
Dado que Fabric es basado en redes con permisos, todo participante necesita una manera de probar su identidad ante el resto. Como se explicó previamente, esto se hace mediante una PKI para brindar identidades verificables mediante una cadena de confianza. Para interactuar entonces con la red, un miembro necesita:
1. Tener una identidad emitida por un CA confiable dentro de la red
2. Unirse a una organización que sea reconocida en la red. El MSP es como la identidad se asocia a la organización. Una suscripcion es lograda mediante agregar la llave publica del miembro al MSP de la organización.
3. Agregar el MSP al canal.
4. Asegurarse de que el MSP esté incluido en las politicas de la red. 

Pese al nombre, un MSP no provee nada. La implementación de un MSP es un set de carpetas que son añadidas a la configuración de la red y es usado para definir una organización tanto internamente (se define quienes administran la organización) como externamente (se permite que otras organizaciónes verifiquen que el miembro tiene autoridad para hacer lo que intenta). Mientras el CA genera certificados, el MSP contiene la lista de las identidades permitidas.  
Un MSP va mas allá de solo listar quien tiene acceso. Es tambien trabajo del MSP convertir identidades en roles al identificar privililegios que tiene el actor en el nodo o canal. Notese que, si se usa Fabric CA, un rol de admin, peer, cliente, ordenador o miembro debe ser asociado al usuario. Adicional a esto, el MSP puede permitir la identificacion de una lista de identidades que pueden ser revocadas.  
Existen dos dominios que puede tener un MSP dentro de una red.
* Localmente en el nodo de un actor (MSP local)
* En la configuración de un canal (MSP de canal)
La diferencia clave no esta en el funcionamiento sino en el scope que tienen.
