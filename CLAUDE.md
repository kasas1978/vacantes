# Reglas fijas de mis apps

## Botón atrás (todas las apps)
- Desde cualquier menú o subpantalla, el botón atrás **vuelve a la pantalla anterior; nunca cierra la app**.
- Solo se puede salir cuando se está en la **pantalla de inicio**, y con un **mensaje** (confirmación tipo "Pulsa atrás otra vez para salir" o diálogo).
- En web/PWA: usar `history.pushState` + el evento `popstate` para gestionar la navegación interna.

## Texto de las normas (v3.0, vacantes-v19, 23/12/2026)
- `leyes.json`: texto literal. RD 456/2011 entero (cotejado con el BOE), Orden Ministerial 76/2011 entera (BOD 211 de 28/10/2011; el anexo va descrito, con enlace al PDF oficial), transitorias de los RD 484/2025, 852/2022 y 577/2017, y artículos citados de otras leyes. Anclas del reglamento: `a1`…`a31`, `a2-2` = 27 bis, `a2-3` = 27 ter.
- El art. 19 de la OM 76/2011 (añadido por la OM 12/2013) está copiado de la guía oficial de conciliación de Defensa: falta cotejarlo con su boletín.
- `normas.js`: visor común a las apps. `data-ley="rd456/a22"` abre un artículo; `verNorma(ref, busqueda)` desde código. El botón atrás lo cierra (está en el `popstate` de index.html): no lo quites.
- Regla del propietario: no resumir quitando cosas ni inventar. Explicación sencilla punto por punto, texto literal aparte y avisar de lo que falta. Si el BOE cambia una norma, actualiza `leyes.json` y la explicación.
- Norma `conv`: reglas y códigos de las convocatorias de Tierra del BOD 147 de 30/07/2026 (aportado por el propietario). Sin la lista de vacantes ni nombres. Es un ejemplo: si llega una convocatoria nueva, actualiza `conv` y los códigos de la pestaña Solicitud.
- No se han podido consultar: el BOD de la OM 12/2013, baremos de concurso, normas para unidades disueltas y convocatorias de la Armada y del Aire.
- En cada cambio: subir `VERSION` (index.html) y el nombre de la caché (`sw.js`). No publicar sin el permiso del propietario.
