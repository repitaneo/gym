# Gimnasio

App de entrenamiento para el móvil. Funciona sin servidor: las rutinas, el historial y los ajustes se guardan en el propio móvil.

## Archivos
- `index.html`, `sw.js`, `manifest.json` y los 3 iconos `.png`: la app. No hace falta tocarlos.
- `plan-eva.json`, `plan-marcos.json`, `plan-marcos-hiit.json`, `plan-marcos-hiit-tronco.json`: planes de ejemplo para cargar desde la app.

## Actualizar la app en GitHub
1. En el repositorio: **Add file → Upload files**. Sube los archivos de la carpeta (los que tengan el mismo nombre se sustituyen).
2. **Commit changes**.
3. Espera 1-2 minutos, cierra la app del todo en el móvil y ábrela de nuevo.
4. Si existe un `routines.json` antiguo en el repositorio, puedes borrarlo: ya no se usa.

## Cargar rutinas en la app
Pantalla **Plan**:
- Pega el JSON en el cuadro y pulsa **Cargar texto**, o usa **Elegir archivo**.
- Puedes cargar tantos JSON como quieras: las rutinas se van sumando.
- Si una rutina tiene el mismo `id` que otra ya cargada, **la sustituye** (y se pierden los ajustes de peso, series, etc. que hubieras hecho desde la app en esa rutina).
- **Ver plantilla del formato** rellena el cuadro con un ejemplo completo (una de fuerza y un circuito de intervalos).
- **Exportar copia** guarda rutinas e historial en un archivo; se recupera con **Elegir archivo**.

## Dos tipos de rutina

### Fuerza (`"type": "fuerza"`)
Ejercicios uno detrás de otro, con todas sus series seguidas. Cada ejercicio va **por repeticiones** (sin temporizador, solo marcas la serie) o **por tiempo** (plancha, calentamiento…): pulsas **Iniciar** una vez y todas las series corren solas, cada una con su cuenta atrás de actividad y su descanso, sin volver a pulsar nada.

### Intervalos (`"type": "intervalos"`): circuito por estaciones
Los ejercicios son **estaciones** y se hace una pasada completa por todas antes de empezar la siguiente ronda:

> calentamiento → ronda 1 (estación 1, 2, 3, 4, 5) → ronda 2 (estación 1, 2, 3, 4, 5) → … → última ronda

Cada estación dura `work` segundos y después hay `rest` segundos de descanso, todo automático con avisos de 3-2-1 y un pitido en cada cambio. Hay una cuenta de 5 s de preparación al empezar. Si paras, al volver a pulsar **Continuar** retoma por lo que falte. También puedes marcar a mano cada ronda de cada estación.

### Un solo control: la barra de abajo
Tanto en circuitos como en ejercicios por tiempo hay un único botón común en la barra inferior: **Iniciar / Continuar** → **Pausa** → **Seguir**. No hay que pulsar nada al acabar un descanso: el siguiente intervalo arranca solo. Mientras corre, la barra añade **+15 s**, **Saltar** (termina el paso actual y sigue) y **Parar**. En los ejercicios por repeticiones la barra no aparece.

## Formato del JSON
```json
{
  "routines": [
    {
      "id": "pierna-fuerza", "name": "Pierna (fuerza)",
      "type": "fuerza", "zona": "pierna", "minutes": 45,
      "exercises": [
        { "name": "Sentadilla", "sets": 4, "reps": "6-8", "weight": 40, "note": "Espalda recta" },
        { "name": "Plancha", "sets": 3, "time": 45, "rest": 30 }
      ]
    },
    {
      "id": "tronco-hiit", "name": "Tronco (HIIT)",
      "type": "intervalos", "zona": "tronco", "work": 45, "rest": 15, "rounds": 3, "minutes": 25,
      "warmup": [ { "name": "Movilidad de hombros", "sets": 2 } ],
      "exercises": [
        { "name": "Flexiones" },
        { "name": "Remo a un brazo", "weight": 10 },
        { "name": "Press militar", "weight": 8 }
      ]
    }
  ]
}
```

### Rutina
| Campo | Obligatorio | Qué es |
|---|---|---|
| `id` | no (se genera del nombre) | Identificador único. Si se repite, sustituye a la rutina existente. |
| `name` | sí | Nombre que verás en la app. |
| `exercises` | sí | Fuerza: lista de ejercicios en orden. Intervalos: las **estaciones** del circuito. |
| `type` | no | `"fuerza"` o `"intervalos"`. Si falta, se deduce: todo por tiempo = intervalos; si no, fuerza. |
| `zona` | no | `"pierna"`, `"tronco"` o `"completo"`. El inicio agrupa las rutinas por zona. |
| `minutes` | no | Duración orientativa. |
| `work`, `rest` | no | Segundos de trabajo y de descanso por defecto para los ejercicios por tiempo que no traigan `time`/`rest`. |
| `rounds` | solo intervalos | Número de rondas (1-20). Si falta, se usa el mayor `sets` de las estaciones, o 3. |
| `roundRest` | no, solo intervalos | Descanso (s) al acabar cada ronda, antes de la siguiente. Si falta, es el `rest` normal. |
| `warmup` | no | Lista de ejercicios por tiempo que se hacen antes. En intervalos van antes del circuito; en fuerza se añaden al principio. |

### Ejercicio (o estación)
| Campo | Qué es |
|---|---|
| `name` | Nombre (obligatorio). |
| `sets` | Series. En **fuerza** y en **warmup**. En las estaciones de intervalos no hace falta: cada estación se hace una vez por ronda. |
| `reps` | Repeticiones: un número (`10`), un rango (`"8-12"`) o una **lista con un valor por serie** (`[15, 12, 10]`). Solo en fuerza. |
| `time` | Segundos de trabajo (ejercicio por tiempo). Si falta en un ejercicio de intervalos, se usa `work`. En fuerza admite una lista por serie (`[45, 40, 35]`). |
| `rest` | Segundos de descanso. Si falta, se usa el `rest` de la rutina. |
| `weight` | Peso en kg (opcional, vale para repeticiones y para tiempo). También admite una lista con un valor por serie (`[20, 25, 30]`). |
| `note` | Nota que aparece bajo el nombre del ejercicio. |
| `equip` | Opcional. Equipamiento con el que empieza el dibujo: `"mancuernas"`, `"barra"`, `"maquina"` o `"peso corporal"`. Si no lo pones, la app lo deduce del nombre; luego lo eliges tú en el propio ejercicio y se recuerda. |
| `avatar` | Opcional. Fuerza el dibujo si el nombre no lo reconoce (por ejemplo `"plancha"`, `"remo"`, `"jalon"`, `"prensa"`). |

Reglas:
- Un ejercicio lleva `reps` **o** `time`, no los dos.
- Si usas listas, todas (`reps`, `weight`, `time`) deben tener el mismo número de valores y ese número son las series (`sets` es opcional; si lo pones, tiene que coincidir). Por ejemplo, `{ "name": "Remo", "reps": [15, 12, 10], "weight": [20, 25, 30] }` son 3 series con su peso y repeticiones cada una.
- Las listas por serie solo valen en rutinas de fuerza, no en circuitos de intervalos.
- Una rutina de `fuerza` puede llevar ejercicios por tiempo (calentamiento, planchas).
- Una rutina de `intervalos` (estaciones y calentamiento) solo admite ejercicios por tiempo; si pones `reps`, la app te avisa.
- Si el JSON tiene un error, la app indica la rutina y el ejercicio donde está.

## Pantallas
- **Inicio**: anillos con los minutos de hoy, los de la semana y las sesiones completas de la semana (con 🔥 por semanas seguidas cumpliendo el objetivo), calendario de los últimos 7 días (verde = sesión completa, rojo = incompleta, con los minutos de cada día) y, al tocar un día, sus sesiones. Los minutos salen de la hora de inicio y fin de cada entrenamiento guardado.
- **Rutinas**: tus rutinas agrupadas por zona. **Progreso**, **Historial** y **Plan** están en la barra de abajo.
- En **Plan > Perfil y objetivos** pones tu nombre, tus objetivos (minutos al día, a la semana y sesiones por semana) y el tema (oscuro, claro o el del móvil). Se guardan en el móvil, no en el JSON.

## Dibujos de los ejercicios
Cada ejercicio muestra un avatar animado (posición inicial y final). Si el ejercicio se puede hacer de varias formas, debajo del dibujo aparecen botones **Mancuernas / Barra / Máquina / Peso corporal**; la elección se guarda en la rutina y en el historial. Hay dibujo para unos 50 movimientos (sentadilla, prensa, zancadas, hip thrust, curl femoral, extensión de cuádriceps, abducción/aducción, gemelos, press, remo, jalón, dominadas, curl, tríceps, planchas, abdominales, bici, movilidad…). Los ejercicios que la app no reconoce se muestran sin dibujo; con `avatar` puedes asignarles uno.

## Durante el entrenamiento
- **Cada serie tiene sus propios valores.** En fuerza, cada fila (serie) tiene su peso y sus repeticiones (o sus segundos). Salen rellenas con lo del JSON y puedes cambiar cada una por separado. **Se guardan solos** en la rutina al salir del campo y al pulsar Siguiente, Anterior o Terminar: la próxima vez cada serie empieza con el último valor que le pusiste, sin pasar por Ajustar. Se guardan aunque luego salgas sin guardar el entrenamiento.
- **Ajustar**: cambia el número de series y aplica a las series **pendientes** solo lo que modifiques (peso, repeticiones o tiempos). Si no tocas un campo, los valores distintos de cada serie se conservan. En circuitos cambia rondas, trabajo, descanso y descanso entre rondas, y el peso de cada estación se escribe en su tarjeta. Subir pesos es decisión tuya.
- **Volver a cargar un JSON** con el mismo `id` sustituye la rutina y borra los valores por serie guardados. Si quieres conservarlos, exporta antes una copia: la copia también guarda los valores por serie.
- **Reiniciar entrenamiento**: borra las series marcadas y empieza de cero.
- **Salir sin guardar**: abandona la sesión sin registrarla.
- Una rutina cuenta como **completa** solo si marcas todas las series (en circuitos, todas las rondas de todas las estaciones). En su tarjeta verás cuántas veces la has completado y sus últimas 4 fechas: ✓ verde si estaba completa, ✗ roja si no, con "esta semana", "hace 1 semana", etc.
- **Historial** y **Progreso** (gráfica del peso por ejercicio y resumen de 8 semanas), en la barra de pestañas de abajo.

## iPhone
Ábrela en Safari, **Compartir → Añadir a pantalla de inicio** y usa siempre ese icono. Haz copias de seguridad de vez en cuando desde **Plan → Exportar copia**.
