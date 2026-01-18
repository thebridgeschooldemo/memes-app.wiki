# 📚 Glosario de términos técnicos

Este glosario explica los términos técnicos que encontrarás en el proyecto, ordenados alfabéticamente.

---

## A

### API (Application Programming Interface)
**Pronunciación:** "A-P-I" o "api"  
**¿Qué es?** Una forma de que dos programas se comuniquen entre sí. En nuestro caso, el frontend (JavaScript) habla con el backend (Python) a través de una API.  
**Analogía:** Es como el menú de un restaurante. Tú (frontend) pides "hamburguesa" (petición), y la cocina (backend) te la prepara y te la trae (respuesta).  
**Ejemplo en el proyecto:** `GET /memes` es un endpoint de nuestra API que devuelve la lista de memes.

### Async / Await
**Pronunciación:** "a-sink / a-weit"  
**¿Qué es?** Una forma de escribir código que puede esperar a que algo termine (como cargar datos) sin bloquear todo el programa.  
**Analogía:** Es como pedir comida en un restaurante y poder hablar con tus amigos mientras esperas, en lugar de quedarte mirando la cocina.  
**Ejemplo:**
```javascript
async function cargarMemes() {
    const respuesta = await fetch('/memes');  // Espera a que lleguen los datos
    const memes = await respuesta.json();     // Espera a convertirlos a JSON
}
```

---

## B

### Backend
**Pronunciación:** "bac-end"  
**¿Qué es?** La parte del programa que el usuario NO ve. Se ejecuta en el servidor y maneja la lógica, los datos, etc.  
**En nuestro proyecto:** El archivo `app.py` y la carpeta `database/`.  
**Tecnologías comunes:** Python, Java, Node.js, PHP, etc.

### Branch (Rama)
**Pronunciación:** "branch"  
**¿Qué es?** Una línea de desarrollo separada en Git. Te permite trabajar en cambios sin afectar la rama principal.  
**Analogía:** Es como hacer una fotocopia de un documento para hacer pruebas. Si te equivocas, el original sigue intacto.  
**Comandos útiles:**
```bash
git branch                    # Ver ramas
git checkout -b mi-rama       # Crear y cambiar a una rama nueva
git checkout main             # Volver a la rama principal
```

---

## C

### CDN (Content Delivery Network)
**Pronunciación:** "C-D-N"  
**¿Qué es?** Una red de servidores que distribuye archivos (como librerías CSS o JavaScript) de forma rápida.  
**¿Por qué lo usamos?** Para cargar Tailwind CSS sin instalarlo localmente.  
**Ejemplo:**
```html
<script src="https://cdn.tailwindcss.com"></script>
```

### CI/CD (Continuous Integration / Continuous Deployment)
**Pronunciación:** "C-I / C-D"  
**¿Qué es?**  
- **CI:** Ejecutar pruebas automáticamente cada vez que subes código.
- **CD:** Desplegar automáticamente si las pruebas pasan.  
**En nuestro proyecto:** Usamos GitHub Actions para CI.

### Commit
**Pronunciación:** "cómit"  
**¿Qué es?** Un "punto de guardado" en Git. Guarda el estado de tus archivos en ese momento.  
**Analogía:** Es como hacer "Guardar partida" en un videojuego.  
**Comando:**
```bash
git commit -m "✨ Añadido filtro por fuente"
```

### CORS (Cross-Origin Resource Sharing)
**Pronunciación:** "cors"  
**¿Qué es?** Una medida de seguridad que controla qué páginas web pueden acceder a tu API.  
**Error típico:** "CORS policy blocked..." significa que tu frontend no tiene permiso para acceder al backend.

---

## D

### Dependabot
**¿Qué es?** Un "robot" de GitHub que crea Pull Requests automáticamente cuando hay actualizaciones de tus dependencias.  
**¿Para qué sirve?** Mantener las librerías actualizadas por seguridad y nuevas funciones.

### Dependencia
**¿Qué es?** Una librería o paquete que tu proyecto necesita para funcionar.  
**En Python:** Se listan en `requirements.txt`.  
**Ejemplo:** FastAPI es una dependencia de nuestro proyecto.

### DOM (Document Object Model)
**Pronunciación:** "dom"  
**¿Qué es?** La representación en memoria de una página HTML. JavaScript lo usa para modificar la página.  
**Analogía:** Es como el plano de una casa. Puedes modificar el plano para cambiar la casa.  
**Ejemplo:**
```javascript
document.getElementById('galeria')  // Accede a un elemento del DOM
```

---

## E

### Endpoint
**Pronunciación:** "end-point"  
**¿Qué es?** Una URL específica de una API que hace algo concreto.  
**Ejemplos en nuestro proyecto:**
- `GET /memes` → Devuelve todos los memes
- `GET /memes/1` → Devuelve el meme con ID 1

### Entorno virtual (venv)
**¿Qué es?** Una "burbuja" aislada donde instalas dependencias de Python sin afectar otros proyectos.  
**¿Por qué usarlo?** Para evitar conflictos entre versiones de librerías.  
**Comandos:**
```bash
python -m venv venv        # Crear
source venv/bin/activate   # Activar (Mac/Linux)
deactivate                 # Desactivar
```

---

## F

### FastAPI
**¿Qué es?** Un framework de Python para crear APIs web de forma rápida y moderna.  
**Ventajas:** Rápido, fácil de aprender, genera documentación automática.  
**Documentación:** https://fastapi.tiangolo.com

### Fetch
**¿Qué es?** Una función de JavaScript para hacer peticiones HTTP (cargar datos de una URL).  
**Ejemplo:**
```javascript
const respuesta = await fetch('/memes');
const datos = await respuesta.json();
```

### Frontend
**Pronunciación:** "front-end"  
**¿Qué es?** La parte visual de la aplicación que el usuario ve e interactúa.  
**En nuestro proyecto:** Los archivos en `static/` (HTML, CSS, JavaScript).

---

## G

### Git
**¿Qué es?** Un sistema de control de versiones. Guarda el historial de cambios de tu código.  
**Analogía:** Es como el "historial de versiones" de Google Docs, pero mucho más potente.

### GitHub
**¿Qué es?** Una plataforma web para alojar repositorios Git y colaborar en proyectos.  
**Funciones extra:** Issues, Pull Requests, Actions, Wiki, etc.

### GitHub Actions
**¿Qué es?** Una herramienta de GitHub para automatizar tareas (CI/CD).  
**Ejemplo:** Ejecutar tests automáticamente cuando alguien hace push.

---

## H

### HTML (HyperText Markup Language)
**Pronunciación:** "H-T-M-L"  
**¿Qué es?** El lenguaje para estructurar el contenido de páginas web.  
**Analogía:** Es el "esqueleto" de la página.

### HTTP (HyperText Transfer Protocol)
**Pronunciación:** "H-T-T-P"  
**¿Qué es?** El protocolo (reglas) para comunicarse en la web.  
**Métodos comunes:**
- `GET` → Pedir datos
- `POST` → Enviar datos nuevos
- `PUT` → Actualizar datos
- `DELETE` → Borrar datos

---

## I

### Issue
**Pronunciación:** "íshiu"  
**¿Qué es?** Una tarea, bug o mejora registrada en GitHub.  
**En nuestro proyecto:** Cada Issue es una tarea que alguien debe completar.

---

## J

### JavaScript (JS)
**¿Qué es?** El lenguaje de programación que hace las páginas web interactivas.  
**En nuestro proyecto:** El archivo `static/app.js` que carga los memes y maneja los filtros.

### JSON (JavaScript Object Notation)
**Pronunciación:** "yei-son"  
**¿Qué es?** Un formato de datos muy usado en web. Parece un diccionario de Python.  
**Ejemplo:**
```json
{
    "id": 1,
    "description": "Un meme gracioso",
    "source": "Reddit"
}
```

---

## L

### Localhost
**Pronunciación:** "local-jost"  
**¿Qué es?** Tu propio ordenador actuando como servidor. La dirección `127.0.0.1` o `localhost`.  
**Ejemplo:** `http://localhost:8000` = Tu servidor local en el puerto 8000.

---

## M

### Merge
**Pronunciación:** "mery"  
**¿Qué es?** Combinar los cambios de una rama con otra (normalmente con `main`).  
**¿Cuándo se hace?** Cuando tu código está listo y aprobado en un Pull Request.

### Modal
**¿Qué es?** Una ventana emergente que aparece encima del contenido de la página.  
**En nuestro proyecto:** Se usa para mostrar los detalles completos de un meme.

---

## P

### Pip
**¿Qué es?** El gestor de paquetes de Python. Sirve para instalar librerías.  
**Comandos:**
```bash
pip install fastapi      # Instalar una librería
pip install -r requirements.txt  # Instalar desde archivo
pip list                 # Ver instaladas
```

### Pull Request (PR)
**Pronunciación:** "pul rikuest"  
**¿Qué es?** Una solicitud para incorporar tus cambios (de tu rama) a la rama principal.  
**Flujo:** Creas una rama → Haces cambios → Abres un PR → Alguien lo revisa → Se hace merge.

### Push
**Pronunciación:** "push"  
**¿Qué es?** Subir tus commits locales a GitHub.  
**Comando:**
```bash
git push origin mi-rama
```

---

## R

### Repositorio (Repo)
**¿Qué es?** Una carpeta de proyecto gestionada por Git, normalmente alojada en GitHub.

### Responsive
**Pronunciación:** "risponsiv"  
**¿Qué es?** Un diseño web que se adapta a diferentes tamaños de pantalla (móvil, tablet, escritorio).  
**En Tailwind:**
```html
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3">
<!-- 1 columna en móvil, 2 en tablet, 3 en escritorio -->
```

---

## S

### Servidor
**¿Qué es?** Un programa (o ordenador) que "sirve" datos o páginas a quien los pida.  
**En nuestro proyecto:** `uvicorn` es el servidor que ejecuta nuestra app FastAPI.

---

## T

### Tailwind CSS
**¿Qué es?** Un framework CSS que usa clases predefinidas para dar estilo.  
**Ventaja:** No escribes CSS, solo añades clases al HTML.  
**Ejemplo:**
```html
<button class="bg-blue-500 text-white px-4 py-2 rounded">
    Botón azul
</button>
```

### Terminal / Consola
**¿Qué es?** Una interfaz de texto para ejecutar comandos en tu ordenador.  
**Nombres:** Terminal (Mac), PowerShell/CMD (Windows), Bash (Linux).

---

## U

### URL (Uniform Resource Locator)
**¿Qué es?** La dirección de un recurso en internet.  
**Partes:** `https://github.com/user/repo`
- `https` → Protocolo
- `github.com` → Dominio
- `/user/repo` → Ruta

### Uvicorn
**Pronunciación:** "iu-vi-corn"  
**¿Qué es?** Un servidor ASGI para ejecutar aplicaciones FastAPI. Se ejecuta automáticamente cuando usas el CLI de FastAPI.  
**Comando recomendado:**
```bash
fastapi dev app.py
```
**Comando alternativo (directo con uvicorn):**
```bash
uvicorn app:app --reload
```

---

## V

### Variable de entorno
**¿Qué es?** Un valor configurado fuera del código que el programa puede leer.  
**Uso:** Guardar secretos (contraseñas, API keys) sin ponerlos en el código.

---

## W

### Workflow
**¿Qué es?** En GitHub Actions, es el archivo YAML que define qué tareas automatizar.  
**Ubicación:** `.github/workflows/`

---

## Y

### YAML
**Pronunciación:** "iaml"  
**¿Qué es?** Un formato de archivo fácil de leer, usado para configuración.  
**Características:** Usa indentación (espacios) en lugar de llaves.  
**Ejemplo:**
```yaml
name: Mi Workflow
on: push
jobs:
  test:
    runs-on: ubuntu-latest
```

---

## 🔗 Recursos para aprender más

- [MDN Web Docs](https://developer.mozilla.org/es/) - Documentación web en español
- [W3Schools](https://www.w3schools.com/) - Tutoriales interactivos
- [FreeCodeCamp](https://www.freecodecamp.org/espanol/) - Cursos gratuitos

---

⬅️ **Volver a:** [[Home]]
