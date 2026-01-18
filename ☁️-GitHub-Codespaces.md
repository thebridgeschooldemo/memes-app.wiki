# ☁️ GitHub Codespaces y Dev Containers

¿Sabías que puedes programar **directamente desde el navegador** sin instalar nada en tu ordenador? GitHub ofrece una herramienta llamada **Codespaces** que te permite hacerlo.

---

## 🤔 ¿Qué es GitHub Codespaces?

GitHub Codespaces es un **entorno de desarrollo en la nube**. Es como tener VS Code funcionando en un servidor de GitHub, accesible desde tu navegador.

### Ventajas principales

| ✅ Ventaja | Descripción |
|-----------|-------------|
| **Sin instalación** | No necesitas instalar Python, Git, ni nada en tu ordenador |
| **Listo para usar** | El entorno viene preconfigurado |
| **Desde cualquier lugar** | Solo necesitas un navegador y conexión a internet |
| **GitHub Copilot incluido** | Ya viene instalado y activado |
| **Sincronizado con GitHub** | Tus cambios se guardan automáticamente |

### ¿Cómo funciona?

```
Tu navegador  →  GitHub Codespaces (servidor en la nube)  →  Tu repositorio
     ↓                        ↓                                    ↓
  VS Code Web           Ejecuta tu código                   Guarda cambios
```

---

## 💰 ¿Es gratis?

**¡Sí!** Con tu cuenta gratuita de GitHub tienes:

| Recurso | Cantidad mensual |
|---------|------------------|
| **Core hours** | 120 horas |
| **Almacenamiento** | 15 GB |

### ¿Qué significa "120 core hours"?

Es el tiempo de computación que puedes usar. Depende del tamaño de la máquina:

| Máquina | Cores | Horas reales al mes |
|---------|-------|---------------------|
| **2 cores** (por defecto) | 2 | **60 horas** (120 ÷ 2) |
| 4 cores | 4 | 30 horas (120 ÷ 4) |
| 8 cores | 8 | 15 horas (120 ÷ 8) |

**💡 Consejo:** Para este proyecto, la máquina de **2 cores es más que suficiente**. Eso te da **60 horas al mes** de desarrollo gratuito.

### ¿60 horas son suficientes?

¡Sí! Si trabajas 2 horas al día en el proyecto, tienes para **todo el mes**. Y el contador se reinicia cada mes.

---

## 🚀 Cómo usar Codespaces

### Opción 1: Desde el repositorio

1. Ve al repositorio en GitHub
2. Haz clic en el botón verde **`<> Code`**
3. Selecciona la pestaña **`Codespaces`**
4. Haz clic en **`Create codespace on main`**

![Crear Codespace](https://docs.github.com/assets/cb-49943/images/help/codespaces/new-codespace-button.png)

### Opción 2: Atajo de teclado

Desde cualquier repositorio en GitHub, presiona la tecla **`.`** (punto) para abrir el editor web. Luego puedes convertirlo en un Codespace completo.

### Opción 3: URL directa

Cambia `github.com` por `github.dev` en la URL:
```
https://github.com/usuario/repo
                ↓
https://github.dev/usuario/repo
```

---

## 🖥️ ¿Qué verás al abrirlo?

Verás **VS Code en tu navegador** con:

- 📁 El explorador de archivos a la izquierda
- 📝 El editor en el centro
- 💻 Una terminal integrada abajo
- 🤖 **GitHub Copilot** listo para ayudarte

Todo funciona igual que VS Code en tu ordenador, incluyendo:
- Extensiones
- Terminal
- Debugging
- Git integrado

---

## 🤖 GitHub Copilot incluido

Una de las mejores ventajas es que **GitHub Copilot ya viene instalado** en Codespaces.

### ¿Qué es GitHub Copilot?

Es un asistente de IA que te ayuda a programar:
- ✨ **Autocompleta código** mientras escribes
- 💬 **Responde preguntas** sobre programación
- 🔧 **Sugiere soluciones** a errores
- 📝 **Genera código** a partir de comentarios

### Cómo usarlo

1. **Autocompletado:** Simplemente escribe y Copilot sugerirá código (acepta con `Tab`)
2. **Chat:** Haz clic en el icono de Copilot o presiona `Ctrl+I` para hacer preguntas

---

## ⚠️ Cosas importantes a saber

### El Codespace se "duerme"

Si no usas el Codespace durante **30 minutos**, se pausa automáticamente para ahorrar horas. No te preocupes:
- Tus archivos se guardan
- Al volver, se reactiva en segundos

### Cómo parar el Codespace manualmente

Para no gastar horas innecesariamente:
1. Ve a [github.com/codespaces](https://github.com/codespaces)
2. Busca tu Codespace
3. Haz clic en los **`...`** → **`Stop codespace`**

### Cómo eliminar un Codespace

Si ya no lo necesitas:
1. Ve a [github.com/codespaces](https://github.com/codespaces)
2. Haz clic en los **`...`** → **`Delete`**

---

## 📋 Nota sobre este proyecto

> ⚠️ **Este repositorio no tiene configuración de Dev Container**
> 
> Para simplificar el aprendizaje, este proyecto no incluye archivos de configuración de Dev Containers (`.devcontainer/`). 
> 
> Aún así, puedes usar Codespaces y funcionará correctamente. Solo tendrás que instalar las dependencias manualmente:
> ```bash
> pip install -r requirements.txt
> ```

En proyectos más avanzados, verás una carpeta `.devcontainer/` que configura todo automáticamente (Python, extensiones, dependencias, etc.).

---

## 🔧 ¿Qué son los Dev Containers?

**Dev Containers** es la tecnología detrás de Codespaces. Define un entorno de desarrollo en un archivo de configuración.

### Componentes

| Archivo | ¿Qué hace? |
|---------|------------|
| `.devcontainer/devcontainer.json` | Configura el entorno (extensiones, comandos, etc.) |
| `Dockerfile` (opcional) | Define la imagen de Docker con las herramientas |

### Ejemplo básico de `devcontainer.json`

```json
{
    "name": "Python Project",
    "image": "mcr.microsoft.com/devcontainers/python:3.11",
    "postCreateCommand": "pip install -r requirements.txt",
    "customizations": {
        "vscode": {
            "extensions": [
                "ms-python.python",
                "GitHub.copilot"
            ]
        }
    }
}
```

### ¿Cuándo usar Dev Containers?

- ✅ Proyectos de equipo (todos tienen el mismo entorno)
- ✅ Configuraciones complejas (bases de datos, múltiples servicios)
- ✅ Onboarding rápido (nuevos miembros listos en minutos)

---

## 🔗 Recursos útiles

- [Documentación oficial de Codespaces](https://docs.github.com/es/codespaces)
- [Límites de uso gratuito](https://docs.github.com/es/billing/managing-billing-for-github-codespaces/about-billing-for-github-codespaces#monthly-included-storage-and-core-hours-for-personal-accounts)
- [Guía de Dev Containers](https://containers.dev/)
- [GitHub Copilot en Codespaces](https://docs.github.com/es/copilot/using-github-copilot/using-github-copilot-code-suggestions-in-your-editor)

---

⬅️ **Volver a:** [[Home]]
