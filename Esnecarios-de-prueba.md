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