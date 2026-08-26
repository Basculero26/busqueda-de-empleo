# Búsqueda de Empleo — Skill para Claude

Buscar trabajo lleva tiempo: repetir la misma búsqueda en cinco sitios distintos, leer cien avisos
para descartar noventa. Este Skill hace ese filtro por vos, cruzando los avisos contra tu CV real y
explicándote por qué cada uno vale la pena.

No es "otro buscador de empleos" — usa los portales que ya existen (LinkedIn, Computrabajo, Bumeran,
ZonaJobs). Lo que suma es el filtro: solo te muestra lo que de verdad matchea con tu perfil, con el
link para postularte directo.

Todo corre en tu propia cuenta de Claude, con tu propia sesión de navegador. No hay ningún servidor
central ni base de datos ajena — tu CV y tus búsquedas quedan entre vos y Claude.

## Cómo usarlo (3 pasos, sin instalar nada)

1. **Descargá** el archivo `busqueda-de-empleo.skill` de este repositorio.
2. **Subilo a tu cuenta de Claude** (Configuración → Skills → Subir Skill, o donde tu versión de
   Claude lo indique).
3. **Activá Claude in Chrome** (es una extensión del navegador, se instala en un click desde la
   Chrome Web Store) y asegurate de tener tu sesión iniciada en los portales de empleo que uses.

Después, simplemente escribile a Claude algo como *"buscame trabajo"* o *"encontrame ofertas según
mi CV"*. Te va a pedir que subas tu CV (o pegues tu experiencia) la primera vez, y en qué zonas y
modalidades querés buscar. A partir de ahí, la búsqueda es automática cada vez que se lo pidas.

## Qué necesitás

- Una cuenta de Claude (funciona con el plan gratuito).
- La extensión Claude in Chrome, para que Claude pueda buscar en los portales usando tu propia
  sesión ya logueada — nunca tu contraseña, nunca en tu nombre sin que lo confirmes vos.
- Tu CV, en cualquier formato (PDF, Word, o pegado como texto).

## Qué NO hace

- No se postula por vos. Te muestra los avisos y el link — la decisión de postularte es siempre
  tuya.
- No guarda ni comparte tu CV con nadie más. Vive en tu conversación con Claude.
- No scrapea ni automatiza en loop — respeta los límites de cada sitio para no generar bloqueos.

## Licencia

MIT — usalo, modificalo, compartilo libremente. Ver `LICENSE`.
