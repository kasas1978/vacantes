# Lista de control

Se genera sola con `control.py`: no la edites a mano. Dice qué se ha revisado, contra qué y cuándo.
Para saber si algo ha cambiado desde entonces: `python3 control.py`.

| Clave | Apartado | Contra qué | Revisado | Versión | Qué se comprobó |
|---|---|---|---|---|---|
| `t0` | Plazos | RD 456/2011, OM 76/2011 y Ley 39/2015 | **SIN REVISAR** |  |  |
| `t1` | Permanencia | RD 456/2011, OM 76/2011 y RD 484/2025 | **SIN REVISAR** |  |  |
| `t2` | Asignación | RD 456/2011 y OM 76/2011 | **SIN REVISAR** |  |  |
| `t4` | Solicitud | OM 76/2011, RD 456/2011, Ley 39/2015 y BOD 147 de 30/07/2026 | **SIN REVISAR** |  |  |
| `t5` | Incorporación | RD 456/2011, art. 24, y OM 76/2011 | **SIN REVISAR** |  |  |
| `t6` | Cese y límites | RD 456/2011, Ley 39/2007 y LO 8/2014 | **SIN REVISAR** |  |  |
| `t7` | Familia, salud y comisiones | RD 456/2011, OM 76/2011 y Ley 29/2011 | **SIN REVISAR** |  |  |
| `t3` | Texto de las normas (qué hay y qué no) | leyes.json | **SIN REVISAR** |  |  |
| `permanencia-reglas` | Calculadora de permanencia (reglas) | RD 456/2011, arts. 7, 14 y 22 | **SIN REVISAR** |  |  |
| `solicitud-reglas` | Plazo de solicitud (reglas) | OM 76/2011, art. 10.6, y Ley 39/2015, art. 30 | **SIN REVISAR** |  |  |
| `incorporacion-reglas` | Plazo de incorporación (reglas) | RD 456/2011, arts. 22 y 24, y OM 76/2011, art. 17 | **SIN REVISAR** |  |  |
| `asignacion-reglas` | Formas de asignación (textos) | RD 456/2011, arts. 8 a 12 y 16, y OM 76/2011, arts. 7 y 8 | **SIN REVISAR** |  |  |
| `norma-rd456` | Texto: RD 456/2011, Reglamento de destinos del personal militar profesional | BOE | 28/12/2026 | 3.0 | Texto literal idéntico al del BOE, artículo a artículo (comparado con un programa) |
| `norma-om76` | Texto: Orden Ministerial 76/2011, de destinos y comisiones de servicio | BOD | 28/12/2026 | 3.0 | Texto idéntico al del BOD 211 de 28/10/2011 (comparado con un programa) e igual al de Conciliación. El art. 19 y el criterio de 2021 están copiados de la guía oficial; el anexo va descrito |
| `norma-conv` | Texto: Convocatoria de vacantes de Tierra, julio de 2026 | BOD | **SIN REVISAR** |  |  |
| `norma-rd484` | Texto: RD 484/2025: disposición transitoria | BOE | 28/12/2026 | 3.0 | Texto literal idéntico al del BOE, artículo a artículo (comparado con un programa) |
| `norma-rd852` | Texto: RD 852/2022: disposición transitoria | BOE | 28/12/2026 | 3.0 | Texto literal idéntico al del BOE, artículo a artículo (comparado con un programa) |
| `norma-rd577` | Texto: RD 577/2017: disposiciones transitorias | BOE | 28/12/2026 | 3.0 | Texto literal idéntico al del BOE, artículo a artículo (comparado con un programa) |
| `norma-l39` | Texto: Ley 39/2007, de la carrera militar | BOE | 28/12/2026 | 3.0 | Texto literal idéntico al del BOE, artículo a artículo (comparado con un programa) |
| `norma-l39_15` | Texto: Ley 39/2015, del procedimiento administrativo común | BOE | 28/12/2026 | 3.0 | Texto literal idéntico al del BOE, artículo a artículo (comparado con un programa) |
| `norma-l8` | Texto: Ley 8/2006, de Tropa y Marinería | BOE | 28/12/2026 | 3.0 | Texto literal idéntico al del BOE, artículo a artículo (comparado con un programa) |
| `norma-lo8` | Texto: LO 8/2014, de régimen disciplinario | BOE | 28/12/2026 | 3.0 | Texto literal idéntico al del BOE, artículo a artículo (comparado con un programa) |
| `norma-l29` | Texto: Ley 29/2011, de víctimas del terrorismo | BOE | 28/12/2026 | 3.0 | Texto literal idéntico al del BOE, artículo a artículo (comparado con un programa) |
| `norma-rd462` | Texto: RD 462/2002, de indemnizaciones por razón del servicio | BOE | 28/12/2026 | 3.0 | Texto literal idéntico al del BOE, artículo a artículo (comparado con un programa) |

## Hay que mirarlo a mano

- BOD: ¿ha cambiado la Orden Ministerial 76/2011 (o ha salido la que la sustituya)? No está en el BOE y el programa no lo ve.
- Convocatorias: ¿hay una nueva con otras reglas o códigos? La de la app es la del BOD 147, de 30/07/2026 (norma `conv` y pestaña Solicitud).
- RD 484/2025, 852/2022 y 577/2017: el BOE no tiene texto consolidado; el programa solo ve si otra norma los modifica.
- `om76` es la misma que en Conciliación: si cambia, actualiza las dos.

## Sin confirmar

- Artículo 19 de la OM 76/2011 y criterio de 2021: copiados de la guía oficial de conciliación. No se ha visto el boletín de la OM 12/2013.
