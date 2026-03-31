# wibc.ai — Bot de Ventas con IA para WhatsApp

Plataforma SaaS para crear y gestionar bots de ventas en WhatsApp con inteligencia artificial. Conecta múltiples números, automatiza conversaciones con clientes usando Groq API y gestiona tu catálogo de productos desde un dashboard web.

---

## Stack tecnológico

| Capa | Tecnología |
|---|---|
| Backend | Node.js + Express 5 |
| WhatsApp | @whiskeysockets/baileys |
| IA | Groq API (Llama 3, Qwen 3) |
| Frontend | HTML + CSS + Vanilla JS |
| Almacenamiento | Archivos JSON locales (`data/`) |
| Imágenes | sharp |

---

## Características

- **Bot de ventas con IA** — respuestas dinámicas con Groq, detección silenciosa de pedidos desde el historial de conversación
- **Bot OFF** — suspender el bot con mensaje personalizado
- **Multi-dispositivo** — conecta varios números de WhatsApp por usuario
- **Conexión por QR o código de emparejamiento**
- **Catálogo de productos** — con nombre, precio, stock y descripción (hasta 30 por usuario, configurable por admin)
- **Detección automática de pedidos** — el bot identifica órdenes en la conversación y las guarda
- **Gestión de pedidos** — estados: pendiente, confirmado, enviado, entregado, cancelado
- **Historial de chats** — visor de conversaciones con envío manual de mensajes
- **Integración Shopify** — sincronización de productos desde tienda real vía API o importación CSV
- **Integración Hotmart** — conexión con cursos y productos digitales
- **Personalización del bot** — nombre, negocio, ubicación, tono, emojis, idioma, moneda, horario, delivery
- **Asistente de prompt con IA** — generación automática del prompt a partir de la descripción del negocio
- **Dark / Light mode** — toggle persistente en la topbar
- **Panel de administración** — gestión de usuarios, editor de archivos, backup/restore del proyecto
- **Seguridad multicapa** — Helmet, rate limiting, anti-flood, filtro de bots, detección de payloads maliciosos, timeout de requests

---

## Estructura del proyecto

```
server.js              — Punto de entrada, configuración Express y arranque de sesiones
src/
  routes.js            — API REST principal (auth, datos, perfil, chats, pedidos, WhatsApp)
  admin-routes.js      — Panel de administración (gestión de usuarios, archivos, backup)
  whatsapp.js          — Conexión y gestión de sesiones Baileys, manejo de mensajes
  ai.js                — Motor de IA: Groq, construcción de prompts, detección de pedidos
  shopify.js           — Integración Shopify (sync de productos, importación CSV)
  hotmart.js           — Integración Hotmart
  security.js          — Middlewares de seguridad personalizados
public/
  index.html           — Login y registro
  dashboard.html       — Dashboard principal
  admin.html           — Panel de administración
  css/
    style.css          — Variables globales, tema claro/oscuro, componentes base
    dashboard2.css     — Estilos del dashboard
  js/
    auth.js            — Lógica de login/registro
    dashboard2.js      — Lógica del dashboard
data/                  — Generado en tiempo de ejecución (no incluir en git)
  users.json           — Registro de usuarios
  user_data/           — Configuración por usuario (bot, productos, integraciones)
  chats/               — Historial de conversaciones por usuario/contacto
  orders/              — Pedidos detectados por usuario
  auth_*/              — Sesiones de Baileys (una carpeta por dispositivo conectado)
```

---

## Instalación y ejecución

```bash
npm install
node server.js
```

El servidor arranca en `http://0.0.0.0:5000` (o el puerto definido en `PORT`).

Al iniciar, el servidor:
1. Migra automáticamente avatares base64 a archivos `.jpg` en `public/avatars/`
2. Reanuda todas las sesiones de WhatsApp persistidas en `data/auth_*/`

---

## Variables de entorno

| Variable | Descripción | Default |
|---|---|---|
| `PORT` | Puerto del servidor | `5000` |
| `ADMIN_PASSWORD` | Contraseña del panel de administración | `ortizuwu20` |

---

## Tutorial: Configurar el bot paso a paso

### 1. Crear cuenta y obtener API Key de Groq

1. Regístrate en [console.groq.com](https://console.groq.com/keys) (gratuito)
2. Crea una API Key nueva
3. En el dashboard ve a **Perfil → Personalización → Inteligencia Artificial**
4. Pega la API Key y elige el modelo (se recomienda **Qwen 3 32B**)

### 2. Conectar WhatsApp

1. En el dashboard ve a **Perfil → Cuenta → Conectar WhatsApp**
2. Elige uno de los dos métodos:
   - **Código QR**: escanea el código desde WhatsApp → Dispositivos vinculados
   - **Código de emparejamiento**: ingresa tu número con código de país y obtén el código de 8 dígitos para vincularlo desde WhatsApp → Dispositivos vinculados → Vincular con número de teléfono
3. Una vez conectado, el dispositivo aparecerá como **Activo** en la pantalla de Inicio

### 3. Escribir el prompt del bot

El prompt es el corazón del bot. Le dice cómo comportarse, qué vender y cómo atender a los clientes.

**Opción A — Asistente de IA (recomendado):**
1. Ve a **Perfil → Personalización → Prompt del bot**
2. Haz clic en el botón **"Generar con IA"**
3. Describe tu negocio en el chat: qué vendes, cómo te llamas, qué tono quieres
4. El asistente genera el prompt automáticamente, puedes pedir ajustes en el mismo chat
5. Guarda cuando estés conforme

**Opción B — Escribirlo manualmente:**

El prompt debe estar en primera persona y cubrir:
- Quién es el bot (nombre, negocio)
- Qué ofrece (productos o servicios)
- Cómo debe responder (tono, idioma, emojis)
- Qué datos pedir al cliente para completar un pedido

**Ejemplo de prompt básico:**
```
Eres Sara, asistente virtual de Tecno Store, una tienda de accesorios y equipos electrónicos en La Paz, Bolivia.
Eres amable, eficiente y usas emojis ocasionalmente.
Cuando un cliente quiera comprar, pídele: nombre completo, número de contacto y dirección de entrega.
No inventes precios. Si el producto no está en el catálogo, díselo con amabilidad.
```

**Complementos del prompt:**
En la sección **Complementos** puedes agregar reglas adicionales sin modificar el prompt principal, por ejemplo:
```
Atendemos de lunes a sábado de 9am a 8pm.
Fuera de ese horario informa que el equipo responderá al inicio del siguiente turno.
No aceptamos pagos contra entrega en zona Sur.
```

### 4. Agregar productos al catálogo

1. Ve a la sección **Productos**
2. Haz clic en **Agregar producto**
3. Completa: nombre, precio, stock (opcional) y descripción (opcional)
4. El bot usará este catálogo automáticamente cuando un cliente pregunte por productos o precios

> El bot es inteligente: solo incluye el catálogo en su contexto cuando detecta palabras clave relacionadas con compras o precios, para no desperdiciar tokens.

### 5. Activar el bot

1. En la pantalla de **Inicio**, haz clic en el botón de encendido (círculo rojo/verde)
2. El bot queda **activo** — responderá automáticamente a todos los mensajes entrantes
3. Para suspenderlo, haz clic de nuevo. Puedes configurar un mensaje que recibirá el cliente mientras el bot está suspendido

### 6. Revisar pedidos y conversaciones

- **Mensajes** — Historial completo de todas las conversaciones. Puedes leer y responder manualmente
- **Pedidos** — Lista de órdenes detectadas automáticamente por el bot. Puedes cambiar su estado (pendiente → confirmado → enviado → entregado)

---

## Cómo funciona la detección de pedidos

El bot corre en segundo plano un agente silencioso que analiza el historial de cada conversación. Cuando detecta que un cliente confirmó una compra (nombre de producto, cantidad, acuerdo de precio y datos de entrega), guarda el pedido automáticamente sin interrumpir la conversación.

---

## Modos del bot

| Modo | `botMode` | Comportamiento |
|---|---|---|
| Ventas con IA | `ai` | Respuestas inteligentes con Groq, detecta pedidos automáticamente |
| Suspendido | `off` | El bot no responde (envía mensaje opcional al cliente) |

---

## Modelos de IA disponibles

| Modelo | Identificador | Descripción |
|---|---|---|
| Qwen 3 32B | `qwen/qwen3-32b` | Recomendado — mejor balance calidad/velocidad |
| Llama 3.3 70B | `llama-3.3-70b-versatile` | Máxima capacidad de razonamiento |
| Llama 3.1 8B | `llama-3.1-8b-instant` | Más rápido, ideal para respuestas cortas |
| Gemma 2 9B | `gemma2-9b-it` | Buena alternativa liviana |
| Mixtral 8x7B | `mixtral-8x7b-32768` | Gran ventana de contexto |

Requiere API Key de [Groq](https://console.groq.com/keys) (gratuita).

---

## Seguridad

La plataforma aplica múltiples capas de protección implementadas en `src/security.js`:

### Cabeceras HTTP seguras
Usa **Helmet** para establecer cabeceras de seguridad estándar en todas las respuestas: `X-Content-Type-Options`, `X-Frame-Options`, `X-XSS-Protection`, entre otras.

### Rate limiting global
- Máximo **200 solicitudes por minuto** por IP
- Si se supera el límite, la IP queda bloqueada temporalmente
- La duración del bloqueo escala con las violaciones: `violaciones × 30 segundos`, hasta un máximo de 30 minutos
- A partir de **5 violaciones**, la IP queda en lista negra permanente durante la sesión

### Rate limiting estricto en endpoints sensibles
- Los endpoints `/login` y `/register` tienen un límite separado de **10 intentos por minuto**
- Tras 3 violaciones en estos endpoints, la IP se bloquea de 1 minuto a 1 hora (escala progresivamente)

### Anti-flood de conexiones simultáneas
- Bloquea IPs con más de **80 conexiones simultáneas activas** (protección contra Slowloris y ataques de flood)

### Filtro de User-Agent
Bloquea y añade a lista negra permanente cualquier petición proveniente de herramientas de ataque conocidas:
`sqlmap`, `nikto`, `masscan`, `dirbuster`, `nmap`, `acunetix`, `burpsuite`, `havij`, `hydra`, `zgrab`

### Detección de payloads maliciosos
Analiza el cuerpo de cada petición en busca de patrones peligrosos:
- Inyección XSS: `<script`, `javascript:`, `onX=`
- Inyección SQL: `UNION SELECT`, `DROP TABLE`, `INSERT INTO`
- Ejecución de código: `exec(`, `eval(`
- Path traversal: `../../`
- Lectura de archivos del sistema: `/etc/passwd`

Si se detecta un patrón, la solicitud es rechazada y la IP puede ser bloqueada.

### Timeout de requests
Cada solicitud tiene un timeout de **30 segundos**. Si no se completa en ese tiempo, el servidor responde con `408 Request Timeout` (protección adicional contra Slowloris).

### Token de sesión del admin
El panel de administración usa un **token aleatorio de 64 caracteres** generado en cada arranque del servidor. No puede derivarse de la contraseña ni es estático entre reinicios.

### Detección de IP real detrás de proxies
Extrae la IP real del cliente considerando cabeceras de Cloudflare (`CF-Connecting-IP`) y proxies (`X-Forwarded-For`) para que el rate limiting funcione correctamente aunque la plataforma esté detrás de un reverse proxy.

### Límite de payload
El servidor rechaza automáticamente cuerpos de petición superiores a **5 MB** (configurado en Express) y a **50 000 caracteres** por la capa de validación personalizada.

---

## Protecciones contra abuso en WhatsApp

### Anti-spam de contactos (flood de mensajes)
Cada usuario puede configurar un límite de mensajes por contacto en un período de tiempo. Si un contacto supera el límite, sus mensajes se ignoran silenciosamente hasta que la ventana se reinicia. Opcionalmente, se envía un mensaje de advertencia al contacto (solo una vez por ventana).

Configuración guardada en `data/user_data/<userId>.json` bajo la clave `antiSpam`:

| Campo | Descripción | Default |
|---|---|---|
| `enabled` | Activar/desactivar la protección | `true` |
| `maxMessages` | Máximo de mensajes permitidos en la ventana | `5` |
| `windowSeconds` | Duración de la ventana en segundos | `30` |
| `minDelaySeconds` | Demora mínima antes de responder (humaniza el bot) | `2` |
| `maxDelaySeconds` | Demora máxima antes de responder | `5` |
| `warnMessage` | Mensaje enviado al contacto que hace spam (vacío = silencioso) | `""` |

**Ejemplo:** con la config por defecto, si un contacto manda más de 5 mensajes en 30 segundos, el bot lo ignora el resto de la ventana.

### Límite de longitud de mensaje entrante
Los mensajes de WhatsApp se truncan a **1 500 caracteres** antes de procesarse. Esto protege contra:
- Abuso de tokens en la API de Groq (un cliente enviando textos enormes para consumir créditos)
- Prompts de inyección largos que intenten modificar el comportamiento del bot

Adicionalmente, cada turno guardado en la memoria de conversación del bot se limita a **500 caracteres**, y el historial de chats se mantiene en un máximo de **500 mensajes por contacto**.

---

## API principal

### Autenticación
| Método | Ruta | Descripción |
|---|---|---|
| `POST` | `/api/login` | Iniciar sesión |
| `POST` | `/api/register` | Registrar usuario nuevo |

### Datos del usuario
| Método | Ruta | Descripción |
|---|---|---|
| `GET` | `/api/data/:userId` | Obtener configuración del bot y productos |
| `POST` | `/api/data/:userId` | Guardar configuración del bot y productos |
| `GET` | `/api/profile/:userId` | Obtener perfil de usuario |
| `POST` | `/api/profile/:userId` | Cambiar usuario/contraseña |
| `POST` | `/api/profile/:userId/personalize` | Actualizar datos de perfil |
| `POST` | `/api/profile/:userId/avatar` | Subir foto de perfil |

### WhatsApp
| Método | Ruta | Descripción |
|---|---|---|
| `POST` | `/api/init-bot` | Iniciar sesión de WhatsApp (QR) |
| `POST` | `/api/request-pairing-code` | Solicitar código de emparejamiento |
| `GET` | `/api/qr/:userId/:sessionId` | Obtener QR actual |
| `GET` | `/api/devices/:userId` | Listar dispositivos conectados |
| `DELETE` | `/api/devices/:userId/:sessionId` | Desconectar dispositivo |

### Chats
| Método | Ruta | Descripción |
|---|---|---|
| `GET` | `/api/chats/:userId` | Listar contactos con conversaciones |
| `GET` | `/api/chats/:userId/:jidB64` | Historial de una conversación |
| `POST` | `/api/chats/:userId/send` | Enviar mensaje manual |
| `DELETE` | `/api/chats/:userId/:jidB64` | Vaciar conversación |
| `POST` | `/api/chats/:userId/:jidB64/reset-ai` | Resetear memoria de IA de un chat |

### Pedidos
| Método | Ruta | Descripción |
|---|---|---|
| `GET` | `/api/orders/:userId` | Listar pedidos |
| `PATCH` | `/api/orders/:userId/:orderId` | Actualizar estado de pedido |
| `DELETE` | `/api/orders/:userId/:orderId` | Eliminar pedido |

### Shopify
| Método | Ruta | Descripción |
|---|---|---|
| `GET` | `/api/shopify/:userId` | Estado de conexión |
| `POST` | `/api/shopify/:userId/connect` | Conectar tienda (storeUrl + accessToken) |
| `POST` | `/api/shopify/:userId/sync` | Sincronizar productos desde Shopify |
| `POST` | `/api/shopify/:userId/import-csv` | Importar productos desde CSV |
| `DELETE` | `/api/shopify/:userId` | Desconectar tienda |

### Hotmart
| Método | Ruta | Descripción |
|---|---|---|
| `GET` | `/api/hotmart/:userId` | Estado de conexión |
| `POST` | `/api/hotmart/:userId/connect` | Conectar cuenta Hotmart |
| `POST` | `/api/hotmart/:userId/sync` | Sincronizar productos Hotmart |
| `DELETE` | `/api/hotmart/:userId` | Desconectar |

### IA y prompt
| Método | Ruta | Descripción |
|---|---|---|
| `POST` | `/api/prompt-chat/:userId` | Asistente de IA para construir el prompt del bot |

---

## Panel de administración

Accesible en `/admin`. Protegido por contraseña y token de sesión aleatorio generado en cada arranque.

Funcionalidades:
- Listar, crear, editar y eliminar usuarios
- Ajustar límite de productos por usuario
- Editor de archivos del proyecto en tiempo real
- Descarga de backup completo del proyecto (`.zip`)
- Restauración desde backup
