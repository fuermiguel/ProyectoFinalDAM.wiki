## Terminología

**Node**: Es Una instancia de Couchbase Server arrancada en un servidor fisico, maquina virtual o container. Todos los nodos son identicos. Consiste en los mismos componentes, servicios y provee de los mismos interfaces.

**Cluster**: Un clúster es una colección de nodos a los que se accede y se gestiona como un solo grupo. Cada nodo es un socio igual en la organización del clúster para proporcionar facilidades tales como información operacional (supervisión) o gestión de la pertenencia a clústeres de nodos y la salud de los nodos.

Los clusters son escalables. Puede expandir un clúster agregando nuevos nodos y reduciendo un clúster quitando nodos.

El Administrador de clústeres es el componente principal que orquesta las operaciones de nivel de clúster. 

**Bucket**: Un bucket es un contenedor lógico para un conjunto de elementos relacionados, como pares de valores clave o documentos. **Los cubos son similares a las bases de datos en las bases de datos relacionales**. Proporcionan un recurso de administración de recursos para el grupo de datos que contienen. Las aplicaciones pueden utilizar uno o más cubos para almacenar sus datos. A través de la configuración, los buckets proporcionan segregación a lo largo de los siguientes límites:

-     Administración de caché e IO
-     Autenticación
-     Replicación y replicación cruzada de datacenter (XDCR)
-     Indexación y vistas

