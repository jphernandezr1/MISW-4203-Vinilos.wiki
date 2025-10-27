# HU003 – Consultar listado de artistas

**Descripción:**  
Como usuario visitante quiero ver el listado de artistas para escoger los que más me interesan.

---

## Escenario 1: Visualización del listado de artistas

**Objetivo:**  
Verificar que al ingresar a la pantalla se muestren correctamente los artistas disponibles.

**Precondiciones:**  
Existen artistas registrados en el sistema.

**Pasos:**  
1. Ingresar a la opción “Artistas” desde el menú principal.  
2. Observar la lista que se despliega en pantalla.

**Resultado esperado:**  
- Se muestran los artistas disponibles con su **nombre**, **imagen representativa** y **género musical**.  
- Si no hay artistas registrados, debe aparecer el mensaje: “No hay artistas disponibles en este momento”.

**Casos de aceptación:**  
- Cada artista tiene nombre y foto visible.  
- El sistema no presenta errores al cargar la lista.  
- Si la lista está vacía, se muestra el mensaje de estado vacío.

---

## Escenario 2: Navegación al detalle de un artista

**Objetivo:**  
Comprobar que el usuario pueda acceder al detalle de un artista desde el listado.

**Precondiciones:**  
Existen artistas registrados con información detallada asociada.

**Pasos:**  
1. Ingresar a la vista de “Listado de artistas”.  
2. Hacer clic en el nombre o la imagen de uno de los artistas.

**Resultado esperado:**  
- El sistema abre la vista de detalle del artista seleccionado (HU004).  
- La información del artista se muestra correctamente.

**Casos de aceptación:**  
- El clic sobre cualquier artista dirige a su pantalla de detalle.  
- La navegación es fluida y sin errores.  
- Se mantiene la consistencia visual entre pantallas.

---

## Escenario 3: Actualización dinámica de la lista

**Objetivo:**  
Verificar que, al agregarse un nuevo artista, la lista se actualice sin necesidad de reiniciar la aplicación.

**Precondiciones:**  
Existe al menos un artista en la lista y el sistema permite registrar nuevos artistas.

**Pasos:**  
1. Ingresar al listado de artistas.  
2. Registrar un nuevo artista (mediante la funcionalidad correspondiente).  
3. Regresar a la pantalla de listado.

**Resultado esperado:**  
- El nuevo artista aparece en la lista.  
- No se requiere recargar manualmente la vista.

**Casos de aceptación:**  
- La lista se actualiza dinámicamente o tras una recarga automática.  
- El nuevo artista aparece con su imagen y nombre correctos.  
- No se generan duplicados ni errores de carga.

---

# HU006 – Consultar información detallada de coleccionista

**Descripción:**  
Como usuario visitante quiero ver el detalle de un coleccionista para conocer sus gustos musicales y los álbumes que posee.

---

## Escenario 1: Visualización del perfil del coleccionista

**Objetivo:**  
Verificar que el detalle del coleccionista muestre correctamente su información básica.

**Precondiciones:**  
Existe al menos un coleccionista registrado en el sistema.

**Pasos:**  
1. Ingresar al listado de coleccionistas.  
2. Seleccionar un coleccionista para ver su información detallada.

**Resultado esperado:**  
- Se muestra el **nombre**, **foto o ucono**, **ciudad o país**, y una **breve descripción** del coleccionista.  

**Casos de aceptación:**  
- El perfil carga sin errores ni demoras.  
- La imagen o icono se visualiza correctamente.  
- Los datos corresponden al coleccionista seleccionado.

---

## Escenario 2: Visualización de los álbumes del coleccionista

**Objetivo:**  
Verificar que el sistema muestre los álbumes asociados al coleccionista seleccionado.

**Precondiciones:**  
El coleccionista tiene álbumes registrados en su colección.

**Pasos:**  
1. Ingresar al detalle de un coleccionista.  
2. Desplazarse hacia la sección “Álbumes”.  

**Resultado esperado:**  
- Se listan los álbumes que pertenecen al coleccionista, mostrando su **portada**, **nombre** y **artista**.  
- Al hacer clic sobre un álbum, se abre su **pantalla de detalle**.

**Casos de aceptación:**  
- Todos los álbumes registrados se visualizan correctamente.  
- El clic sobre un álbum redirige a su vista de detalle (HU002).  
- No se presentan álbumes repetidos ni vacíos.

---

## Escenario 3: Mensaje de estado cuando no hay álbumes

**Objetivo:**  
Comprobar que el sistema informe correctamente cuando un coleccionista no tiene álbumes en su colección.

**Precondiciones:**  
Existe un coleccionista sin álbumes registrados.

**Pasos:**  
1. Ingresar al detalle del coleccionista sin álbumes.  

**Resultado esperado:**  
- Se muestra el mensaje: “Este coleccionista aún no tiene álbumes en su colección.”  
- No aparece ningún espacio vacío o error visual.

**Casos de aceptación:**  
- El mensaje se muestra centrado y legible.  
- No se muestran rejillas vacías ni elementos erróneos.  
- La aplicación permanece estable y permite volver al listado de coleccionistas.



#  HU007 – Crear un álbum

**Descripción:**  
Como **coleccionista**, quiero **agregar un álbum al listado** para **ampliar mi colección musical**.

---

## Escenario 1: Registro exitoso de un álbum

**Objetivo:**  
Verificar que el sistema permita crear un nuevo álbum cuando todos los campos obligatorios se completan correctamente.

**Precondiciones:**  
- El coleccionista tiene una sesión activa.  
- El sistema cuenta con un formulario de creación de álbum.  

**Pasos:**  
1. Ingresar a la opción “Crear álbum” desde el menú o perfil del coleccionista.  
2. Completar los campos: **nombre**, **artista**, **año**, **género** y **portada**.  
3. Hacer clic en el botón **Guardar**.

**Resultado esperado:**  
- El álbum se registra correctamente en el sistema.  
- Se muestra un mensaje de confirmación:  
  > “Álbum creado exitosamente.”  
- El nuevo álbum aparece en el listado general de álbumes.

**Casos de aceptación:**  
- Todos los campos ingresados se guardan correctamente.  
- El mensaje de éxito se visualiza claramente.  
- El álbum se visualiza inmediatamente en la lista.

---

##  Escenario 2: Validación de campos obligatorios

**Objetivo:**  
Comprobar que el sistema muestre mensajes de error cuando se intenta guardar un álbum sin completar los campos requeridos.

**Precondiciones:**  
El usuario accede al formulario de creación de álbum.

**Pasos:**  
1. Ingresar a la vista “Crear álbum”.  
2. Dejar uno o más campos obligatorios vacíos.  
3. Hacer clic en **Guardar**.

**Resultado esperado:**  
- El sistema no permite guardar el álbum.  
- Se muestra un mensaje de error, por ejemplo:  
  > “Por favor, complete todos los campos obligatorios.”

**Casos de aceptación:**  
- Los mensajes de error son claros y específicos.  
- El usuario puede corregir los datos y volver a intentar.  
- No se crea ningún registro incompleto.

---

##  Escenario 3: Prevención de álbumes duplicados

**Objetivo:**  
Verificar que el sistema no permita crear un álbum con el mismo nombre y artista que uno existente.

**Precondiciones:**  
Existe en el sistema un álbum registrado con el mismo **nombre** y **artista**.

**Pasos:**  
1. Ingresar a “Crear álbum”.  
2. Introducir los mismos datos de nombre y artista que un álbum existente.  
3. Hacer clic en **Guardar**.

**Resultado esperado:**  
- El sistema rechaza la creación del álbum duplicado.  
- Se muestra un mensaje de advertencia, por ejemplo:  
  > “Ya existe un álbum con este nombre y artista.”

**Casos de aceptación:**  
- No se permite guardar duplicados.  
- Los datos previos del formulario permanecen visibles para su corrección.  
- El mensaje de error es claro y visible.

# HU008 – Asociar tracks con un álbum

**Descripción:**  
Como **coleccionista**, quiero **agregar tracks a un álbum** para **actualizar el catálogo y detallar la información musical de mi colección.**

---

## Escenario 1: Adición exitosa de tracks a un álbum

**Objetivo:**  
Verificar que el sistema permita asociar uno o varios tracks a un álbum existente.

**Precondiciones:**  
- Existen álbumes registrados en el sistema.  
- El usuario tiene acceso a la opción “Agregar tracks”.

**Pasos:**  
1. Seleccionar un álbum del listado.  
2. Ingresar a la opción “Agregar tracks”.  
3. Completar los campos: **título**, **duración** y **número de pista**.  
4. Hacer clic en **Guardar**.

**Resultado esperado:**  
- Los tracks se asocian correctamente al álbum.  
- Se muestra un mensaje de confirmación:  
  > “Tracks agregados correctamente al álbum.”  
- Los tracks aparecen en la sección de detalle del álbum.

**Casos de aceptación:**  
- Cada track muestra su título, duración y número.  
- Los datos quedan guardados correctamente.  
- Se actualiza la lista de tracks del álbum sin errores.

---

## Escenario 2: Prevención de tracks duplicados

**Objetivo:**  
Comprobar que el sistema no permita agregar tracks con el mismo título o número de pista dentro del mismo álbum.

**Precondiciones:**  
El álbum seleccionado ya contiene al menos un track registrado.

**Pasos:**  
1. Intentar agregar un nuevo track con el mismo **título** o **número de pista** que otro existente en el mismo álbum.  
2. Hacer clic en **Guardar**.

**Resultado esperado:**  
- El sistema impide la creación del track duplicado.  
- Se muestra un mensaje de error:  
  > “Ya existe un track con ese título o número de pista en este álbum.”

**Casos de aceptación:**  
- No se registran duplicados.  
- El mensaje de error es claro.  
- La interfaz sigue disponible para corrección.

---

## Escenario 3: Manejo de errores o datos incompletos

**Objetivo:**  
Verificar que el sistema gestione adecuadamente errores o campos vacíos al agregar tracks.

**Precondiciones:**  
El usuario está en la vista “Agregar tracks”.

**Pasos:**  
1. Dejar uno o más campos sin completar.  
2. Hacer clic en **Guardar**.

**Resultado esperado:**  
- El sistema muestra un mensaje de validación:  
  > “Complete todos los campos antes de continuar.”  
- No se guarda ningún track.

**Casos de aceptación:**  
- Los mensajes de validación se muestran en el mismo formulario.  
- No se alteran los datos ya ingresados.  
- El sistema no presenta fallas.

---

## 🎧 Escenario 4: Visualización de tracks en el detalle del álbum

**Objetivo:**  
Comprobar que los tracks asociados se muestren correctamente dentro del detalle del álbum.

**Precondiciones:**  
El álbum tiene tracks previamente registrados.

**Pasos:**  
1. Ingresar a la vista de detalle de un álbum.  
2. Observar la sección “Tracks”.

**Resultado esperado:**  
- Se listan todos los tracks asociados, mostrando su **número**, **título** y **duración**.  
- La vista no presenta errores ni espacios vacíos.

**Casos de aceptación:**  
- La lista refleja los datos almacenados.  
- Se mantiene la consistencia visual con el resto de la aplicación.  
- El usuario puede regresar fácilmente al listado de álbumes.
