# TurnoBarber

Fila de turnos en línea para barberías. El cliente ve cuánta gente hay antes de salir de casa, escoge su corte del catálogo y toma turno sin crear cuenta. El barbero maneja su fila, su catálogo y sus ganancias desde un panel.

## Archivos
- `index.html`: página de clientes. Se abre con `index.html?b=enlace-de-la-barberia`.
- `panel.html`: panel del barbero (correo y contraseña).
- `style.css`, `config.js`: estilo compartido y datos de conexión.

## Cómo usarlo
1. Abre `panel.html`, crea tu cuenta y tu barbería.
2. Copia el enlace para clientes (o conviértelo en código QR) y compártelo.
3. Cada día: **Abrir negocio**. Al terminar: **Cerrar negocio** (limpia la fila).

## Publicar en GitHub Pages
Sube estos archivos a un repositorio, entra a *Settings → Pages* y elige la rama principal. Después agrega la URL de tu sitio en Supabase: *Authentication → URL Configuration*.

## Seguridad
- `config.js` solo lleva la clave **publishable**, que es pública por diseño. Nunca subas la clave secret ni service_role.
- La base usa seguridad por fila: cada dueño solo ve su barbería. Los clientes solo usan tres funciones (`ver_fila`, `tomar_turno`, `cancelar_turno`).

## Pendiente
Archivo `schema.sql` con la base de datos, captcha contra turnos falsos, avisos por WhatsApp y planes de pago.
