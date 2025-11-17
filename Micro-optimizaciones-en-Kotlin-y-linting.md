
## Optimización del Código: Aplicación de Vinilos

Se implementaron varias microoptimizaciones en el código de la aplicación de vinilos con el objetivo de mejorar su rendimiento y limpieza.

A continuación, se detallan las acciones realizadas:

* **Análisis con Android Lint:** Se ejecutó el analizador estático **Android Lint** directamente desde el editor. Esta herramienta fue fundamental para detectar automáticamente código y recursos innecesarios.

Antes:
<img width="1280" height="372" alt="image" src="https://github.com/user-attachments/assets/6559966e-b8bb-45cc-863a-141bf2d0d9da" />

Después:
<img width="1280" height="409" alt="image" src="https://github.com/user-attachments/assets/d1e9d6f0-c44c-455d-a61d-a9a75eeaf61a" />


* **Eliminación de Elementos No Usados:** Como se evidencia en las capturas de pantalla, se procedió a eliminar elementos, `imports` y objetos que estaban declarados pero no se utilizaban en ninguna parte de la aplicación.

**[Link al PR con cambios sugeridos por el Lint](https://github.com/jphernandezr1/MISW-4203-Vinilos/pull/49)**


<img width="1215" height="812" alt="image" src="https://github.com/user-attachments/assets/8ebd6f68-5dac-4c37-8c91-dcf3e64f2311" />


* **Implementacion de Cache**: Se implemento un Cache Manager para evitar multiples llamados a la API, tener respuestas rápidas y eviatar ANRs

    - **[Link al PR para la implementación del Cache](https://github.com/jphernandezr1/MISW-4203-Vinilos/pull/51)**


* **Confirmación de Asincronía (Corrutinas):** Se verifica que la arquitectura del proyecto utiliza **corutinas de Kotlin** desde su concepción. Esto garantiza que las operaciones de larga duración (como llamadas de red o acceso a base de datos) no bloqueen el hilo principal (*main thread*), previniendo errores de tipo ANR (Application Not Responding).

    - **[Link al network config adapter](https://github.com/jphernandezr1/MISW-4203-Vinilos/blob/main/vinyls/app/src/main/java/com/example/vinyls/network/NetworkServiceAdapter.kt)**

**[Link al PR para la implementación del micro optimizaciones generales](https://github.com/jphernandezr1/MISW-4203-Vinilos/pull/50)**
estas incluyen optimizacion para el manejo de estados, y de errores en diferentes lugares de la app, agregar un run time, para manejar la cache, y la memoria con mejor estado.
