# 🛠️ Instrucciones de instalación

Esta guía te explica cómo configurar el proyecto en tu ordenador paso a paso.

---

## 📋 Requisitos previos

Antes de empezar, asegúrate de tener instalado:

| Software | Versión mínima | ¿Cómo verificar? | ¿Dónde descargarlo? |
|----------|---------------|------------------|---------------------|
| **Python** | 3.10+ | `python --version` | [python.org](https://www.python.org/downloads/) |
| **Git** | 2.0+ | `git --version` | [git-scm.com](https://git-scm.com/downloads) |
| **VS Code** | Cualquiera | - | [code.visualstudio.com](https://code.visualstudio.com/) |

---

## 🚀 Instalación paso a paso

### Paso 1: Clonar el repositorio

**¿Qué significa "clonar"?**  
Clonar es descargar una copia completa del proyecto de GitHub a tu ordenador.

```bash
# Abre una terminal y ejecuta:
git clone https://github.com/thebridgeschooldemo/memes-app.git

# Entra en la carpeta del proyecto:
cd memes-app
```

**¿Dónde se descarga?**  
En la carpeta donde estés cuando ejecutes el comando. Por ejemplo, si estás en `~/Documentos`, se creará `~/Documentos/memes-app`.

---

### Paso 2: Crear un entorno virtual (recomendado)

**¿Qué es un entorno virtual?**  
Es una "burbuja" aislada donde instalas las dependencias de este proyecto sin afectar a otros proyectos de Python en tu ordenador.

#### En macOS / Linux:
```bash
# Crear el entorno virtual
python -m venv venv

# Activarlo
source venv/bin/activate

# Verás que tu terminal cambia a algo como:
# (venv) usuario@ordenador:~/memes-app$
```

#### En Windows:
```bash
# Crear el entorno virtual
python -m venv venv

# Activarlo
venv\Scripts\activate

# Verás que tu terminal cambia a algo como:
# (venv) C:\Users\usuario\memes-app>
```

**¿Cómo sé que está activado?**  
Verás `(venv)` al principio de la línea de tu terminal.

**¿Cómo lo desactivo?**  
Ejecuta: `deactivate`

---

### Paso 3: Instalar dependencias

**¿Qué son las dependencias?**  
Son librerías de Python que el proyecto necesita para funcionar. Están listadas en `requirements.txt`.

```bash
# Asegúrate de que el entorno virtual está activado
# Luego ejecuta:
pip install -r requirements.txt
```

**¿Qué se instala?**
- `fastapi` - Framework web para crear la API
- `uvicorn` - Servidor para ejecutar la aplicación
- Otras librerías auxiliares

**¿Cómo verifico que se instaló bien?**
```bash
pip list
# Deberías ver fastapi, uvicorn, etc. en la lista
```

---

### Paso 4: Ejecutar el servidor

```bash
fastapi dev app.py
```

**¿Qué significa cada parte?**
- `fastapi` - El CLI (interfaz de línea de comandos) de FastAPI
- `dev` - Modo desarrollo (con recarga automática cuando guardas cambios)
- `app.py` - El archivo principal de nuestra aplicación

**¿Qué deberías ver?**
```
   FastAPI   Starting development server 🚀

   Searching for package file structure from directories with __init__.py files
   Importing from /ruta/a/tu/proyecto

   module   app
   code     Importing the FastAPI app object from the module

   app      Using import string: app:app
   server   Server started at http://127.0.0.1:8000
   server   Documentation at http://127.0.0.1:8000/docs

   Logs:
   INFO     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
   INFO     Started reloader process
   INFO     Started server process
   INFO     Application startup complete.
```

---

### Paso 5: Verificar que funciona

1. **Abre el navegador** y ve a: http://localhost:8000
2. **Deberías ver** la página de la galería (si el frontend está hecho) o un JSON con mensaje
3. **Prueba la API** en: http://localhost:8000/memes
4. **Documentación automática** en: http://localhost:8000/docs

---

## 🛑 ¿Cómo paro el servidor?

Presiona `Ctrl + C` en la terminal donde está ejecutándose.

---

## 🔧 Configuración de VS Code (recomendado)

### Extensiones útiles

Instala estas extensiones para una mejor experiencia:

| Extensión | ¿Para qué? |
|-----------|------------|
| **Python** | Soporte de Python, autocompletado, debugging |
| **Pylance** | IntelliSense mejorado para Python |
| **Tailwind CSS IntelliSense** | Autocompletado de clases Tailwind |
| **Live Server** | Servidor local para HTML (opcional) |
| **GitLens** | Información de Git mejorada |

### Seleccionar el intérprete de Python

1. Abre VS Code en la carpeta del proyecto
2. Presiona `Cmd + Shift + P` (Mac) o `Ctrl + Shift + P` (Windows)
3. Escribe "Python: Select Interpreter"
4. Selecciona el que dice `./venv/bin/python` o similar

---

## ❌ Solución de problemas comunes

### "python: command not found"
**Causa:** Python no está instalado o no está en el PATH.  
**Solución:** Instala Python desde [python.org](https://www.python.org/downloads/) y marca "Add to PATH" durante la instalación.

### "pip: command not found"
**Causa:** pip no está instalado o no está en el PATH.  
**Solución:** 
```bash
python -m ensurepip --upgrade
```

### "No module named 'fastapi'"
**Causa:** Las dependencias no están instaladas o el entorno virtual no está activado.  
**Solución:** 
1. Activa el entorno virtual
2. Ejecuta `pip install -r requirements.txt`

### "Address already in use"
**Causa:** Ya hay algo usando el puerto 8000.  
**Solución:** 
```bash
# Usa otro puerto
uvicorn app:app --reload --port 8001
```

### "Permission denied" al clonar
**Causa:** No tienes permisos o no has configurado Git con GitHub.  
**Solución:** Usa HTTPS en lugar de SSH, o configura tu SSH key.

---

## 📁 Estructura después de instalar

```
memes-app/
├── venv/                 # ← Entorno virtual (NO subir a Git)
├── app.py
├── requirements.txt
├── database/
├── models/
├── static/
└── ...
```

**Importante:** La carpeta `venv/` NO se sube a GitHub (está en `.gitignore`).

---

## ✅ Lista de verificación

- [ ] Python 3.10+ instalado
- [ ] Git instalado
- [ ] Repositorio clonado
- [ ] Entorno virtual creado y activado
- [ ] Dependencias instaladas
- [ ] Servidor ejecutándose
- [ ] Puedo acceder a http://localhost:8000

---

➡️ **Siguiente paso:** Revisa los [Issues](https://github.com/thebridgeschooldemo/memes-app/issues) y elige una tarea para empezar.

⬅️ **Volver a:** [[📖 Guía de inicio rápido]]
