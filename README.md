# Seguro Manager (React + Netlify Functions + Mailgun)

App para gestionar pólizas de coche con recordatorio por email **45 días** antes del vencimiento.
- Campos: **compañía, nº póliza, fecha de efecto, matrícula, riesgo, modelo**, y tipo **anual/semestral**.
- Cambio de tema (selector de colores).
- **Informe imprimible**.
- **Instalable** en PC (PWA).
- **Netlify Functions**: CRUD + recordatorios (Mailgun) + función programada diaria.
- Persistencia con **Netlify Blobs** (no necesitas DB externa).

## Requisitos
- Cuenta de Netlify.
- Mailgun (dominio verificado).
- Node 18+.

## Desarrollo local
```bash
npm install
npm run dev
```

> Las funciones usan Netlify Blobs, que localmente no persisten entre reinicios. Para pruebas del backend puedes desplegar o usar Netlify CLI.

## Despliegue en Netlify
1. **Sube** este proyecto a GitHub.
2. En Netlify: **New site from Git** → selecciona el repo.
3. Configuración automática: build `npm run build`, publish `dist`, functions `netlify/functions`.
4. Variables de entorno (Site settings → Environment):
   - `MAILGUN_API_KEY` — tu API key
   - `MAILGUN_DOMAIN` — tu dominio Mailgun (ej. `mg.tudominio.com`)
   - `MAILGUN_FROM` — remitente (ej. `notificaciones@mg.tudominio.com`)
   - (Opcional) `URL` — se establece sola al desplegar; la usa la función programada para invocar `sendReminder`.

5. La función **checkExpirations** está programada **diariamente 08:00 UTC** (configurable en `netlify.toml`).

## Uso
1. Abre la app desplegada.
2. En **Ajustes**, guarda el **email receptor** de avisos.
3. Añade pólizas: el sistema calcula el vencimiento (12 o 6 meses).
4. Cada día, la función programada revisa y **envía un email** 45 días antes (una sola vez por póliza).

## Imprimir informe
Botón "Imprimir informe" (usa `react-to-print`).

## Cambiar tema
Selector en la cabecera (Azul, Oscuro verde, Rosa), se guarda en `localStorage`.

## Notas
- Si quieres emails por póliza (distintos destinatarios), añade `email` al modelo y modifica `checkExpirations` para usar `p.email`.
- El almacenamiento usa **Netlify Blobs** (`@netlify/blobs`). Si tu plan no soporta Blobs, puedes cambiar a Supabase u otra DB.
- PWA lista para instalar (iconos incluidos).

---
Hecho para: 2025-09-03
