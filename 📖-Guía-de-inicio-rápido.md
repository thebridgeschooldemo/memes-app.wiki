# 📖 Guía de inicio rápido

¡Bienvenido/a al proyecto Memes App! Esta guía te ayudará a entender el proyecto y empezar a contribuir.

---

## 🤔 ¿Qué es este proyecto?

**Memes App** es una aplicación web que muestra una galería de memes de programación. Está dividida en dos partes:

| Parte | Tecnología | ¿Qué hace? |
|-------|------------|------------|
| **Backend** | Python + FastAPI | El "cerebro" que guarda los memes y los envía cuando se piden |
| **Frontend** | HTML + CSS + JavaScript | La parte visual que ve el usuario en el navegador |

---

## 🏗️ Estructura del proyecto

```
memes-app/
├── app.py              # 🐍 Servidor FastAPI (backend)
├── requirements.txt    # 📦 Lista de dependencias Python
├── README.md          # 📄 Documentación principal
│
├── database/          # 🗄️ "Base de datos" de memes
│   ├── __init__.py
│   └── db.py          # Aquí están los memes guardados
│
├── models/            # 📐 Modelos de datos
│   ├── meme.py        # Estructura de un meme
│   └── ...
│
├── static/            # 🎨 Archivos del frontend
│   ├── index.html     # Página principal
│   ├── app.js         # Código JavaScript
│   └── images/        # Imágenes locales
│
└── .github/           # ⚙️ Configuración de GitHub
    ├── workflows/     # GitHub Actions (CI/CD)
    └── dependabot.yml # Actualizaciones automáticas
```

---

## 🚀 Primeros pasos

### 1️⃣ Clona el repositorio
```bash
git clone https://github.com/thebridgeschooldemo/memes-app.git
cd memes-app
```

### 2️⃣ Instala las dependencias
```bash
pip install -r requirements.txt
```

### 3️⃣ Ejecuta el servidor
```bash
uvicorn app:app --reload
```

### 4️⃣ Abre en el navegador
Ve a: http://localhost:8000

---

## 📋 ¿Qué tareas hay que hacer?

Las tareas están organizadas en **Issues** de GitHub. Cada issue tiene:

- 🎯 **Objetivo claro** - Qué hay que lograr
- 📚 **Contexto** - Explicación para entender la tarea
- ✅ **Pasos detallados** - Instrucciones paso a paso
- 💡 **Ejemplos de código** - Código que puedes usar como referencia
- 🔍 **Verificación** - Cómo saber si lo hiciste bien

### Etiquetas importantes

| Etiqueta | Significado |
|----------|-------------|
| 🟢 `fase-1` | Tareas básicas, se pueden hacer primero |
| 🟡 `fase-2` | Tareas intermedias, necesitan que fase-1 esté lista |
| 🔴 `fase-3` | Tareas finales (testing) |
| ⚡ `paralelo` | Se puede hacer al mismo tiempo que otras |
| 💜 `backend` | Código Python/FastAPI |
| 💙 `frontend` | Código HTML/CSS/JavaScript |

---

## 🔄 Flujo de trabajo recomendado

```
1. Elige un Issue de fase-1 con etiqueta "paralelo"
         ↓
2. Lee la descripción completa del Issue
         ↓
3. Crea una rama nueva para tu trabajo
   git checkout -b feature/nombre-descriptivo
         ↓
4. Haz los cambios necesarios
         ↓
5. Prueba que funciona localmente
         ↓
6. Haz commit y push
   git add .
   git commit -m "✨ Descripción de lo que hiciste"
   git push origin feature/nombre-descriptivo
         ↓
7. Crea un Pull Request en GitHub
         ↓
8. Espera revisión y feedback
```

---

## ❓ Preguntas frecuentes

### ¿Qué hago si algo no funciona?
1. Lee el mensaje de error con calma
2. Búscalo en Google (copy-paste del error)
3. Revisa que seguiste todos los pasos
4. Pregunta a un compañero/a o profesor/a

### ¿Puedo trabajar en varios Issues a la vez?
Sí, si tienen la etiqueta `paralelo`. Pero es mejor terminar uno antes de empezar otro para no liarte.

### ¿Qué pasa si me equivoco?
¡Nada! Git guarda todo el historial. Siempre puedes volver atrás. Equivocarse es parte del aprendizaje.

---

## 🔗 Enlaces útiles

- [Issues del proyecto](https://github.com/thebridgeschooldemo/memes-app/issues)
- [Documentación de FastAPI](https://fastapi.tiangolo.com/)
- [Documentación de Tailwind CSS](https://tailwindcss.com/docs)
- [Guía de Git en español](https://git-scm.com/book/es/v2)

---

➡️ **Siguiente paso:** [[🛠️ Instrucciones de instalación]]
