# Cuñas de Radio Ferrisoluciones: documentación

Para quien mantenga la radio en la computadora de la ferretería (persona o agente).

## Cómo está armado este repositorio

- `cunas/*.mp3`: un archivo por cuña. La radio lee la carpeta al abrir y cada 15 minutos.
- `cunas/programacion.json`: nombre visible y reglas de cada cuña. Las reglas requieren la radio 1.2.0 o superior; la prioridad, la **1.3.0** (instalada).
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
| `prioridad` | entero mayor que 0 | `10` |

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

## Prioridad en uso (radio 1.3.0)

Entre las cuñas cuyas reglas se cumplen, suena primero la de mayor prioridad que aún no sonó en su ventana (o en el día); después sigue el turno normal.

| Prioridad | Cuñas |
|---|---|
| 100 | Cierres |
| 50 | Saludos por hora |
| 40 | Aviso de que no cerramos al almuerzo |
| 30 | Navidad |
| 20 | Clima |
| 15 | Página web por franjas (`web-franja-1` a `6`) |
| 10 | Día de la semana y demás temporadas |
| sin campo | Web, marca, agradecimiento y las originales |

`web-franja-N.mp3` son copias de cuñas web, cada una con su horario de dos horas, para que la web se repita durante el día. Si corrige la cuña original, actualice también su copia.

## Avisos de espera (botón de ayuda)

Archivos `cunas/aviso-*.mp3`. Solo suenan cuando llega un aviso (radio 1.4.0 o posterior).
La radio NO elige por la hora: el botón o el servidor debe enviar el nombre en `{"audio": "..."}`,
según la hora de Ecuador y variando entre las opciones.

| Hora | Archivos |
|---|---|
| Hasta las 12:00 | `aviso-manana-1.mp3` a `aviso-manana-3.mp3` |
| 12:00 a 18:00 | `aviso-tarde-1.mp3` a `aviso-tarde-4.mp3` |
| Desde las 18:00 | `aviso-noche-1.mp3`, `aviso-noche-2.mp3` |
| Sin hora (por defecto y respaldo) | `aviso-ayuda.mp3` |

Ejemplo para el botón:

```js
const h = Number(new Intl.DateTimeFormat("en-US", { hour: "numeric", hourCycle: "h23", timeZone: "America/Guayaquil" }).format(new Date()));
const [franja, n] = h < 12 ? ["manana", 3] : h < 18 ? ["tarde", 4] : ["noche", 2];
const audio = `aviso-${franja}-${1 + Math.floor(Math.random() * n)}.mp3`;
```

## Saludos de bienvenida (sensor de entrada)

`cunas/aviso-bienvenida-<franja>-<n>.mp3`: `manana` 1 a 7, `tarde` 1 a 8, `noche` 1 a 5.
Se envían igual que los avisos, con `{"audio": "..."}`. El sensor elige la franja por la hora y el número al azar.
