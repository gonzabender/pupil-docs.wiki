# Casos de uso
<img width="456" height="884" alt="image" src="https://github.com/user-attachments/assets/000c7a5c-2688-40c6-bca3-3c1f14a60540" />
<img width="381" height="493" alt="image" src="https://github.com/user-attachments/assets/ecff7e48-5e7e-4145-ba78-e6980f1a63de" />

## Descripcion casos de uso
| **Caso de Uso**                  | **Actores**     | **Descripción**                                                     | **Flujo Principal**                                                                                          |
|-----------------------------------|-----------------|----------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------|
| **Abrir teclado virtual**         | Usuario         | Activa el teclado virtual para escribir sin teclado físico.          | 1. Selecciona “Abrir teclado virtual”.<br>2. La extensión muestra el teclado virtual.                         |
| **Escribir código con teclado virtual** | Usuario, IDE | Permite escribir código usando solo el teclado virtual.              | 1. Usuario presiona teclas en el teclado virtual.<br>2. Extensión envía entradas.<br>3. IDE muestra el código. |
| **Navegar por menús del IDE**     | Usuario, IDE    | Recorre y selecciona opciones de los menús del IDE.                  | 1. Usuario navega con la extensión.<br>2. IDE muestra y permite elegir opciones.                               |
| **Ejecutar atajos**               | Usuario, IDE    | Ejecuta comandos rápidos mediante atajos personalizados.             | 1. Usuario activa un atajo.<br>2. Extensión envía la acción.<br>3. IDE ejecuta (guardar, ejecutar, abrir terminal). |
| **Guardar archivo**               | Usuario, IDE    | Guarda los cambios en el archivo actual del IDE.                     | 1. Usuario ejecuta atajo de guardado.<br>2. IDE guarda el archivo.                                             |
| **Ejecutar código**               | Usuario, IDE    | Compila o ejecuta el código en el IDE.                                | 1. Usuario activa el atajo.<br>2. IDE compila y ejecuta mostrando la salida.                                    |
| **Abrir terminal**                | Usuario, IDE    | Abre la terminal integrada del IDE.                                   | 1. Usuario activa el atajo.<br>2. IDE abre la terminal.                                                        |
| **Personalizar accesibilidad**    | Usuario         | Configura opciones de accesibilidad de la extensión.                 | 1. Usuario abre panel de accesibilidad.<br>2. Ajusta preferencias.<br>3. Extensión guarda cambios.             |
