# Cuñas de Radio Ferrisoluciones: documentación

Para quien mantenga la radio en la computadora de la ferretería (persona o agente).

## Cómo está armado este repositorio

- `cunas/*.mp3`: un archivo por cuña. La radio lee la carpeta al abrir y cada 15 minutos.
- `cunas/programacion.json`: nombre visible y reglas de cada cuña. Las reglas requieren la radio **1.2.0** (ya instalada).
- Un audio sin entrada en el JSON suena a toda hora. Suba siempre audio y regla en el mismo commit.

## Cambiar la programación (sin compilar nada)

Edite `cunas/programacion.json` y haga commit. No hace falta tocar la radio.

| Campo | Formato | Ejemplo |
|---|---|---|
| `archivo` | obligatorio, igual al nombre del MP3 | `"web-pasos.mp3"` |
| `nombre` | texto que muestra la radio | `"Web: tres pasos"` |
| `horas` | `"HH:MM-HH:MM"`, 24 h; la hora final no se incluye | `"12:00-14:00"` |
| `dias` | lista: `lun mar mie jue vie sab dom` | `["sab","dom"]` |
| `fechas` | `"MM-DD..MM-DD"`, incluye ambos días, puede cruzar el año | `"12-26..01-31"` |
| `clima` | lista: `lluvia`, `sol`, `nublado` | `["lluvia"]` |

- Con varias reglas, deben cumplirse todas.
- Un `horas` o `fechas` mal escrito hace que la cuña no suene.
- JSON sin comentarios ni comas sobrantes; si queda mal, la radio conserva la programación anterior.
- Para quitar una cuña: borre el MP3 y su entrada. Para corregirla: reemplace el MP3 con el mismo nombre.

Antes de subir un cambio:

```bash
python3 -m json.tool cunas/programacion.json > /dev/null && echo "JSON correcto"
```

## Grupos de nombres

`navidad-`, `temporada-`, `fin-`, `ano-`, `clima-`, `lluvia-`, `sol-`, `nublado-`, `dia-`, `dia2-`, `hora-`, `web-`, `marca-`, `gracias-`, `cierre-`, `horario-`.
Los `ferri-*.mp3` son las 8 cuñas originales: no renombrarlas.

## Cómo se hicieron los audios

- ElevenLabs, modelo `eleven_v4`, endpoint `text-to-dialogue`: cada cuña es una sola conversación (no se pegan frases sueltas).
- Voces: «Vivi» (ella) y «Dream Notes Voz Grave» (él).
- Volumen cercano a −17 LUFS, pico máximo cercano a −1,5 dBFS, MP3 44,1 kHz 128 kbps.
- Trato de usted. Sin precios ni descuentos. Verificar productos en ferrisoluciones.com/productos.json (no hay luces navideñas aunque figuren en el catálogo).
- Envíos dentro de Machachi por Flash o en carrera, con costo según el transporte.
- Los guiones y los scripts de generación están en el Mac del dueño (`FerriRadio/cunas-v3/`).

## Para el agente de la radio: si hay que compilar

El código de la 1.2.0 no está en el Mac donde se hicieron las cuñas, así que aquí no se describe su interior. Revise el código antes de cambiar algo.

Mejora recomendada: **prioridad**. Hoy una regla limita cuándo suena una cuña, pero no le da preferencia: se turna con todas las demás. Con muchas cuñas activas, un cierre (ventana de 20 minutos) o un saludo por hora puede no llegar a sonar.

Propuesta:

1. Admitir en el JSON un campo opcional `"prioridad"` (entero; sin campo = 0).
2. Al elegir la siguiente cuña entre las que cumplen sus reglas, poner primero la de mayor prioridad que aún no sonó dentro de su ventana; después, el turno normal.
3. Ignorar el campo si no es un número, para no romper archivos anteriores.
4. Probar con: un cierre a las 19:10, una cuña de clima y veinte cuñas sin regla.
5. Publicar como versión nueva y actualizar este documento.
