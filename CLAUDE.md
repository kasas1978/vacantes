# Vacantes (vacantes.appsfas.com)

PWA estática sin dependencias sobre vacantes y destinos militares: `index.html` (toda la app), `leyes.json` + `normas.js` (texto literal de las normas y visor), `privacidad.html`, `sw.js`. No es oficial.

## Reglas comunes (iguales en todos los repositorios; 25/12/2026)

### Cómo trabajar
- Responde en español, directo y sin tecnicismos. Sin preámbulos, sin contar los pasos y sin resumen final: solo el resultado y las dudas.
- Lee antes de escribir y no releas lo que no ha cambiado.
- Edita solo lo que cambia; no reescribas archivos enteros ni repitas código sin cambios.
- No decidas por tu cuenta: pregunta antes y da todas las opciones de una vez, con pros y contras.
- Si ves un error, un riesgo o una idea excesiva, dilo claramente.
- Prueba antes de dar algo por terminado. Si no puedes probarlo, dilo.

### Publicar
- `main` es lo publicado: GitHub Pages lo sube solo. No borres ni cambies `CNAME`.
- No subas ni fusiones nada en `main` sin confirmación expresa del propietario. Antes di repositorio y rama.
- En cada cambio de la app sube la versión y la caché (abajo se dice dónde); si no, no sale el aviso «Actualizar».
- Nunca guardes contraseñas ni tokens en el repositorio.
- El repositorio es público: en `CLAUDE.md`, `NOTAS.md` y los commits, ni datos personales ni nada de documentos internos.

### Botón atrás
- Desde cualquier menú, ventana o subpantalla vuelve a la pantalla anterior; nunca cierra la app.
- Solo se sale desde la pantalla de inicio y con un aviso. En web: `history.pushState` + `popstate`.

### Contenido
- No inventes nada. No resumas quitando cosas: explicación punto por punto, texto literal aparte y avisar de lo que no se incluya.
- Si cambia una norma, actualiza el texto literal y la explicación.

## Versión
- Sube `VERSION` en `index.html` y `vacantes-vN` en `sw.js`.

## Lista de control (no repetir cotejos)
- Antes de decir que algo está bien, mal o pendiente, ejecuta `python3 control.py` y responde con eso. `CONTROL.md` dice qué se revisó, contra qué y cuándo.
- Revisa solo lo que el programa marque (texto cambiado, norma cambiada, sin revisar) o lo que alguien avise. No vuelvas a cotejar el resto ni pidas al propietario documentos ya usados.
- Después de cotejar un apartado cambiado: `python3 control.py --revisado CLAVE "qué se comprobó"`. Nunca lo apuntes sin haberlo comprobado. Si cambia el BOE, primero `leyes.json` y la explicación, y luego `--boe-revisado NORMA`.
- Ejecútalo antes de cada publicación. «Al día» significa sin cambios desde su revisión, no que sea imposible un error.
- Pantalla, función o norma nueva: el programa avisa de que no está en la lista. Añádela a `apartados` en `control.json` (o a `no_es_contenido` si es solo funcionamiento). Estos archivos no forman parte de la app: no van en `sw.js` ni suben versión.

## Texto de las normas (v3.0, vacantes-v19, 23/12/2026)
- `leyes.json`: texto literal. RD 456/2011 entero (cotejado con el BOE), Orden Ministerial 76/2011 entera (BOD 211 de 28/10/2011; el anexo va descrito, con enlace al PDF oficial), transitorias de los RD 484/2025, 852/2022 y 577/2017, y artículos citados de otras leyes. Anclas del reglamento: `a1`…`a31`, `a2-2` = 27 bis, `a2-3` = 27 ter.
- El art. 19 de la OM 76/2011 (añadido por la OM 12/2013) está copiado de la guía oficial de conciliación de Defensa: falta cotejarlo con su boletín.
- `normas.js`: visor común a las apps. `data-ley="rd456/a22"` abre un artículo; `verNorma(ref, busqueda)` desde código. El botón atrás lo cierra (está en el `popstate` de index.html): no lo quites.
- Norma `conv`: reglas y códigos de las convocatorias de Tierra del BOD 147 de 30/07/2026 (aportado por el propietario). Sin la lista de vacantes ni nombres. Es un ejemplo: si llega una convocatoria nueva, actualiza `conv` y los códigos de la pestaña Solicitud.
- No se han podido consultar: el BOD de la OM 12/2013, baremos de concurso, normas para unidades disueltas y convocatorias de la Armada y del Aire.
