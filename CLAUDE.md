# Reglas fijas de mis apps

## Botón atrás (todas las apps)
- Desde cualquier menú o subpantalla, el botón atrás **vuelve a la pantalla anterior; nunca cierra la app**.
- Solo se puede salir cuando se está en la **pantalla de inicio**, y con un **mensaje** (confirmación tipo "Pulsa atrás otra vez para salir" o diálogo).
- En web/PWA: usar `history.pushState` + el evento `popstate` para gestionar la navegación interna.
