# Prompt: Generar Editor Literario Multicategoría

Crea un proyecto completo de un **agente literario multicategoría** con interfaz web (Streamlit) y terminal (CLI). El sistema debe permitir al usuario trabajar con diferentes géneros literarios (ciencia ficción, fantasía, romance, terror, etc.) cambiando dinámicamente el contexto del agente según la categoría activa.

## Arquitectura general

El proyecto usa Python con Streamlit para la UI, la API de DeepSeek (compatible OpenAI SDK) para el LLM, y un sistema de archivos markdown como base de conocimiento por categoría.

## Estructura de directorios

```
editor-multicategoria/
├── app.py                # Interfaz Streamlit
├── agent.py              # Interfaz de terminal
├── agent_core.py         # Lógica compartida (API, archivos, prompts)
├── prompts.py            # System prompt, modos de trabajo, acciones rápidas
├── config.py             # Constantes, rutas dinámicas por categoría
├── requirements.txt      # Dependencias
├── .env.example          # Template de configuración
├── README.md             # Documentación
├── AGENTS.md             # Instrucciones para el agente literario
└── data/
    ├── canon-{slug}.md           # Canon narrativo (template por categoría)
    ├── preferencias-{slug}.md    # Preferencias de escritura (template por categoría)
    ├── memoria-{slug}.md         # Memoria persistente (se crea sola)
    └── uploads/                  # Archivos subidos por el usuario
```

## Componentes

### 1. config.py

- `DATA_DIR`, `UPLOADS_DIR`: rutas a directorios de datos
- `CATEGORIAS_DISPONIBLES`: lista de strings con nombres de categorías
- `DEFAULT_CATEGORIA`: primera categoría por defecto
- `slugify(nombre)`: convierte "Ciencia ficción" → "ciencia-ficcion"
- `get_context_files(categoria)`: devuelve lista de Paths: [canon-{slug}.md, preferencias-{slug}.md, memoria-{slug}.md]
- `get_memory_file(categoria)`: devuelve el Path a memoria-{slug}.md
- `ALLOWED_UPLOAD_EXTENSIONS`: extensiones permitidas para subir archivos
- `MAX_CHARS_PER_FILE`: 20000
- `DEFAULT_MODEL`: "deepseek-chat"

### 2. prompts.py

- `construir_prompt_base(categoria)`: genera el system prompt parametrizado con el nombre de la categoría. Incluye rol del agente, prioridades, descripción de los archivos de contexto y reglas generales (no contradecir canon, escribir prosa, sugerir guardar en memoria, etc.).

- `MODOS`: diccionario con 4 modos de trabajo:
  - "lluvia": generación de ideas creativas
  - "desarrollo": desarrollo narrativo profundo
  - "edicion": edición y mejora literaria
  - "continuidad": revisión de canon y coherencia
  Cada modo tiene label, icono e instrucción específica.

- `construir_acciones_rapidas(categoria)`: genera una lista de 9 acciones rápidas parametrizadas con la categoría. Cada acción tiene icono, título, descripción y prompt. Acciones: desarrollar trama, crear personajes, escribir escena, revisar coherencia, analizar personaje, giro argumental, planificar capítulos, crear atmósfera, escribir diálogo.

- `CATEGORIAS_MEMORIA`: lista de 7 secciones para organizar la memoria literaria: Canon confirmado, Personajes, Lugares, Cronología, Decisiones de estilo, Pendientes, Ideas descartadas.

### 3. agent_core.py

Funciones compartidas entre app.py y agent.py:

- `read_uploaded_text(uploaded_file, max_chars)`: lee archivos subidos (PDF, DOCX, TXT, MD, JSON, CSV). Usa pypdf para PDF, python-docx para DOCX, prueba múltiples codificaciones para texto plano. Trunca si excede max_chars.

- `load_text_file(path, max_chars)`: carga texto de archivo local con manejo de encoding.

- `ensure_directories()`: crea directorios si no existen.

- `ensure_memory_file(categoria)`: crea el archivo de memoria para una categoría si no existe, con las secciones predefinidas de CATEGORIAS_MEMORIA y fecha de creación.

- `append_memory(text, categoria, category)`: agrega una entrada con fecha a la sección correspondiente del archivo de memoria. Si la sección no existe, la crea.

- `list_uploaded_files()`: lista archivos en uploads/.

- `save_uploaded_file(uploaded_file)`: guarda archivo subido validando extensión y previniendo path traversal.

- `build_uploaded_context(selected_files)`: construye bloque de texto con contenido de archivos seleccionados, agregando nota de que son contexto auxiliar (el canon tiene prioridad).

- `build_system_prompt(modo, categoria, selected_uploads)`: arma el system prompt completo concatenando: prompt base + contexto de archivos de la categoría + archivos subidos + instrucción del modo actual.

- `create_client()`: crea cliente OpenAI apuntando a https://api.deepseek.com usando DEEPSEEK_API_KEY del .env.

- `chat_with_deepseek(messages)`: envía mensajes a DeepSeek con temperature=0.7, max_tokens=4096.

### 4. agent.py (CLI)

- Parser de argumentos con `-c`/`--categoria` (choices desde CATEGORIAS_DISPONIBLES).
- Bucle interactivo en terminal con comandos:
  - `/ayuda`: muestra comandos disponibles
  - `/memoria`: muestra contenido del archivo de memoria
  - `/recordar <texto>`: guarda texto en memoria
  - `/recargar`: recarga archivos de contexto
  - `/modelo`: muestra modelo actual
  - `/categoria`: muestra categoría activa
  - `/salir`: cierra el agente
- build_system_prompt() local para CLI (versión simplificada sin modos ni uploads).

### 5. app.py (Streamlit UI)

Layout:

**Sidebar:**
- Selector de categoría literaria (al cambiar, recarga todo el contexto)
- Selector de modo de trabajo (lluvia, desarrollo, edición, continuidad)
- Botón "Aplicar modo" y "Nuevo chat"
- Sección "Memoria literaria": selector de categoría de memoria, textarea, botón guardar, expander para ver memoria actual
- Sección "Subir archivos": file_uploader multiformato, lista de archivos disponibles, multiselect para incluir como contexto, botón "Recargar contexto con archivos"
- Expander "Archivos base cargados"

**Main area:**
- Título con categoría activa
- Acciones rápidas (solo en chat nuevo, en grid de 3 columnas)
- Historial de chat
- Área de texto para input + file_uploader inline + botón enviar

Estado de sesión: categoria, modo_actual, messages (lista de dicts), next_input, selected_uploads, last_file_id, input_usuario, acciones_rapidas.

Función `recargar_chat()`: reconstruye system prompt con categoría, modo y uploads actuales, reinicia messages, regenera acciones rápidas.

### 6. data/ templates

Cada categoría necesita 3 archivos. Ejemplos:

**canon-{slug}.md**: secciones según el género (ej: ciencia ficción → Reglas del universo, Tecnología, Línea temporal, Personajes, Lugares, Organizaciones; fantasía → Reglas del mundo, Sistema de magia, Razas, Geografía, Historia, Panteones, Personajes, Lugares).

**preferencias-{slug}.md**: secciones de preferencias (ej: ciencia ficción → Tono, Estilo, Rigor científico, Temas, Elementos a evitar; fantasía → Tono, Estilo, Tipo de fantasía, Inspiraciones, Elementos a evitar).

**memoria-{slug}.md**: se crea automáticamente con las secciones de CATEGORIAS_MEMORIA.

## Dependencias (requirements.txt)

```
streamlit>=1.40.0
openai>=1.0.0
python-dotenv>=1.0.0
pypdf>=5.0.0
python-docx>=1.1.0
```

## Configuración (.env)

```
DEEPSEEK_API_KEY=sk-coloca-tu-api-key-aqui
DEEPSEEK_MODEL=deepseek-chat
```

## Comportamiento esperado

- El agente responde en español por defecto
- Nunca contradice el canon cargado
- Si falta información, lo dice claramente
- Escribe prosa narrativa cuando el usuario pide escenas
- Ofrece opciones distintas cuando pide ideas
- Mejora ritmo, tensión, diálogos y claridad cuando pide edición
- Sugiere guardar en memoria las decisiones importantes de canon
- Los archivos subidos son contexto auxiliar; el canon tiene prioridad
- Al cambiar de categoría se recarga todo el contexto automáticamente

## Cómo agregar una nueva categoría

1. Agregar el nombre a `CATEGORIAS_DISPONIBLES` en config.py
2. Crear los archivos `canon-{slug}.md` y `preferencias-{slug}.md` en data/
3. La memoria se crea automáticamente al usar la categoría
4. La categoría aparece automáticamente en la UI y el CLI
