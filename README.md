# Editor Literario Multicategoría

Prompt semilla y documentación para construir un **agente literario multicategoría** con interfaz web (Streamlit) y terminal (CLI). El sistema permite trabajar con diferentes géneros literarios (ciencia ficción, fantasía, romance, terror, etc.) cambiando dinámicamente el contexto del agente según la categoría activa.

Este repositorio fue generado con [Kilo Code](https://kilo.ai), una herramienta de desarrollo asistido por IA.

## Requisitos previos

- Python 3.11 o superior
- Una API key de DeepSeek (https://platform.deepseek.com/api_keys)

## Cómo conectar DeepSeek (paso a paso)

1. **Obtén una API key de DeepSeek**
   - Ve a https://platform.deepseek.com/api_keys
   - Inicia sesión o crea una cuenta
   - Genera una nueva API key y cópiala

2. **Clona el repositorio**
   ```powershell
   git clone https://github.com/alexandrarotta/generador-editor.git
   cd generador-editor
   ```

3. **Crea el archivo de variables de entorno**
   - Copia el template de configuración:
     ```powershell
     copy .env.example .env
     ```
   - Edita `.env` y pega tu API key:
     ```
     DEEPSEEK_API_KEY=sk-coloca-tu-api-key-aqui
     DEEPSEEK_MODEL=deepseek-chat
     ```

4. **Instala las dependencias**
   ```powershell
   pip install -r requirements.txt
   ```

5. **Ejecuta el proyecto**
   - Interfaz web (Streamlit):
     ```powershell
     streamlit run app.py
     ```
   - Terminal (CLI):
     ```powershell
     python agent.py -c "Fantasia"
     ```

## Estructura del proyecto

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

## Cómo agregar una nueva categoría

1. Agrega el nombre a `CATEGORIAS_DISPONIBLES` en `config.py`
2. Crea los archivos `data/canon-{slug}.md` y `data/preferencias-{slug}.md`
3. La memoria se crea automáticamente al usar la categoría por primera vez
4. La categoría aparece automáticamente en la UI y el CLI

## Licencia

MIT
