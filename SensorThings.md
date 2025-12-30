# Datos – SensorThings
***

Esta sección describe el **proceso de ingestión de datos observacionales** en SensorThings una vez que los metadatos han sido definidos y exportados correctamente desde MMAPI.

Aquí se documentan los pasos operativos necesarios para cargar datos en el sistema, sin entrar en aspectos teóricos del estándar SensorThings.

## Visión general del modelo de datos en SensorThings

![Diagrama del modelo de datos en SensorThings](https://github.com/user-attachments/assets/38f0c7d6-28dc-4956-a1f8-f2f2db2fb990)

El diagrama anterior muestra el modelo de datos utilizado en SensorThings para el almacenamiento de observaciones y su relación con los distintos elementos del sistema.

En este modelo:

- los **sensores** y las **propiedades observadas** se agrupan en **datastreams**,
- los **datastreams** contienen las **observaciones**,
- cada observación está asociada a un instante temporal y a una *Feature of Interest*,
- las observaciones se almacenan finalmente en la base de datos (TimescaleDB).

El objetivo de este diagrama es proporcionar una **visión global de cómo se estructuran los datos una vez cargados**, no describir en detalle cada entidad del estándar SensorThings.

> A partir de este punto, la documentación se centra en los procesos de carga de datos y en los scripts utilizados para insertar observaciones y ficheros en el sistema.

## Requisitos previos

Antes de cargar cualquier dato, deben cumplirse **todos** los siguientes requisitos:

1. Los metadatos han sido definidos en MMAPI.
2. Los metadatos han sido cargados con:
```bash
   ./metadata_manager.py --put
```
3. Los metadatos han sido exportados a SensorThings con: 
```bash
   ./metadata_to_sensorthings.py
```
4. Los servicios del sistema están levantados:
```bash
odi up
```
> Si alguno de estos pasos no se ha realizado, la carga de datos fallará o generará inconsistencias.

## Tipos de datos soportados

En el sistema se cargan principalmente dos tipos de datos:

* **Series temporales:** Datos numéricos asociados a un sensor (por ejemplo CTD, sensores ambientales).

* **Imágenes y ficheros:** Archivos asociados a sensores (por ejemplo cámaras).

Cada tipo de dato utiliza un script de carga distinto.

## Carga de series temporales (_bulk_load_data_)

La carga de series temporales se realiza mediante el script 
``` bash
bulk_load_data.py
```

Este script inserta observaciones en SensorThings a partir de ficheros CSV, asociándolas a los _datastreams correspondientes._

### Preparación de los ficheros

Antes de ejecutar la carga:

* Los datos deben estar en formato CSV.
* El fichero debe contener una columna temporal (timestamp).
* Las columnas de datos deben coincidir con las variables definidas en los metadatos.
* Si el CSV contiene filas adicionales de cabecera o metadatos, deben eliminarse.

### Ejecución del comando
La forma general de ejecutar el script es:
```bash
./bulk_load_data.py [opciones]
```
Se recomienda consultar siempre la ayuda del script:
```bash
./bulk_load_data.py --help
```

### Ejemplo de carga de series temporales:
```bash
./bulk_load_data.py --foi OBSEA /ruta/a/los/datos SENSOR_NAME timeseries --station OBSEA
```
En este comando:

* **--foi** indica la _Feature of Interest_ asociada a los datos.
* **/ruta/a/los/datos** es la ruta donde se encuentran los ficheros CSV.
* **SENSOR_NAME** identifica el sensor asociado a los datos.
* **timeseries** indica el tipo de tabla de destino.
* **--station** indica la estación a la que pertenece el sensor.

### Comprobación de la carga

Tras la ejecución del comando:

* Verificar que las observaciones aparecen en SensorThings.
* Comprobar que los datos son visibles en las herramientas de visualización (por ejemplo Grafana).
* Revisar los logs en caso de error.

## Carga de imágenes y ficheros (_bulk_load_files_)
La carga de imágenes y otros ficheros se realiza mediante el script
``` bash
bulk_load_files.py
```
Este script copia los ficheros al servidor de archivos y registra las referencias correspondientes en SensorThings.

### Preparación de los ficheros

Antes de la carga:

* Los ficheros deben estar organizados según la estructura esperada por el script.
* Los nombres de los archivos deben permitir identificar el sensor y la fecha.
* Las rutas de origen y destino deben ser accesibles desde el sistema.

### Ejecución del comando:
```bash
./bulk_load_files.py [opciones]
```
Para ver todas las opciones disponibles:

```bash
./bulk_load_files.py --help
```
### Ejemplo de carga de imágenes y ficheros:
```bash
./bulk_load_files.py --foi OBSEA /ruta/a/imagenes SENSOR_NAME /opt/files/SENSOR_NAME --station OBSEA
```
En este comando:

* **--foi** indica la _Feature of Interest_.
* **/ruta/a/imagenes** es la ruta local donde se encuentran los ficheros.
* **SENSOR_NAME** identifica el sensor.
* **/opt/files/SENSOR_NAME** es la ruta de destino en el servidor de archivos.
* **--station** indica la estación asociada.
> > La ruta `/opt/files` se utiliza en este ejemplo porque la carga se realizó en un entorno local.


### Errores comunes y resolución

Durante la carga de datos pueden aparecer errores habituales.

**Error de permisos de escritura**

Este error suele producirse cuando los directorios han sido creados por otro usuario (por ejemplo root) y el usuario actual no tiene permisos de escritura.

Una solución habitual es cambiar el propietario del directorio afectado:
```bash
sudo chown  usuario:usuario /ruta/al/directorio
```
> Ejemplo:
>```bash
> sudo chown luna:luna /tmp/sta_db_copy/data
>```

**Carga de datos duplicados**

Si se ejecuta el script de carga varias veces sobre los mismos ficheros o sobre el mismo rango temporal, pueden generarse **observaciones duplicadas** en SensorThings.

Antes de repetir una carga, se recomienda:

- verificar si los datos ya existen en SensorThings,
- comprobar el rango temporal de los ficheros que se van a cargar,
- evitar ejecutar el script sobre directorios ya procesados.

La eliminación de datos duplicados no es automática y puede requerir intervención manual.


**Servicios no levantados**

Si los servicios del sistema no están activos, los scripts de carga no funcionarán.

Asegurarse siempre de haber ejecutado previamente:
```bash
odi up
```
Tras corregir los permisos, el comando de carga debe ejecutarse de nuevo.

**Metadatos inconsistentes**

Errores durante la carga de datos pueden deberse a:

* sensores inexistentes
* datastreams duplicados
* variables mal definidas

En estos casos, revisar los metadatos en MMAPI y repetir el proceso de carga y exportación antes de volver a cargar los datos.

## Ideas clave

* La carga de datos depende completamente de los metadatos.
* Ante un error, revisar primero MMAPI antes de modificar los datos.
* Cargar datos sin metadatos correctos puede generar inconsistencias difíciles de corregir.
* Siempre que se modifiquen metadatos, debe repetirse el proceso antes de cargar datos.