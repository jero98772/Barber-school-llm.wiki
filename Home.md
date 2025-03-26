### justificacion de herramientas
**LLM studio** se usa por que  nos permite conectarnos con modelos de lenaguaje desde python y obtener un strem de datos en tiempo real, bajarlos desde internet sin navegar en un navegador, y optimizacion en gpu, es nesario llm por que si solo creamos una funcion en pyhon no nos ofrece los beneficios que nos trae llm studio
a futuro le propondremos al cliente pasarse a google api AI

se usara  y se creo la herramienta de codigo libre **LLM-Chat-template** :https://github.com/jero98772/LLM-Chat-template
para automatizar la creacion de "chatbot personalizado" y no hacerlo mas de una vez

# Estándar de Programación para Python, JavaScript y CSS

## Python

### 1. **Estructura del Proyecto**
- Usamos **FastAPI** para aplicaciones web.
- Separar los archivos en carpetas:
  - `/static` → Archivos CSS y JS.
  - `/templates` → Archivos HTML.
  - `/docs` → Archivos adicionales al proyecto 
  - `app.py` → Ejecutable

  ```

### 3. **Convenciones de Codificación**
- Seguir **PEP 8**.
- Variables y funciones en `snake_case`.
- Clases en `PascalCase`.
- Uso de tipado en funciones:
  ```python
  def chat_answer(messages: list[dict[str, str]]) -> str:
      return "response"
  ```
- archivos en minusculas



## JavaScript

### 1. **Estructura del Código**
- Seguir el estilo **ES6+**.
- Variables con `const` y `let`, evitar `var`.
- Uso de **async/await** para llamadas a APIs.
- Evitar uso de `innerHTML` por seguridad.
- Código modular en archivos separados (`/static/js/`).

En el sprint 2 se separara cada archivo por lengiuaje de programacion , no existira mas de un lenguaje de programacion por archivo