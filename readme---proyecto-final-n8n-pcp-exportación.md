# Automatización de Órdenes de PCP Exportación con IA y RAG (n8n)

## 1. Descripción del Proyecto

Este proyecto implementa una solución automatizada de punta a punta en **n8n Cloud** para la recepción, validación normativa y clasificación de pedidos de exportación del área de **Planificación y Control de la Producción (PCP)**.

El sistema intercepta correos comerciales filtrados desde Gmail, enriquece la solicitud con la cotización oficial del dólar en tiempo real, evalúa el pedido mediante un **Agente de IA** conectado a una base de conocimiento **RAG** (manual operativo de exportación) y emite una respuesta estructurada y automatizada según corresponda: **programar la orden**, **derivar a revisión manual** o **clasificar como consulta de mercado interno**.

---

## 2. Stack Tecnológico y Servicios

* **Orquestación:** n8n Cloud.
* **Modelos de IA:** Google Gemini (Chat Model + Embeddings `models/text-embedding-004`).
* **Base de Conocimiento (RAG):** Almacenamiento vectorial (`knowledge_base`) alimentado desde Google Sheets / documento operativo con `Character Text Splitter` y `Default Data Loader`.
* **Entrada y Salida de Mensajería:** Gmail Trigger (con filtro por etiqueta `PCP-Exportacion`) y nodos Gmail (`Send a message` / `Send a message1`).
* **API Externa:** `dolarapi.com` (`GET https://dolarapi.com/v1/dolares/oficial`).
* **Salidas Estructuradas:** `Structured Output Parser` con esquema JSON estricto (`PROGRAMAR` | `DERIVAR_REVISION`).
* **Memoria Conversacional:** `Simple Memory`.

---

## 3. Arquitectura del Flujo

El workflow está dividido en dos bloques principales dentro del mismo lienzo:

### A. Rama de Ingesta RAG (Ejecución Manual)

1. **Manual Trigger (`When clicking 'Execute workflow'`):** Dispara la actualización de la base de conocimiento cuando se modifica el manual operativo.
2. **Edit Fields + Google Sheets (`Get row(s) in sheet`):** Obtiene y prepara las reglas vigentes de exportación.
3. **Embeddings + Text Splitter + Data Loader:** Vectoriza el contenido mediante Google Gemini (`models/text-embedding-004`) y lo carga en la herramienta **`knowledge_base`**.

### B. Flujo Principal de Procesamiento de Correos

1. **Disparador y Blindaje de Origen (`Gmail Trigger`):**
   * Configurado con el filtro **`Label Names or IDs: PCP-Exportacion`**.
   * En Gmail, una regla automática etiqueta únicamente los correos provenientes de remitentes comerciales autorizados cuyo asunto contiene `Exportacion` o `Pedido`, y excluye explícitamente `"Orden Programada"` y `"Revisión requerida"` para evitar bucles infinitos y ruido de alertas automáticas.
2. **Consulta de Tipo de Cambio y Contingencia (`HTTP Request` → `If` → `Edit Fields1`):**
   * Consulta `https://dolarapi.com/v1/dolares/oficial`.
   * **Rama `true`:** Envía el valor oficial de `venta` al `Merge`.
   * **Rama `false` (Contingencia):** Si la API no responde o devuelve error, **`Edit Fields1`** asigna un valor de respaldo (`PENDIENTE_API`) para que el flujo nunca se detenga.
3. **Unificación (`Merge` → `Edit Fields2`):**
   * Combina en modo *Combine* los datos del correo con el tipo de cambio vigente.
4. **Clasificación Inicial (`If1`):**
   * Evalúa si el asunto (`{{ $json.Asunto }}`) **contiene** `Exportacion`.
   * **Rama `false` (Mercado Interno):** Deriva a **`Edit Fields3`**, etiquetando el registro como `MERCADO_INTERNO_CONSULTA`.
   * **Rama `true` (Exportación):** Continúa hacia el armado del prompt.
5. **Empaquetado de Contexto (`Edit Fields4`):**
   * Consolida `asunto`, `Cuerpo` y `venta` en un prompt limpio para el agente.
6. **Evaluación con Agente de IA (`AI Agent`):**
   * Recibe el prompt estructurado (`Asunto`, `Pedido`, `Tipo de cambio oficial`).
   * Consulta la herramienta **`knowledge_base`** (RAG), mantiene contexto en **`Simple Memory`** y utiliza **`Structured Output Parser`** para devolver un JSON con la siguiente estructura:

     ```json
     {
       "decision": "PROGRAMAR | DERIVAR_REVISION",
       "motivo": "Explicación basada en el manual operativo",
       "destino": "Mercado / Destino detectado",
       "tipo_cambio": 1655,
       "mensaje_respuesta": "Texto formal para el correo de respuesta"
     }
     ```
7. **Ruteo Final y Respuesta (`If2` → Gmail):**
   * Evalúa `{{ $json.output.decision }}` igual a `PROGRAMAR`.
   * **Rama `true` (`Send a message`):** Envía correo con asunto `✅ Orden Programada - ...` incluyendo detalle, destino y cotización oficial.
   * **Rama `false` (`Send a message1`):** Envía correo con asunto `⚠️ Revisión requerida PCP - ...` detallando el motivo de derivación para análisis manual.

---

## 4. Casos de Prueba Validados (Evidencias)

Todas las ramas críticas del flujo fueron probadas de punta a punta con correos reales:

| Caso de Prueba | Asunto / Condición | Rama Ejecutada | Resultado Verificado |
| :--- | :--- | :--- | :--- |
| **1. Orden Válida (`PROGRAMAR`)** | `Pedido Exportacion - Cuota Hilton` (10 días de anticipación, categoría Novillo) | `If1 (true)` → `AI Agent` → `If2 (true)` → `Send a message` | Correo enviado: `✅ Orden Programada` con tipo de cambio oficial. |
| **2. Orden con Observaciones (`DERIVAR_REVISION`)** | `Pedido Exportacion - Urgente 48hs` (plazo menor al requerido) | `If1 (true)` → `AI Agent` → `If2 (false)` → `Send a message1` | Correo enviado: `⚠️ Revisión requerida PCP` con motivo exacto. |
| **3. Consulta Externa (`MERCADO_INTERNO_CONSULTA`)** | `Pedido consulta precios - Mercado Interno` (sin palabra `Exportacion`) | `If1 (false)` → `Edit Fields3` | Desviado correctamente sin consumir tokens del `AI Agent`. |
| **4. Contingencia de API** | URL inválida en `HTTP Request` | `If (false)` → `Edit Fields1` | El flujo no se detiene; continúa operando con valor de contingencia. |

### Evidencias en GitHub

Las capturas de pantalla de cada escenario y de los correos generados se encuentran disponibles en la carpeta `/capturas/` del repositorio:

1. **Caso `PROGRAMAR` (`If2` → `true` → `Send a message`)**
   * Flujo ejecutado: [Ver captura](./capturas/01-flujo-programar.png)
   * Correo recibido: [Ver captura](./capturas/02-correo-programar.png)
2. **Caso `DERIVAR_REVISION` (`If2` → `false` → `Send a message1`)**
   * Flujo ejecutado: [Ver captura](./capturas/03-flujo-derivar-revision.png)
   * Correo recibido: [Ver captura](./capturas/04-correo-revision-requerida.png)
3. **Caso `MERCADO_INTERNO_CONSULTA` (`If1` → `false` → `Edit Fields3`)**
   * Flujo ejecutado: [Ver captura](./capturas/05-flujo-mercado-interno.png)
4. **Caso Contingencia API (`If` → `false` → `Edit Fields1`)**
   * Flujo ejecutado: [Ver captura](./capturas/06-flujo-contingencia-api.png)

---

## 5. Instrucciones de Despliegue y Uso

1. Importar el archivo `.json` del workflow en **n8n**.
2. Configurar las credenciales de:
   * **Gmail OAuth2** (en `Gmail Trigger`, `Send a message` y `Send a message1`).
   * **Google Gemini API Key** (en el modelo de chat y en `Embeddings`).
   * **Google Sheets OAuth2** (en la rama de ingesta RAG).
3. Crear la etiqueta **`PCP-Exportacion`** en Gmail y configurar el filtro automático correspondiente.
4. Ejecutar manualmente la rama de ingesta (`When clicking 'Execute workflow'`) una vez para poblar `knowledge_base`.
5. Activar el workflow (**Active: ON**).