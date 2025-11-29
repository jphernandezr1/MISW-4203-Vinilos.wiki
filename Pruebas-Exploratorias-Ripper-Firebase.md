
## Resultados de prueba de exploración con Firebase Test Lab


Se ejecutaron pruebas de **exploración automatizada** (o *RoboTest*) en la aplicación **Vinyls** utilizando **Firebase Test Lab**.

* **Dispositivo de Prueba:** Google Pixel 5
* **Versión de Android:** API Level 30 (Android 11)

A continuación, se adjuntan las capturas de pantalla que documentan el recorrido y los resultados obtenidos durante la ejecución.

<img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/b581e244-5680-4f7e-b8a2-f6b867270a05" />


### Gráfico de rastreo

<img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/df43b5b2-cf09-46d9-ab33-b56d6ca540d6" />


### Gráfica de rendimiento

Se observa en la siguiente imagen que demora mas de dos segundos en mostrar la primera pantalla, y unos picos en uso de cpu al inicio.

Se entiende que estos pico de uso de cpu, son causados por los llamados a la API.

<img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/47edc876-0c3d-4a67-bcca-d50dd8f1c396" />

### Accesibilidad

En cuanto a la accesibilidad, las pruebas realizadas con Firebase Test Lab detectaron 9 problemas menores.

Estos hallazgos estuvieron todos relacionados con el contraste de color, específicamente:

Contraste bajo entre el color del texto y el color de fondo en diversos componentes de la interfaz.

<img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/91ef9a2e-3f36-4123-9be4-478a4c743539" />

Este tipo de problemas afecta directamente la legibilidad para usuarios con deficiencias visuales o para cualquier usuario que utilice la aplicación en condiciones de mucha luz solar.