# Guía de instalación

En esta página encontrarás los pasos necesarios para instalar y probar la extensión de VSCode con soporte de **eyetracker**.

##  Requisitos previos
- [Node.js](https://nodejs.org/) (versión LTS recomendada).
- [Visual Studio Code](https://code.visualstudio.com/).
- Git instalado para clonar el repositorio.

##  Pasos de instalación
1. **Clonar el repositorio de código**  
   Ejecuta en una terminal:  
   `git clone https://github.com/matiasaduco/pupil`  
   `cd pupil`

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

