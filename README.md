# Nexo · Frontend base del chat de soporte

Frontend base de la **sección 10 (El asistente en la web)** del curso *OpenAI Agents: De fundamentos a la práctica con TypeScript*.

Trae el chat de soporte de la tienda Nexo y un catálogo con 12 productos ficticios. Está hecho con HTML, CSS y JavaScript sin dependencias ni compilación: tu servidor Hono lo sirve tal cual desde la carpeta `public/`.

La parte visual viene lista. En el curso escribes la lógica de red: enviar mensajes, leer el streaming, cargar el historial y los botones de aprobación.

## Requisitos

- El proyecto `store-support` del curso con el servidor Hono de la lección **S10-V01** (`src/server.ts`, `src/http/app.ts` y el script `npm run web`).
- La variable `OPENAI_API_KEY` en tu archivo `.env`.

## Paso a paso

### 1. Descarga el frontend

Clona el repositorio o descárgalo como ZIP desde **Code → Download ZIP**.

```bash
git clone https://github.com/DevTalles-corp/agents-store-support-nexo.git
```

### 2. Copia la carpeta `public/` a tu proyecto

Va en la raíz de `store-support`, al mismo nivel que `src/` y `package.json`. Copia la carpeta completa, con `images/` incluida.

```txt
store-support/
├── data/
├── public/            ← la carpeta de este repositorio
│   ├── images/
│   ├── index.html
│   ├── styles.css
│   └── chat.js
├── src/
│   ├── http/
│   │   └── app.ts
│   └── server.ts
└── package.json
```

En macOS o Linux, desde la carpeta donde clonaste este repositorio:

```bash
cp -R agents-store-support-nexo/public ruta/a/store-support/
```

### 3. Sirve la página desde Hono

En `src/http/app.ts`, importa `serveStatic` y agrégalo **al final**, después de todas las rutas de la API. Así, Hono primero busca una ruta de `/api` y lo que no coincide lo busca en `public/`.

```ts
import { serveStatic } from "@hono/node-server/serve-static";

// ...rutas de la API

// La página y sus archivos, al final
app.use("/*", serveStatic({ root: "./public" }));
```

`root` es relativo a la carpeta desde donde ejecutas el servidor: corre los comandos en la raíz del proyecto.

### 4. Arranca y abre el chat

```bash
npm run web
```

Abre [http://localhost:3000](http://localhost:3000). Vas a ver el chat vacío con el mensaje «¿En qué podemos ayudarte?» y el catálogo a la derecha. Todavía no responde: esa lógica la escribimos en las siguientes lecciones.

### 5. Escribe tu código al final de `chat.js`

`public/chat.js` termina con este marcador. Todo lo que escribas en la sección va debajo:

```js
// ---- Lógica de red: la escribimos en la sección 10 ----
```

## Lo que ya trae el frontend

### Elementos de la página

| ID | Para qué sirve |
| --- | --- |
| `messages` | Lista de mensajes (es el contenedor con scroll) |
| `status` | Indicador de estado, como «Consultando tu pedido…» |
| `customer` | Selector de cliente (login simulado, de `C-001` a `C-004`) |
| `approval`, `approval-text` | Caja de aprobación de reembolsos y su texto |
| `approve`, `reject` | Botones de la caja de aprobación |
| `form`, `chat-input` | Formulario y campo del mensaje |
| `mic` | Botón del micrófono (se conecta en la sección 11) |

### Constantes

`messageList`, `form`, `chatInput`, `customerSelect`, `approvalBox`, `approvalText` y `statusText` apuntan a esos elementos y puedes usarlas directamente en tu código.

### Funciones

- `currentCustomerId()`: el id del cliente elegido en el selector. Al cargar, el frontend recupera el último cliente guardado en `localStorage` con la clave `customerId`.
- `addMessage(role, text, agent)`: crea una burbuja (`'user'` o `'assistant'`, con la etiqueta del agente opcional) y la devuelve. Escribe en `bubble.body.textContent` para ir agregando el texto del streaming o para reemplazarlo completo.
- `showStatus(text)` y `hideStatus()`: muestran y ocultan el indicador de estado.

Para mostrar una solicitud de reembolso, asigna el texto a `approvalText.textContent` y usa `approvalBox.hidden = false`.

### Detalles que resuelve por ti

- **Markdown:** el asistente responde con `**negritas**` y listas. Tú escribes el texto crudo en `bubble.body` y el frontend muestra la versión con formato, escapando el HTML.
- **Catálogo:** al hacer clic en un producto se escribe una pregunta en el campo de texto, sin enviarla. Si una respuesta menciona un producto, aparece su miniatura debajo.
- **Modo oscuro** automático y diseño adaptable a móvil.

## Probar sin servidor de chat

Con la página abierta, pega esto en la consola del navegador para ver cómo se pinta una respuesta en partes:

```js
const bubble = addMessage("assistant", "", "Orders Agent");
bubble.body.textContent += "Tu pedido ";
bubble.body.textContent += "**1042** está en camino.";
```

## Notas

- Los productos, la marca Nexo y las imágenes son ficticios. Las imágenes se generaron con IA para el curso.
- Los datos del catálogo están en la constante `PRODUCTS` de `chat.js` y coinciden con `data/products.json` del proyecto.
