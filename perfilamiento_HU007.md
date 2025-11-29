## Escenario de Prueba Creación de Albumes

Para asegurar la consistencia de los datos, la prueba seguirá la siguiente ruta de navegación:

> Catálogo de Álbumes → Lista Albumes → Crear Album -> Lista Albumes

### Metodología

Las métricas principales que se obtendrán son:

1.  Consumo de Memoria
1.  Uso de CPU

### Dispositivos y Especificaciones

Se utilizaron los siguientes dispositivos físicos para la recolección de datos:

ID Dispositivo | Marca / Modelo | Memoria RAM | Sistema Operativo | CPU | Batería
-- | -- | -- | -- | -- | --
1 | Nokia G50 | 4 GB | Android 11 | Qualcomm Snapdragon 480  | 5000 mAh

## Comprender Resultados Obtenidos

### Comportamiento General de la vista de inicio (Catalogo de Albumes)

EN el comportamiento general se marca con lineas rojas los picos de uso de cpu y memoria que se deben a los cambios de pantalla.

También hay pequeños incrementos al realizar inputs de teclado al rellenar los campos para crear el album.

| ID | Antes | Después | 
| -- | ------ | ------ |  
| 1. | <img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/0dfb0bc4-c5b0-40b2-a7ad-03f53cdf5a5f" /> | <img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/efc68c8d-a724-45d3-b7ae-067448c436da" />
 |


### Uso de CPU


| ID | Antes | Después | 
| -- | ------ | ------ | 
| 1. | <img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/4ea5add4-ca19-4cd3-b244-1f09083e97f3" /> | <img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/ce61102d-4aa1-419f-9f5a-8c6ec9437898" /> |

| ID | AVG Uso de CPU - Antes | AVG Uso de CPU - Después | 
| -- | ------ | ------ | 
| 1. | 1% | 1% | 


### Uso de Memoria

| ID | Antes | Después | 
| -- | ------ | ------ | 
| 1. | <img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/7d315042-98a9-4183-bb55-56ff97a606b4" />  | <img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/ab61b790-fa40-41cb-ada5-1c38ccd04ad0" />
 |

| ID | AVG Uso de Memoria - Antes | AVG Uso de Memoria - Después | 
| -- | ------ | ------ | 
| 1. | 84.9GB | 90 GB | 
 