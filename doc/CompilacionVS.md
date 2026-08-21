# Guía de Depuración y Validación - OllamaCopilot

Esta guía describe los pasos necesarios para validar el funcionamiento de la extensión mientras se desarrolla.

## 1. Preparación del Entorno
Antes de ejecutar la extensión, asegúrate de que el código esté compilado correctamente.

1.  Abre la terminal en la raíz del proyecto: `C:\proyectos\vscode\OllamaCopilot`.
2.  Instala las dependencias:
    ```bash
    npm install
    ```
3.  Compila el proyecto (esto genera la carpeta `out` necesaria para el funcionamiento):
    ```bash
    npm run compile
    ```

## 2. Ejecución en Modo de Desarrollo
Para probar la extensión en un entorno aislado sin instalarla permanentemente:

1.  Presiona **F5** en VS Code (o selecciona **Extension1: Run Extension** en la vista de depuración).
2.  Se abrirá una nueva ventana llamada **"Extension Development Host"**. Esta ventana es donde debes realizar las pruebas.

## 3. Pruebas de Funcionalidad (Validación)
En la ventana **Extension Development Host**:

1.  Presiona `Ctrl + Shift + P` (o `Cmd + Shift + P` en macOS).
2.  Escribe y selecciona el comando: `ollamaCopilot.fetch`.
3.  Ingresa un texto en el cuadro de entrada (ejemplo: *"Hola, ¿cómo estás?"*).
4.  **Validación Exitosa:** Deberías recibir una notificación en la esquina inferior derecha indicando: *"Ollama dice: [Respuesta del modelo]"*.

## 4. Depuración (Debugging)
Si algo no funciona correctamente o el comando no responde:

1.  En la ventana de desarrollo, ve al menú superior: **Ver (View) -> Salida (Output)**.
2.  En el panel de la derecha, selecciona **"Extension Host"** o **"OllamaCopilot"** en el menú desplegable.
3.  Revisa los logs para identificar errores de conexión con el servidor local, errores de sintaxis o problemas con el modelo seleccionado.

## 5. Verificación de Configuración
Puedes verificar que las opciones de configuración están cargadas correctamente:
1.  Ve a **Archivo -> Preferencias -> Configuración**.
2.  Busca **"OllamaCopilot"**.
3.  Verifica que la URL del servidor y el nombre del modelo coincidan con tus ajustes locales.
