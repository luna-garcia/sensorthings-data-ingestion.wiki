# _**Visión general del sistema y objetivo de la documentación**_

***

## ¿Qué es esta infraestructura?
Esta documentación describe el funcionamiento de la infraestructura utilizada en el laboratorio para la gestión de metadatos y la ingestión de datos mediante SensorThings API.
El sistema permite:

* Describir de forma estructurada **qué se mide, dónde, cuándo y con qué**
* Cargar datos observacionales (series temporales, imágenes, ficheros)
* Mantener el contexto científico y operativo de los datos (campañas, inmersiones, recursos)

> La infraestructura está pensada para trabajar con datos oceanográficos y ambientales, pero el modelo es extensible a otros contextos.


## ¿Por qué existe esta documentación?

El objetivo principal de esta wiki es **garantizar la continuidad del sistema y de los datos**, independientemente de las personas que estén en el laboratorio en cada momento.
En concreto, esta documentación busca:
- Facilitar que cualquier miembro del lab pueda:
  - Registrar metadatos correctamente
  - Cargar nuevos datos
  - Entender la estructura del sistema
- Asegurar que los datos se puedan seguir subiendo aunque cambie el personal
- Reducir errores en la carga de datos y metadatos

> Esta wiki debe entenderse como un manual operativo, no como un documento teórico.

## Estructura general del sistema
El sistema se divide en dos grandes bloques, que están relacionados pero cumplen funciones distintas:

**Metadatos (MMAPI)**:

Definen qué existe en el sistema antes de que haya datos. Aquí se registran, entre otros:
- estaciones
- sensores
- variables y unidades
- recursos
- operaciones y actividades 

MMAPI es la fuente de verdad de los metadatos.

**Datos (SensorThings)**

Almacenan las observaciones reales:
- series temporales (CTD, sensores ambientales, etc.)
- imágenes y otros ficheros

> Los datos solo pueden cargarse una vez existen los metadatos correspondientes.

## Flujo general de trabajo

El flujo correcto y recomendado es siempre el siguiente:
1. Registrar metadatos en MMAPI
2. Exportar metadatos a SensorThings
3. Cargar los datos (observaciones o ficheros)
4. Verificar que los datos están accesibles

> Nunca se deben cargar datos sin haber registrado antes los metadatos.

