# Guía de instalación

En esta página encontrarás los pasos necesarios para instalar y probar la extensión de VSCode con soporte de **eyetracker**.

## 📦 Requisitos previos
- [Node.js](https://nodejs.org/) (versión LTS recomendada).
- [Visual Studio Code](https://code.visualstudio.com/).
- Eyetracker compatible con la API definida por el proyecto.
- Git instalado para clonar el repositorio.

## ⚙️ Pasos de instalación
1. **Clonar el repositorio de código**  
   Ejecuta en una terminal:  
   `git clone https://github.com/org/vscode-eyetracker-extension.git`  
   `cd vscode-eyetracker-extension`

2. **Instalar dependencias**  
   En la misma carpeta del proyecto, correr:  
   `npm install`

3. **Compilar la extensión**  
   Para generar el build:  
   `npm run build`

4. **Ejecutar en VSCode**  
   - Abrir la carpeta del proyecto en VSCode.  
   - Presionar `F5` para iniciar la extensión en **modo desarrollo**.  
   - Esto abrirá una nueva ventana de VSCode con la extensión cargada.

## 👀 Configuración del eyetracker
1. Instalar drivers y SDK del eyetracker.  
2. Verificar que el dispositivo sea detectado por el sistema operativo.  
3. Configurar la ruta o API key en el archivo de settings (ejemplo en `settings.json`).  
4. Reiniciar VSCode y probar la extensión.  

## ✅ Verificación
- Si el eyetracker está correctamente conectado, el cursor debería responder a la mirada.  
- Revisar la consola de **VSCode (Output → Extensiones)** en caso de errores.  
