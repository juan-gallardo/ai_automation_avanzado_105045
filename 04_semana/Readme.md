# TiendaNova · Triage de correos con agentes en n8n
 
Sistema de ejemplo para una tienda online ficticia. Lee los correos que llegan, los clasifica con IA, actualiza el CRM, redacta una respuesta y avisa al equipo.
 
**Ningún correo se envía solo:** la respuesta queda en Borradores de Gmail hasta que una persona la aprueba.
 
## Cómo funciona
 
Un workflow **Manager** filtra y clasifica cada correo, y delega el trabajo en tres **Workers** especializados.
 
```mermaid
flowchart TD
    A[Gmail o formulario de prueba] --> B{¿Es respuesta automática?}
    B -- Sí --> Z[Se detiene]
    B -- No --> C[Limpieza y validación]
    C --> D[Router con Gemini]
    D -- Ventas o soporte --> E[Worker 1: CRM en HubSpot]
    E --> F[Worker 2: borrador en Gmail]
    F --> G[Worker 3: aviso en Slack]
    D -- Otros casos --> H[Escalar a una persona]
    H --> G
    G --> I[Registro en Google Sheets]
```
 
Pasan directo a una persona los casos de facturación, los que no encajan en ninguna categoría, los de confianza menor a 0,7 y los de clientes enojados. También los correos inválidos y cualquier falla de un servicio.
 
## Archivos
 
| Archivo | Contenido |
|---|---|
| `Workflows modularizado n8n/P4_0_Manager.json` | Entrada, filtros, Router, delegación y auditoría |
| `Workflows modularizado n8n/P4_1_Worker_CRM.json` | Busca el contacto en HubSpot; lo actualiza o lo crea |
| `Workflows modularizado n8n/P4_2_Worker_Redactor.json` | Consulta las políticas de la tienda y crea el borrador en Gmail |
| `Workflows modularizado n8n/P4_3_Worker_Notificador.json` | Avisa al equipo en Slack |
| `ejemplo_preentrega4.json` | El mismo sistema en un solo archivo |
| `validador_conexiones_modulo4.json` | Prueba cada conexión por separado |
 
Elegí **una** de las dos versiones: la modular (los cuatro archivos `P4_`) o la de un solo archivo.
 
## Requisitos
 
Todos tienen una opción gratuita:
 
- n8n 2.50 o posterior
- API key de Gemini, desde [Google AI Studio](https://aistudio.google.com/apikey)
- Cuenta de Gmail y Google Sheets
- Cuenta de HubSpot
- Workspace de Slack
 
Para correr n8n en tu computadora con Docker:
 
```bash
docker volume create n8n_data
docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n n8nio/n8n
```
 
Después abrí <http://localhost:5678>.
 
## Instalación de la versión modular
 
### 1. Creá las credenciales en n8n
 
| Servicio | Credencial en n8n | Permisos |
|---|---|---|
| Gemini | Google Gemini(PaLM) Api | API key |
| Gmail | Gmail OAuth2 API | `gmail.readonly` y `gmail.compose` |
| Google Sheets | Google Sheets OAuth2 API | `spreadsheets` |
| HubSpot | HubSpot Service Key o HubSpot OAuth2 API | `crm.objects.contacts.read`, `crm.objects.contacts.write` y `crm.schemas.contacts.read` |
| Slack | Slack API (token) o Slack OAuth2 API | `chat:write` y `channels:read` |
 
Los permisos de Google se escriben completos, por ejemplo `https://www.googleapis.com/auth/gmail.compose`.
 
### 2. Prepará la planilla y el canal
 
1. Creá una planilla de Google con una pestaña llamada `Auditoria`, sin tilde.
2. Completá la primera fila con estos encabezados, uno por columna:
 
   ```text
   fecha, trace_id, remitente, asunto, intent, confidence, ruta, crm_accion, contact_id, draft_id, slack, motivo_escalado
   ```
 
3. Creá en Slack el canal público `#operaciones`.
4. Si usás un token de bot, escribí `/invite @nombre-de-tu-app` en ese canal.
 
### 3. Importá los Workers
 
Importá cada archivo en un **workflow nuevo**, desde el menú de tres puntos > **Import from File**. Después elegí las credenciales:
 
| Worker | Nodos para configurar |
|---|---|
| `P4_1_Worker_CRM.json` | Los tres nodos de HubSpot. Con Service Key, cambiá también **Authentication** |
| `P4_2_Worker_Redactor.json` | Los dos modelos Gemini, los embeddings y `Gmail: Create Draft` |
| `P4_3_Worker_Notificador.json` | `Slack: Avisar al equipo`. Con token, cambiá **Authentication** a Access Token. Elegí el canal con **From list** |
 
### 4. Importá el Manager
 
1. Importá `P4_0_Manager.json` en otro workflow nuevo.
2. Abrí `Worker: CRM`, `Worker: Redactor` y `Worker: Notificador`. En cada uno **volvé a elegir** el workflow de la lista, aunque ya se vea el nombre correcto.
3. Elegí las credenciales de Gmail, Gemini y Google Sheets.
4. En `Google Sheets: Auditoría`, elegí tu planilla y la pestaña `Auditoria`.
 
## Cómo ejecutarlo
 
1. En el **Worker Redactor**, ejecutá `Cargar base de conocimiento`. Repetilo cada vez que reinicies n8n, porque se guarda en memoria.
2. En el **Manager**, ejecutá `Form: Simulador de correos` y completá el formulario.
3. Revisá el resultado: contacto en HubSpot, borrador en Gmail, mensaje en Slack y fila nueva en la planilla.
 
Los Workers no se ejecutan a mano: los llama el Manager. Para ver qué hizo cada uno, abrí su pestaña **Executions**.
 
### Con correos reales
 
Publicá primero los tres Workers y después el Manager. Desde ese momento, el Manager revisa cada minuto los correos no leídos de la casilla conectada.
 
### Con un solo archivo
 
Importá `ejemplo_preentrega4.json`, elegí las credenciales y la planilla, ejecutá `Cargar base de conocimiento` y después `Form: Simulador de correos`. No hace falta vincular los Workers.
 
En esta versión, la zona de los Workers queda gris aunque hayan funcionado, porque cada uno corre en una ejecución aparte. Para verlos en el lienzo, usá `Form: Probar un Worker`.
 
## Pruebas
 
| Caso | Datos para el formulario | Resultado esperado |
|---|---|---|
| Consulta de envío | Asunto: `Envío a Córdoba`. Cuerpo: `¿Cuánto sale el envío y cuánto tarda?` | Borrador con $7.800 y un plazo de 48 a 72 horas hábiles |
| Envío gratis | Cuerpo: `Voy a comprar un producto de 60000 pesos, ¿incluye envío gratuito?` | El borrador aclara que es gratis para compras de más de $85.000 |
| Correo repetido | El mismo email otra vez | `crm_accion` dice `actualizado`, sin contacto duplicado |
| Respuesta automática | Asunto: `Out of office` | Se detiene, sin borrador ni fila |
| Reembolso | Cuerpo: `Quiero el reembolso de mi compra` | Sin borrador; aviso `Soporte_Humano_Requerido` en Slack |
| Email vacío | Sin remitente | Pasa a una persona, sin tocar HubSpot |
 
La redacción de Gemini puede variar. Tienen que coincidir las acciones y los datos.
 
## Problemas frecuentes
 
El motivo de cada falla queda en las columnas `motivo_escalado` y `slack` de la planilla.
 
| Mensaje | Solución |
|---|---|
| `Workflow does not exist` | Volvé a elegir el Worker en el nodo del Manager |
| `Node does not have any credentials set` | Elegí la credencial y revisá que **Authentication** coincida con su tipo |
| `channel_not_found` | Elegí el canal con **From list** |
| `not_in_channel` | Invitá la app al canal |
| El borrador dice “Lo consulto con el equipo” | Ejecutá `Cargar base de conocimiento`. Si la política no existe, es la respuesta correcta |
| `El Router no respondió` | Revisá la API key y la cuota de Gemini |
| Google deja de funcionar a los 7 días | Reconectá la credencial: es el límite de las apps en modo Testing |
 
## Seguridad
 
- Los archivos no incluyen claves ni tokens. Cada persona usa sus propias credenciales.
- No uses datos reales de clientes: en el nivel gratuito de Gemini, Google puede usarlos para mejorar sus productos.
- `gmail.compose` también permite enviar correos. El control humano depende de que el flujo no tenga ningún nodo de envío.
- Antes de subir cambios, quitá los datos fijados con Pin Data y buscá `AIza`, `xox`, `pat-` y `Bearer` en los archivos.