# Metadatos-MMAPI
***
## Visión general del modelo de metadatos

![Diagrama del modelo de metadatos MMAPI](https://github.com/user-attachments/assets/e6b2bddc-d049-49db-b3f1-12447657e9da)

El diagrama anterior representa el modelo de metadatos utilizado en MMAPI y las relaciones principales entre sus entidades.

El modelo cubre distintos aspectos del sistema, entre ellos:

- la descripción instrumental (sensores, variables, unidades),
- la organización espacial (estaciones y localizaciones),
- y el contexto operativo (recursos, operaciones y actividades).

El objetivo del diagrama es ofrecer una **visión global del modelo**, no describir cada entidad en detalle.

> A partir de este punto, la sección se centra únicamente en los elementos relevantes para el flujo de ingestión de datos, en particular **las operaciones y las actividades**.


## Alcance de esta sección
Esta sección no pretende describir en detalle el modelo completo de metadatos de MMAPI.

Aquí se describe únicamente el **uso de MMAPI en el flujo operativo de ingestión de datos**, centrándose en:

* operaciones
* actividades
* su relación con los datos
* los pasos necesarios antes de pasar a la carga de datos

> MMAPI no almacena datos observacionales, sino que define la estructura, las relaciones y el contexto en el que esos datos existirán posteriormente en SensorThings.

## Operaciones y actividades en MMAPI

En el modelo utilizado, **las operaciones y las actividades no son equivalentes** y cumplen funciones distintas.

### Operaciones

Las operaciones representan un **marco general** en el que se desarrollan acciones relacionadas con la adquisición de datos, por ejemplo:

- campañas  
- proyectos  
- periodos de trabajo concretos  

> No es obligatorio que una operación tenga actividades asociadas.

Esto permite:

- registrar campañas incompletas  
- documentar operaciones históricas  
- mantener coherencia temporal y organizativa aunque no se disponga de toda la información  


### Actividades

Las actividades representan **acciones concretas** realizadas dentro de una operación, por ejemplo:

- despliegue de un instrumento  
- recuperación de un sensor  

Una operación puede:

- no tener ninguna actividad  
- tener una o varias actividades asociadas  

> El registro detallado de actividades se describe en una guía específica y no se desarrolla en esta documentación.


## Carga de metadatos y paso a SensorThings

Una vez definidas las operaciones (y las actividades, si procede), los metadatos deben cargarse en el sistema antes de pasar a la ingestión de datos.

> Antes de ejecutar cualquier comando relacionado con MMAPI es imprescindible que los servicios del sistema estén levantados.
>
> En particular, debe haberse ejecutado previamente:
>
> ```bash
> odi up
> ```
>
> Sin los servicios activos, los comandos de carga y exportación de metadatos no funcionarán.


### Carga de todos los metadatos

```bash
./metadata_manager.py --put 
```


### Exportación de metadatos a SensorThings

Una vez cargados los metadatos en MMAPI, es necesario exportarlos a SensorThings para que la estructura de datos quede disponible para la ingestión de observaciones.

Este proceso crea o actualiza en SensorThings las entidades necesarias (Things, Sensors, Datastreams, etc.) a partir de los metadatos definidos en MMAPI.

Para realizar la exportación se utiliza el siguiente comando:

```bash
./metadata_to_sensorthings.py
```
> Este paso es obligatorio y debe ejecutarse siempre después de:
> ```bash
>./metadata_manager.py --put
> ```
>