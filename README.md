# RECIBO ALERTA — SaaS de administración de recibos y pagos (Perú)

Plataforma inteligente para administrar recibos de agua, electricidad, internet, telefonía y gas: alertas de vencimiento, detector de pagos duplicados, análisis de 6 meses, asesor de ahorro eléctrico, directorio de puntos de pago e informes PDF.

## Stack
- Next.js 16 (App Router) + React 19 + Tailwind CSS 4
- PostgreSQL + Drizzle ORM (aislamiento por `user_id` en todas las consultas; equivalente funcional a RLS)
- Auth propia con hash scrypt (nunca texto plano) + sesión httpOnly
- PWA (manifest), gráficos SVG propios, PDF con jsPDF, mapa OpenStreetMap

## Instalación
```bash
npm install
# .env: DATABASE_URL=postgresql://postgres:postgres@127.0.0.1:5432/app_db
npx drizzle-kit push
npm run dev
```

## Cuentas de prueba
- Admin: `admin@reciboalerta.pe` / `admin123` (rol admin, panel /admin)
- Usuario: regístrate en la portada y usa el asistente de bienvenida → "Cargar datos de prueba (DEMO)".

## Planes
GRATUITO (2 servicios) · HOGAR S/ 4.90 · FAMILIAR S/ 9.90. El cambio de plan es estructural; **no hay cobros reales**.

## Integraciones pendientes (estructura lista, credenciales requeridas)
| Integración | Qué falta configurar |
|---|---|
| OCR real | Instalar `tesseract.js` o API OCR (Google Vision / OCR.Space) y conectar en `/recibos`. Hoy: subida de archivo + corrección manual. |
| Push | Claves VAPID (`NEXT_PUBLIC_VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`) + Service Worker. |
| Correo | SMTP/Resend (`RESEND_API_KEY`) y plantillas. |
| WhatsApp | Meta WhatsApp Cloud API (`WHATSAPP_TOKEN`, `WHATSAPP_PHONE_ID`). |
| Google Maps embebido | `GOOGLE_MAPS_API_KEY` (hoy OpenStreetMap sin clave). |
| Pasarela de pago | Culqi / Mercado Pago / Stripe (`*_SECRET_KEY`) + webhooks de suscripción. |
| Almacenamiento privado | S3/Cloudinary con URLs firmadas (hoy se guarda nombre de archivo). |
| Confirmación oficial de pagos | Convenio con la suministradora; la app **no** afirma pagos oficiales sin fuente verificable. |

## Despliegue en Vercel
1. Sube el repo, define `DATABASE_URL` (Neon/Supabase Postgres).
2. `npx drizzle-kit push` contra esa BD.
3. Deploy; crea el admin con el script de seed o registro + actualización de rol en BD.

## Seguridad
- Contraseñas con scrypt + salt; sesiones httpOnly; panel admin por rol; datos filtrados siempre por usuario autenticado.
