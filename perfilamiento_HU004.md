## Escenario de Prueba Detalle de Artista

Para asegurar la consistencia de los datos, la prueba seguirá la siguiente ruta de navegación:

> Catálogo de Álbumes → Lista de Artistas → Vista detallada de Artista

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
| 1. | <img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/e6f81fa8-98d3-48e9-a07e-bfe4e0cfbbe4" /> | <img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/1823b108-8ae2-40a7-bff1-22e3cecb1a5d" /> |


### Uso de CPU

Se observa picos de uso de CPU que no superan el 3%, los cuales se dan al cambiar de pantalla.

| ID | Antes | Después | 
| -- | ------ | ------ | 
| 1. | <img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/170c1beb-ae7a-493d-8513-e9b1cc3cb176" /> | <img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/673b4d24-d6af-41fa-a016-a24c2e688ab4" />
 |

| ID | AVG Uso de CPU - Antes | AVG Uso de CPU - Después | 
| -- | ------ | ------ | 
| 1. | 1% | 1% | 


### Uso de Memoria

En cuanto a uso de memoria se notan picos de hasta 88MB

| ID | Antes | Después | 
| -- | ------ | ------ | 
| 1. | <img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/2eb45c4f-fbd7-4030-97d7-4bf2abaf4230" /> | <img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/f0333b0c-72f2-475f-89e7-b8b60171c3b4" />
 |

| ID | AVG Uso de Memoria - Antes | AVG Uso de Memoria - Después | 
| -- | ------ | ------ | 
| 1. | 86GB | 87GB | 

