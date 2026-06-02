# ValorBiz — Plataforma de Valuación de Negocios

## Archivos
- `landing.html` — Landing page con captura de datos, pago Stripe y agenda Calendly
- `dashboard.html` — Dashboard de análisis financiero por cliente
- `index.html` — Entrada principal (redirige al landing)
- `vercel.json` — Configuración de rutas para Vercel

## Deploy en Vercel (5 minutos)

### Paso 1: Subir a GitHub
1. Ve a [github.com](https://github.com) → New repository
2. Nombre: `valorbiz` → Create repository
3. Sube los 4 archivos: `landing.html`, `dashboard.html`, `index.html`, `vercel.json`

### Paso 2: Publicar en Vercel
1. Ve a [vercel.com](https://vercel.com) → Sign up con tu cuenta GitHub
2. Clic en **Add New Project**
3. Selecciona tu repositorio `valorbiz`
4. Clic en **Deploy** → listo en 30 segundos

### Paso 3: Configurar tus credenciales
Edita `landing.html` y reemplaza:
```js
const STRIPE_PK    = 'pk_live_TU_CLAVE';
const SUPABASE_URL = 'https://TU_PROYECTO.supabase.co';
const SUPABASE_KEY = 'TU_ANON_KEY';
const CALENDLY_URL = 'https://calendly.com/abelardonavarro/new-meeting';
```

### URLs finales
- Landing: `https://valorbiz.vercel.app`
- Dashboard: `https://valorbiz.vercel.app/dashboard`

## Compartir por WhatsApp
Una vez en Vercel, comparte directamente:
`https://valorbiz.vercel.app`
