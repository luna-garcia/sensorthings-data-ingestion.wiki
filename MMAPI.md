# Metadatos-MMAPI
***
## ¿Qué es MMAPI?
MMAPI es la capa del sistema encargada de la gestión de metadatos.
Su función principal es definir qué existe en el sistema antes de que se cargue cualquier dato.

En MMAPI se registran, entre otros:

* estaciones
* sensores
* variables
* unidades
* control de calidad
* recursos
* operaciones
* actividades
* programas y datasets

> MMAPI no almacena datos observacionales, sino que define la estructura, las relaciones y el contexto en el que esos datos existirán posteriormente en SensorThings.

##¿Por qué MMAPI es fundamental?

MMAPI es la fuente de verdad de los metadatos del sistema.

Antes de cargar cualquier dato (series temporales, imágenes o ficheros), deben existir en MMAPI:

* el sensor
* la estación
* la variable observada
* la unidad asociada
* las relaciones entre todos ellos

Una vez definidos, estos metadatos se exportan a **SensorThings**, donde se utilizarán para crear los Datastreams y permitir la ingestión de datos.

> Nunca se deben cargar datos directamente sin haber pasado antes por MMAPI.