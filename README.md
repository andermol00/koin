# Koin — Lista para Netlify

App de finanzas personales (colones/dólares) con registro de pagos estilo Apple Wallet,
código de 4 dígitos y modo pantalla de inicio en iPhone.

## 1. Desplegar en Netlify (2 opciones)

**Opción A — arrastrar y soltar (la más rápida):**

1. Ve a <https://app.netlify.com/drop>
2. Arrastra **toda esta carpeta** (`koin`)
3. Netlify te da una URL tipo `https://tu-app-abc123.netlify.app`
4. (Recomendado) En *Site settings → Change site name* ponéle un nombre fácil, ej. `koin-cr` → tu URL será `https://koin-cr.netlify.app`

**Opción B — desde terminal:**

```bash
npm install -g netlify-cli
netlify deploy --prod --dir .
```

> ⚠️ Importante: la página **no puede leer pagos reales de Apple Wallet** (Apple lo bloquea por privacidad).
> Lo que sí hace esta app es recibir el pago automáticamente cuando tu **Atajo de iOS** abre la URL
> con `?monto=...&comercio=...` — se registra solo, con la animación de Apple Pay.

### Badge "Powered by Netlify"

Netlify inyecta un badge abajo a la derecha en sitios del plan gratuito. Esta app **lo oculta
automáticamente** con CSS y JavaScript al cargar. (La eliminación oficial es con el plan de pago;
el ocultamiento visual ya viene aplicado.)

## 2. Código de 4 dígitos

- **Primera vez** que abrís la app: te pide crear un código de 4 dígitos (y confirmarlo).
- Después **no se vuelve a preguntar** en ese dispositivo: la sesión queda abierta.
- Solo pedirá código de nuevo si cambiás de iPhone, usás otro navegador o borrás los datos del sitio.
- Los datos (cuentas, movimientos, código) viven en el almacenamiento local del navegador.

## 3. Agregar a la pantalla de inicio de iPhone (se ve como app nativa)

1. Abrí la URL en **Safari** (no en Chrome)
2. Tocá el botón **Compartir** (cuadro con flecha)
3. Elegí **«Agregar a pantalla de inicio»**
4. Ponéle el nombre que quieras (ej. `Koin`) y **Agregar**

Al abrirla desde el ícono se abre a pantalla completa, sin barra de Safari, con la página
**fija** (no se mueve ni rebota): solo el contenido interno hace scroll, igual que una app nativa.
La app funciona hasta sin internet (gracias al service worker).

## 4. Registro automático de pagos con Atajos de iOS

1. Abrí la app **Atajos** → **+** para crear un atajo
2. Nombre: `Registrar pago Koin`
3. Agregá estas acciones en orden:
   - **«Pedir entrada»** → texto: `Comercio` (y otra instancia para `Monto`)
   - **«Abrir URL»** → pegá el enlace que aparece en la pestaña **Wallet/Atajos** de la app,
     por ejemplo:
     `https://koin-cr.netlify.app/?monto=[Monto]&comercio=[Comercio]&tarjeta=[Tarjeta]`
     (reemplazá los corchetes por las variables de «Pedir entrada»)
4. Ejecutá el atajo desde el **widget**, la **Pantalla de bloqueo** o «Ejecutar atajo»
5. La app se abre, registra el gasto, descuenta el saldo y muestra la notificación tipo Dynamic Island

**Truco automático:** comprá una etiqueta **NFC** barata, pegala en tu cartera o el celular del trabajo y creá una
automatización personal en Atajos: *«Al escanear etiqueta NFC → Ejecutar atajo Registrar pago»*.
Así, un toque registra el pago sin escribir nada.

## Archivos

| Archivo | Qué hace |
|---|---|
| `index.html` | La app completa (HTML + CSS + JS) |
| `manifest.webmanifest` | Datos para instalar como app |
| `sw.js` | Service worker: offline y arranque rápido |
| `netlify.toml` | Headers y configuración de Netlify |
| `icon-192.png` / `icon-512.png` / `apple-touch-icon.png` | Iconos de la app |
