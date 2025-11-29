## Escenario de Prueba Asociar track a Album

Para asegurar la consistencia de los datos, la prueba seguirá la siguiente ruta de navegación:

> Catálogo de Álbumes → Lista de Albumes → Vista detallada de Album -> Agregar Track to Album

### Metodología

Las métricas principales que se obtendrán son:

1.  Consumo de Memoria
1.  Consumo de Energía
1.  Uso de CPU

### Dispositivos y Especificaciones

Se utilizaron los siguientes dispositivos físicos para la recolección de datos:

ID Dispositivo | Marca / Modelo | Memoria RAM | Sistema Operativo | CPU | Batería
-- | -- | -- | -- | -- | --
1 | Nokia G50 | 4 GB | Android 11 | Qualcomm Snapdragon 480  | 5000 mAh

## Comprender Resultados Obtenidos

### Comportamiento General de la vista de inicio (Catalogo de Albumes)

| ID | Antes | Después | 
| -- | ------ | ------ |  
| 1. |  |  |


### Uso de CPU

Marcado con lineas rojas se observa los picos de uso de CPU, estos picos son causados al cambiar de pantalla.

| ID | Antes | Después | 
| -- | ------ | ------ | 
| 1. |  |  |

| ID | AVG Uso de CPU - Antes | AVG Uso de CPU - Después | 
| -- | ------ | ------ | 
| 1. |  |  | 
| 1. |  |  | 


Es notable que después de la implementación de micro optimizaciones también optimiza el uso de CPU. Esta reducción se atribuye a dos factores clave:

1.  Una disminución en el número de invocaciones a métodos.
1.  La eliminación de librerías que no estaban en uso.

### Uso de Memoria

| ID | Antes | Después | 
| -- | ------ | ------ | 
| 1. |  |  |

| ID | AVG Uso de Memoria - Antes | AVG Uso de Memoria - Después | 
| -- | ------ | ------ | 
| 1. |  |  | 
| 1. |  |  | 
