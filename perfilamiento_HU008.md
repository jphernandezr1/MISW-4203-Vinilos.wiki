## Escenario de Prueba Asociar track a Album

Para asegurar la consistencia de los datos, la prueba seguirá la siguiente ruta de navegación:

> Catálogo de Álbumes → Lista de Albumes → Vista detallada de Album -> Agregar Track to Album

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

Marcado con lineas rojas se observa los picos de uso de CPU y memoria, estos picos son causados al cambiar de pantalla.

Similar al perfilamiento de la HU007, hay pequeños picos al realizar inputs.

| ID | Antes | Después | 
| -- | ------ | ------ |  
| 1. | <img width="100%" height="auto" alt="Screenshot 2025-11-29 at 1 31 02 PM" src="https://github.com/user-attachments/assets/f253e588-dd4c-44e7-a7f1-96238ca9a824" /> | <img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/bbf54582-2c64-4cb2-84be-10bfb96914b4" />  |


### Uso de CPU


| ID | Antes | Después | 
| -- | ------ | ------ | 
| 1. | <img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/869656aa-9619-48bd-8ea5-5ca3e68a8549" /> | <img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/52ba554e-f10e-4573-9231-28c3c51c5636" /> |

| ID | AVG Uso de CPU - Antes | AVG Uso de CPU - Después | 
| -- | ------ | ------ | 
| 1. | 1% | 1% | 


### Uso de Memoria

| ID | Antes | Después | 
| -- | ------ | ------ | 
| 1. | <img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/e797fa3b-c9c2-4a6d-8ddd-c433c8a5166f" /> | <img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/f28a03ce-3efb-44b4-a50d-27dff28602aa" /> |

| ID | AVG Uso de Memoria - Antes | AVG Uso de Memoria - Después | 
| -- | ------ | ------ | 
| 1. | 85.1GB | 98.4GB | 
