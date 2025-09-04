# 📘 Wiki del Proyecto ArquIA

Este documento resume la instalación, uso, validación y arquitectura del proyecto **ArquIA**. Forma parte de la documentación oficial de tesis.

---

## 1. Instalación y despliegue

### Backend (FastAPI)

```bash
cd back
python -m venv venv
source venv/bin/activate   # en Linux/Mac
venv\Scripts\activate      # en Windows
pip install -r requirements.txt
uvicorn src.main:app --reload
```

### Frontend (React + Vite)

```bash
cd front
npm install
npm run dev
```

### Variables de entorno

Crear un archivo `.env.development` con:

```
OPENAI_API_KEY=...
PROJECT_ID=...
LOCATION=...
DF_AGENT_ID=...
```

### Inicializar base vectorial

```bash
python -m back.src.rag_agent
```

Esto genera o carga `chroma_db/` con embeddings.

---

## 2. Documentación del repositorio

### Estructura principal

* `back/src/main.py` → Endpoints FastAPI (`/message`, `/feedback`).
* `back/src/graph.py` → Grafo LangGraph (supervisor + workers).
* `back/src/rag_agent.py` → RAG con Chroma + OpenAIEmbeddings.
* `back/src/diagramCreator.py` → Integración con Dialogflow CX.
* `front/src/components/Chat.jsx` → UI principal de chat.

### Problemas conocidos

* Rutas relativas frágiles en `rag_agent.py` (`../back/docs`).
* El backend no devuelve flag `rag_used` ni `sources` al frontend.
* Mermaid no siempre llega al último mensaje (flujo `unifier`).
* IDs de Dialogflow CX hardcodeados en `diagramCreator.py`.

### Wiki sugerida

* Guía de instalación y setup.
* Uso del chat (con y sin RAG, con imágenes, con diagramas).
* Validación de calidad y pruebas.
* Guía de despliegue.

---

## 3. Validación de calidad

### 3.1 Verificar RAG

* Fuente: carpeta `back/docs`.
* Embeddings: `OpenAIEmbeddings`.
* Almacenamiento: `Chroma` en `./chroma_db`.
* Validar: latencia, escalabilidad, relevancia.

### 3.2 Diagramas DSL

* Generación en `creator_node` → Mermaid.
* Alternativa: exportar con `kroki.io` o `.drawio` vía Dialogflow CX.

### 3.3 FastAPI

* Endpoints principales:

  * `/message`: conversación + subida de imágenes.
  * `/feedback`: votos de usuarios.
* Verificar integración con grafo y BD.

### 3.4 Ambiente virtual (UV)

* Documentar creación de entorno (`venv`/`uv`).
* Asegurar reproducibilidad del entorno.

### 3.5 Persistencia/Memoria

* `feedback_db/feedback.db`: votos y sesiones.
* `state_db/example.db`: estado del grafo (checkpoints).
* Retención definida y clara.

---

## 4. Arquitectura

### 4.1 ASR y restricciones

* **Disponibilidad**: 99.5% uptime.
* **Latencia**: P95 ≤ 2.5s sin imágenes, ≤ 5s con imágenes.
* **Escalabilidad**: soportar ≥ X RPS con autoscaling.
* **Seguridad**: `.env` + TLS; no exponer claves en código.
* **Costo**: alertas al 50/80/100% del presupuesto.

### 4.2 Modelos de arquitectura

* Modelo generado desde instrucciones del usuario.
* Registro de componentes, tácticas y estilos arquitectónicos.
* Validar coherencia entre lo que despliega la IA y lo esperado.
* Almacenar “registro de usuario” para trazabilidad.

---

## 5. Checklist de entregables

* [ ] Instructivo de instalación (este documento).
* [ ] Documentación de repo con problemas anotados.
* [ ] Wiki con interacción paso a paso.
* [ ] Validación de calidad de RAG, diagramas, FastAPI, memoria.
* [ ] Arquitectura documentada (ASR + modelos).

---

## 6. Próximos pasos

* Implementar flag `rag_used` y `sources` en la respuesta de `/message`.
* Mover IDs de Dialogflow CX a `.env`.
* Mejorar ruta `DOCS_DIR` en `rag_agent.py`.
* Incluir métricas de observabilidad (latencia, error rate, costos).
