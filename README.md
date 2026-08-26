# Búsqueda de Empleo con Claude

## ¿Qué es esto?

Es una ayuda para buscar trabajo. En vez de que vos entres todos los días a Computrabajo,
LinkedIn, Bumeran y ZonaJobs a revisar aviso por aviso, se lo pedís a Claude (una inteligencia
artificial, como un asistente al que le escribís) y él busca por vos. Solo te muestra los avisos
que realmente sirven para tu perfil, con el link para que entres a postularte vos mismo.

No reemplaza tu decisión de postularte. Solo te ahorra el tiempo de buscar y filtrar.

## Antes de arrancar: ¿qué es Claude?

Claude es un asistente virtual al que le escribís como si fuera un chat de WhatsApp. Si todavía no
tenés cuenta, se crea gratis en [claude.ai](https://claude.ai) con tu email, en un minuto.

## ¿Qué es un "Skill"?

Es como un instructivo que le enseña a Claude una tarea nueva — en este caso, cómo buscar empleo
bien. Vos lo agregás una sola vez a tu cuenta y listo, Claude ya sabe hacerlo cada vez que se lo
pidas. No es un programa que se instala en tu computadora ni nada técnico — es un archivo chiquito
que subís desde la página de Claude.

## Cómo activarlo, paso a paso

**Paso 1 — Descargar el archivo**

En este mismo repositorio de GitHub, tocá el archivo `busqueda-de-empleo.skill` y después el botón
de descargar (una flechita hacia abajo). Se guarda en la carpeta de Descargas de tu computadora.

**Paso 2 — Subirlo a tu cuenta de Claude**

*Aclaración: aunque tengas Claude en español, la palabra "Skills" no se traduce — vas a verla
escrita así, en inglés, dentro del menú en español. Es normal, no te equivocaste de lugar.*

1. Entrá a [claude.ai/customize/skills](https://claude.ai/customize/skills) (necesitás estar
   logueado en tu cuenta de Claude). Si preferís ir haciendo click: en el menú de la izquierda
   buscá **"Personalizar"**, y adentro vas a ver **"Skills"**.
2. Tocá el botón **"+"**.
3. Elegí **"Crear skill"** y después **"Subir un skill"**.
4. Seleccioná el archivo `busqueda-de-empleo.skill` que descargaste en el Paso 1.
5. Listo — ya te tiene que aparecer en la lista de Skills, activado.

*Si no te deja subirlo, buscá en Configuración una opción que diga "Ejecutar código" o "Code
execution" y activala primero — algunas cuentas la necesitan prendida para poder usar Skills.*

**Paso 3 — Activar Claude in Chrome**

Esto es lo que le permite a Claude entrar a Computrabajo, LinkedIn, Bumeran y ZonaJobs usando tu
propia sesión (la tuya, ya logueada — nunca le des tu contraseña a nadie, ni a Claude).

1. Abrí Google Chrome.
2. Entrá directo a **[claude.com/chrome](https://claude.com/chrome)** — ahí está el botón oficial
   para instalarlo, no hace falta buscar nada.
3. Tocá "Add to Chrome" / "Agregar a Chrome". Es gratis y tarda unos segundos.
4. Andá a Computrabajo, LinkedIn, Bumeran y ZonaJobs y asegurate de tener la sesión iniciada en
   cada uno con tu usuario (como cuando entrás normalmente a mirar avisos).

**Paso 4 — Opcional: que no te repita avisos ya vistos**

Si vas a pedirle búsquedas seguido (por ejemplo, todos los días), conviene que Claude vaya anotando
qué avisos ya te mostró, para no repetirte los mismos. Para eso usa una planilla de Google Sheets
tuya, así vos también podés abrirla y mirar el historial cuando quieras.

No necesitás hacer nada de antemano: la primera vez que le pidas una búsqueda, Claude te va a pedir
permiso para crear esa planilla en tu Google Drive. Si le decís que sí, la crea y la usa de ahí en
más; si no tenés conectado Google Sheets, te va a explicar cómo conectarlo en dos clicks, o si
preferís seguir sin eso, sigue funcionando igual, solo que puede repetirte algún aviso de vez en
cuando.

## Cómo usarlo una vez activado

Escribile a Claude, con tus palabras, algo como:

> "Buscame trabajo según mi CV"

o

> "Encontrame ofertas de empleo"

La primera vez te va a pedir tu CV (podés subir el archivo, o simplemente contarle tu experiencia
en un mensaje) y te va a preguntar en qué ciudades o de forma remota querés buscar. Después de eso,
te devuelve una lista de avisos con el link para postularte.

Cada vez que quieras buscar de nuevo, simplemente volvé a escribirle lo mismo.

## Lo que necesitás tener

- Cuenta de Claude (gratis).
- Google Chrome con la extensión Claude in Chrome.
- Tu CV, en cualquier formato — PDF, Word, o contado en un mensaje.

## Lo que esto NO hace

- **No se postula solo.** Te muestra los avisos, vos decidís a cuál postularte y lo hacés vos
  mismo, con un click.
- **No comparte tu CV con nadie.** Queda solo en tu conversación con Claude, no hay ninguna base de
  datos externa ni servidor de por medio.
- **No le pide tu contraseña a ningún sitio.** Usa la sesión que vos ya tenés abierta en tu propio
  navegador.

## ¿Tenés dudas o no te anduvo algún paso?

Escribile a Claude directamente contándole en qué paso te trabaste — por ejemplo "no encuentro la
opción de subir un skill" — y te va a guiar.

## Licencia

Este proyecto es de uso libre y gratuito (licencia MIT). Podés usarlo, compartirlo y modificarlo
como quieras. Ver el archivo `LICENSE`.
