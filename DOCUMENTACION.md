# Documentación: Cómo construir el Editor Literario Multicategoría desde cero

## Requisitos previos

- Python 3.11 o superior instalado
- Una API key de DeepSeek (https://platform.deepseek.com/api_keys)
- Un editor de código o terminal

---

## Paso 1: Crear el directorio del proyecto

```powershell
mkdir editor-multicategoria
cd editor-multicategoria
```

---

## Paso 2: Crear requirements.txt

```
streamlit>=1.40.0
openai>=1.0.0
python-dotenv>=1.0.0
pypdf>=5.0.0
python-docx>=1.1.0
```

Instalar dependencias:

```powershell
pip install -r requirements.txt
```

---

## Paso 3: Crear .env.example y .env

```
DEEPSEEK_API_KEY=sk-coloca-tu-api-key-aqui
DEEPSEEK_MODEL=deepseek-chat
```

Copia `.env.example` como `.env` y edita `DEEPSEEK_API_KEY` con tu key real.

---

## Paso 4: Crear config.py

Este archivo define constantes, categorías disponibles y funciones de resolución de rutas.

- `DATA_DIR`, `UPLOADS_DIR`: directorios de datos
- `CATEGORIAS_DISPONIBLES`: lista con los nombres de todas las categorías literarias
- `slugify()`: convierte nombre a slug para nombres de archivo
- `get_context_files()`: devuelve los paths de canon, preferencias y memoria para una categoría
- `get_memory_file()`: devuelve el path del archivo de memoria
- Constantes: `ALLOWED_UPLOAD_EXTENSIONS`, `MAX_CHARS_PER_FILE`, `DEFAULT_MODEL`

---

## Paso 5: Crear prompts.py

Contiene tres elementos clave:

1. **`construir_prompt_base(categoria)`**: genera el system prompt del agente. Usa f-strings para insertar el nombre de la categoría dinámicamente. Define rol, prioridades (preservar canon, mejorar calidad literaria, coherencia), explica los archivos de contexto y lista reglas de comportamiento.

2. **`MODOS`**: diccionario con 4 modos de trabajo (lluvia de ideas, desarrollo narrativo, edición literaria, revisión de continuidad). Cada modo tiene label, icono e instrucción que se inyecta en el system prompt.

3. **`construir_acciones_rapidas(categoria)`**: genera 9 acciones rápidas parametrizadas (desarrollar trama, crear personajes, escribir escena, etc.). Cada acción tiene un prompt que referencia la categoría activa.

4. **`CATEGORIAS_MEMORIA`**: 7 secciones para organizar la memoria persistente.

---

## Paso 6: Crear agent_core.py

Este archivo contiene toda la lógica compartida entre la UI y el CLI.

### Funciones de archivos:

- `read_uploaded_text()`: detecta extensión y lee PDF (con pypdf), DOCX (con python-docx) o texto plano (prueba utf-8, latin-1, cp1252). Trunca si supera el límite.
- `load_text_file()`: lee archivo local con manejo de errores de encoding.
- `ensure_directories()`: crea `data/` y `data/uploads/`.
- `ensure_memory_file()`: crea el archivo de memoria con secciones predefinidas si no existe.
- `append_memory()`: agrega entrada con fecha a la sección indicada del archivo de memoria.
- `save_uploaded_file()`: guarda archivo subido validando extensión y previniendo path traversal.
- `list_uploaded_files()`: lista archivos en uploads/.
- `build_uploaded_context()`: construye bloque de texto con archivos seleccionados.

### Funciones de API:

- `build_system_prompt(modo, categoria, selected_uploads)`: arma el prompt completo concatenando prompt base + archivos de contexto de la categoría + archivos subidos + instrucción del modo.
- `create_client()`: crea cliente OpenAI apuntando a DeepSeek.
- `chat_with_deepseek()`: envía mensajes y devuelve respuesta.

---

## Paso 7: Crear agent.py (CLI)

Interfaz de terminal con:

- **Argumentos**: `-c`/`--categoria` con choices desde `CATEGORIAS_DISPONIBLES`.
- **Bucle interactivo**: input del usuario, envía a DeepSeek, muestra respuesta.
- **Comandos especiales**:
  - `/ayuda` — muestra comandos
  - `/memoria` — muestra archivo de memoria
  - `/recordar <texto>` — guarda en memoria
  - `/recargar` — recarga contexto
  - `/modelo` — muestra modelo
  - `/categoria` — muestra categoría
  - `/salir` — cierra

Este archivo tiene su propia versión simplificada de `build_system_prompt()` y `ensure_memory_file()`.

---

## Paso 8: Crear app.py (Streamlit UI)

Interfaz web completa con:

### Sidebar:
1. Selector de categoría (al cambiar → recarga todo el contexto)
2. Selector de modo de trabajo + botón "Aplicar modo"
3. Botón "Nuevo chat"
4. Sección de memoria literaria: selector de sección, textarea, botón guardar, expander para ver contenido
5. Sección de subida de archivos: file_uploader, multiselect para seleccionar contexto, botón recargar
6. Expander mostrando archivos base cargados

### Main:
1. Título con categoría activa
2. Acciones rápidas (solo en chat nuevo, en grid de 3 columnas)
3. Historial de chat con `st.chat_message()`
4. Área de texto + file_uploader inline + botón enviar

### Estado de sesión (st.session_state):
- categoria, modo_actual, messages, next_input, selected_uploads, last_file_id, input_usuario, acciones_rapidas

### Flujo:
1. Al iniciar, se construye el system prompt con la categoría por defecto
2. El usuario escribe o selecciona una acción rápida
3. Se agrega el mensaje a `messages`
4. Se llama a `chat_with_deepseek()`
5. Se agrega la respuesta a `messages`
6. Se rerenderiza con `st.rerun()`

### Funcionalidad clave:
- `recargar_chat()`: reconstruye todo el contexto al cambiar categoría, modo o archivos seleccionados
- Al cambiar categoría: se ejecuta `ensure_memory_file()` y `recargar_chat()`
- Subida de archivos: se guardan físicamente y se ofrecen como contexto opcional

---

## Paso 9: Crear directorio data/ con archivos template

```
data/
├── canon-ciencia-ficcion.md
├── canon-fantasia.md
├── preferencias-ciencia-ficcion.md
├── preferencias-fantasia.md
└── uploads/
```

Los archivos `canon-{slug}.md` contienen secciones según el género (reglas del mundo, personajes, tecnología/magia, etc.). Los archivos `preferencias-{slug}.md` contienen secciones de preferencias de escritura.

El archivo `memoria-{slug}.md` se crea automáticamente al usar una categoría por primera vez.

---

## Paso 10: Ejecutar el proyecto

**Interfaz web:**
```powershell
streamlit run app.py
```

**Terminal:**
```powershell
python agent.py -c "Fantasia"
```

---

## Cómo agregar una nueva categoría

1. Agregar el nombre a `CATEGORIAS_DISPONIBLES` en `config.py`
2. Crear `data/canon-{slug}.md` y `data/preferencias-{slug}.md`
3. La categoría aparece automáticamente en la UI y CLI
4. La memoria se crea sola al usar la categoría

---

## Estructura final del proyecto

```
editor-multicategoria/
├── app.py                    # Interfaz Streamlit
├── agent.py                  # Interfaz CLI
├── agent_core.py             # Lógica compartida
├── prompts.py                # Prompts parametrizados
├── config.py                 # Configuración y constantes
├── requirements.txt          # Dependencias
├── .env                      # API key (no comitear)
├── .env.example              # Template de .env
├── README.md                 # Documentación
├── AGENTS.md                 # Instrucciones del agente
└── data/
    ├── canon-ciencia-ficcion.md
    ├── canon-fantasia.md
    ├── preferencias-ciencia-ficcion.md
    ├── preferencias-fantasia.md
    ├── memoria-ciencia-ficcion.md   # Se crea sola
    ├── memoria-fantasia.md          # Se crea sola
    └── uploads/
```

---

## Notas importantes

- No modificar la firma de `build_system_prompt()` sin actualizar todas las llamadas en `app.py` y `agent.py`
- `append_memory()` requiere el parámetro `categoria` para saber en qué archivo de memoria escribir
- Los archivos subidos son contexto auxiliar; el canon tiene prioridad sobre ellos
- Si falta `DEEPSEEK_API_KEY`, la app muestra un error claro
- Los archivos de contexto pueden faltar; el agente continúa con los que tenga
