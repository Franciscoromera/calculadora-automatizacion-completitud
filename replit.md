# calculadora-automatizacion — Completitud.ia

## Descripción
Calculadora de precios interactiva para servicios de automatización empresarial con IA de Completitud.ia. Página web estática autocontenida en un único archivo `index.html`.

## Tecnología
- HTML5 + CSS3 + JavaScript vanilla (sin frameworks)
- Google Fonts (Inter)
- Servidor: Express.js (Node.js) en puerto 5000

## Estructura
- `index.html` — Toda la aplicación (HTML, CSS, JS en un solo archivo)

## Funcionalidades
- Calculadora de 5 pasos con barra de progreso
- Cálculo de precio en tiempo real mientras el usuario selecciona opciones
- Lógica de precios basada en: tamaño de empresa, canales, volumen, integraciones y extras
- Pantalla de resultados con animación de contador, ROI estimado y payback
- 3 botones flotantes horizontales (Asistente IA, Agendar cita, WhatsApp)
- Tooltips explicativos para conceptos técnicos (RAG, VPS, voz IA)
- Kit Digital banner (hasta 12.000€ de subvención)
- Totalmente responsive (mobile-first)

## Marca
- Colores: Negro profundo (#0a0a0a), verde (#22c55e)
- Links: cal.com/francisco-romera-ozlkc9 (citas), wa.me/34742068428 (WhatsApp)
- Email: hola@completitud.com

## Archivos
- `index.html` — Toda la aplicación
- `server.js` — Servidor Express.js estático
- `package.json` — Dependencias Node.js (express)

## Workflow
- `Start application`: `node server.js` en puerto 5000
