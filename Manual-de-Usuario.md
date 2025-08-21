# Manual de usuario

Este manual explica cómo utilizar la extensión de VSCode con control por **eyetracker**.

##  Inicio rápido
1. Abre **Visual Studio Code**.  
2. Instala y activa la extensión de **Eyetracker Editor**.  
3. Conecta el eyetracker y verifica que el dispositivo esté funcionando.  
4. Abre o crea un archivo de código (`.js`, `.ts`, `.py`, etc.).  

La extensión modificará el comportamiento del editor para que puedas **escribir y navegar usando la mirada**.

---

## 👁️‍🗨️ Funcionalidades principales

### 1. Navegación con la mirada
- Apunta con la vista hacia una zona del editor.  
- El cursor se posicionará en la línea más cercana.  
- Puedes configurar la **precisión** en los ajustes de la extensión.

### 2. Escritura asistida
- Al fijar la mirada sobre una letra/tecla virtual del teclado en pantalla, se escribe en el editor.  
- Se incluye soporte para **autocompletado de código** gracias a **Monaco Editor**.  
- Las sugerencias aparecen automáticamente mientras escribes.

### 3. Atajos básicos
- **Parpadeo prolongado (1s):** Selección o "click".  
- **Parpadeo rápido (doble):** Abrir menú contextual.  
- **Mirar a los bordes de la pantalla:** Activar comandos de navegación (subir/bajar, mover a inicio/fin).

### 4. Configuración
En **Ajustes de VSCode → Extensiones → Eyetracker Editor** puedes modificar:  
- Sensibilidad del seguimiento ocular.  
- Tiempo de fijación necesario para "click".  
- Activar/desactivar teclado virtual.  
- Idioma del teclado.

---

## 🛠️ Solución de problemas

- **El cursor no se mueve:**  
  Verifica que el eyetracker esté conectado y calibrado.  
- **Retraso en la escritura:**  
  Revisa que no haya procesos pesados en segundo plano y ajusta la sensibilidad.  
- **El teclado virtual no aparece:**  
  Activa la opción desde la configuración de la extensión.  

---

## 📖 Consejos de uso
- Realiza la calibración del eyetracker antes de cada sesión para mayor precisión.  
- Usa el modo **pantalla completa** en VSCode si quieres mejorar la detección.  
- Descansa los ojos periódicamente para evitar fatiga visual.  
