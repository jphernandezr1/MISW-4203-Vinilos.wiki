## Introducción

Para esta prueba de perfilamiento, se medirá el uso de recursos y el desempeño general de la aplicación. El objetivo es obtener datos y gráficas que sean comparables tanto entre sí como entre diferentes Sprints de desarrollo.

### Escenario de Prueba

Para asegurar la consistencia de los datos, la prueba seguirá la siguiente ruta de navegación:

> Catálogo de Álbumes → Lista de Collectors → Vista detallada de Collector

### Metodología

La navegación se realizará en tres dispositivos físicos utilizando la opción "Profile 'app' with complete data" de Android Studio.

Las métricas principales que se obtendrán son:

1.  Consumo de Memoria
1.  Consumo de Energía
1.  Uso de CPU

### Dispositivos y Especificaciones

Se utilizaron los siguientes dispositivos físicos para la recolección de datos:

ID Dispositivo | Marca / Modelo | Memoria RAM | Sistema Operativo | CPU | Batería
-- | -- | -- | -- | -- | --
1 | Nokia G50 | 4 GB | Android 11 | Qualcomm Snapdragon 480  | 5000 mAh
2 | Xiaomi Poco X7 Pr | 8 GB | Android 12 |  MediaTek Dimensity 8400 | 6000 mAh
## Comprender Resultados Obtenidos

### Comportamiento General de la vista de inicio (Catalogo de Albumes)

| ID | Antes | Después | 
| -- | ------ | ------ |  
| 1. | <img width="auto" height="500" alt="image" src="https://github.com/user-attachments/assets/2afe0279-64bb-4011-991d-cfa1276db9cc" /> | <img width="100%" height="500" alt="image" src="https://github.com/user-attachments/assets/e168f0d8-9c58-477f-8f21-4fcd6c5f1bf1" /> |


### Uso de CPU

Marcado con lineas rojas se observa los picos de uso de CPU, estos picos son causados al cambiar de pantalla.

| ID | Antes | Después | 
| -- | ------ | ------ | 
| 1. | <img width="1410" height="147" alt="Screenshot 2025-11-15 at 9 29 30 PM" src="https://github.com/user-attachments/assets/3766f372-dbcd-4cf1-94b7-f5e4c33b9ba6" /> | <img width="2375" height="175" alt="image" src="https://github.com/user-attachments/assets/ce253ea9-b48d-4f12-bdd3-9655158d8e9e" /> |

| ID | AVG Uso de CPU - Antes | AVG Uso de CPU - Después | 
| -- | ------ | ------ | 
| 1. | 4%  | 1 % | 
| 1. | 5%  | 1 % | 


Es notable que después de la implementación de micro optimizaciones también optimiza el uso de CPU. Esta reducción se atribuye a dos factores clave:

1.  Una disminución en el número de invocaciones a métodos.
1.  La eliminación de librerías que no estaban en uso.

### Uso de Memoria

| ID | Antes | Después | 
| -- | ------ | ------ | 
| 1. | <img width="2253" height="551" alt="image" src="https://github.com/user-attachments/assets/5c4613ce-64fe-4e68-86fd-b3e83bbf3f5c" /> | <img width="2368" height="432" alt="image" src="https://github.com/user-attachments/assets/15e9563e-6548-421c-9b29-d2ad55c74080" /> |

| ID | AVG Uso de Memoria - Antes | AVG Uso de Memoria - Después | 
| -- | ------ | ------ | 
| 1. | 96 GiB | 98 GiB | 
| 1. | 89 GiB | 92 GiB | 

## Conclusiones del Análisis de Perfilamiento 

Después de realizar las pruebas de perfilamiento comparativo, se establecen las siguientes conclusiones sobre el rendimiento de la aplicación y el impacto de las micro optimizaciones:

### Impacto Directo de las Micro optimizaciones

Mejora de Recursos: Las microoptimizaciones implementadas generaron mejoras medibles en el desempeño, específicamente en el uso de memoria y, de forma ligera,  en el uso de CPU.

### Fragmentación y Comportamiento del Dispositivo

- La gama (o costo) del dispositivo afecta de forma determinante el comportamiento de la aplicación y la experiencia de usuario.

- La fragmentación del ecosistema Android, incluso entre versiones con el mismo código base, es un factor determinante en el comportamiento de la aplicación.

### Limitantes en los Resultados

Algunas optimizaciones clave y medibles (como la implementación de Corrutinas) fueron integradas tempranamente en el proceso de desarrollo. Debido a que el código ya partía de una base funcional y parcialmente optimizada, esto pudo haber mitigado la obtención de mejores resultados  en la etapa de microoptimización final.