Guía rápida: entorno virtual para el proyecto

1) Entorno virtual creado fuera de la carpeta del proyecto (ruta corta):
   - `C:\venv_proyecto2`

2) Activar el entorno en PowerShell (desde cualquier carpeta):
   - `C:\venv_proyecto2\Scripts\Activate.ps1`
   - Si prefieres un entorno local en la raíz del proyecto: `python -m venv .venv` y activar con `.\.venv\Scripts\Activate.ps1`.

3) Instalar dependencias (ya intentado desde `requirements.txt`):
   - `pip install -r requirements.txt`

4) Usar Jupyter con este entorno:
   - (opcional) registrar kernel: `python -m ipykernel install --user --name=proyecto_sueno --display-name "Proyecto Sueno"`
   - Iniciar Jupyter Notebook: `jupyter notebook` o `jupyter lab`

5) Notas y soluciones a problemas:
   - Si la instalación falla por rutas largas en Windows, hay 2 opciones:
     a) Habilitar Windows Long Path (se requiere privilegios de administrador). Más info: https://pip.pypa.io/warnings/enable-long-paths
     b) Crear el venv en una ruta corta (ej. `C:\venv_proyecto2`) — ya se creó y se instalaron las dependencias exitosamente allí.
   - Añadí `.gitignore` para excluir el entorno (`.venv/`) y checkpoints de Jupyter.

6) Archivos añadidos:
   - `requirements.txt` (dependencias)
   - `.gitignore` (exclusiones)
   - `README_ENV_SETUP.md` (esta guía)

Si quieres, puedo:
- Registrar el kernel automáticamente en este entorno (`ipykernel install`).
- Mover el entorno dentro del proyecto (y volver a intentar instalación) si prefieres todo en la misma carpeta.
- Generar un `environment.yml` para Conda en lugar de `requirements.txt`.

8) Uso sugerido dentro del notebook:
   - Abre `feature_engineering.ipynb` y ejecuta la primera celda (validación/instalación) antes de ejecutar cualquier otra celda. La primera celda comprueba `sys.executable` y, si es necesario, instala `scikit-learn` en el entorno del kernel actual.
   - Asegúrate de seleccionar el kernel `Proyecto Sueno` usando la barra de kernel de Jupyter o `Python: Select Interpreter` en VSCode.
   - Si la primera celda instala paquetes, reinicia el kernel (Kernel → Restart Kernel en Jupyter) y vuelve a ejecutar las celdas para evitar errores de importación.
