# Gimnasio

App de entrenamiento para el móvil. Funciona sin servidor: las rutinas, el historial y los ajustes se guardan en el propio móvil.

## Archivos
- `index.html`, `sw.js`, `manifest.json` y los 3 iconos `.png`: la app. No hace falta tocarlos.
- `plan-eva.json`, `plan-marcos.json`, `plan-marcos-hiit.json`: planes de ejemplo para cargar desde la app.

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
- **Ver plantilla del formato** rellena el cuadro con un ejemplo completo.
- **Exportar copia** guarda rutinas e historial en un archivo; se recupera con **Elegir archivo**.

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
      "type": "intervalos", "zona": "tronco", "work": 45, "rest": 15, "minutes": 25,
      "exercises": [
        { "name": "Flexiones", "sets": 4 },
        { "name": "Remo a un brazo", "sets": 4, "weight": 10 }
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
| `exercises` | sí | Lista de ejercicios, en orden. |
| `type` | no | `"fuerza"` o `"intervalos"`. Si falta, se deduce: todo por tiempo = intervalos; si no, fuerza. |
| `zona` | no | `"pierna"`, `"tronco"` o `"completo"`. La pantalla de inicio agrupa las rutinas por zona. |
| `minutes` | no | Duración orientativa. |
| `work`, `rest` | no | Solo para tiempo: segundos de actividad y de descanso por defecto. Los ejercicios que no traigan `time`/`rest` usan estos. |

### Ejercicio
| Campo | Qué es |
|---|---|
| `name` | Nombre (obligatorio). |
| `sets` | Número de series. |
| `reps` | Repeticiones: un número (`10`) o un rango (`"8-12"`). Ejercicio por repeticiones: **sin temporizador**, solo marcas la serie. |
| `time` | Segundos de actividad. Ejercicio por tiempo: botón ▶ con cuenta atrás de actividad y después de descanso. |
| `rest` | Segundos de descanso entre series (solo ejercicios por tiempo; tras la última serie no hay descanso). |
| `weight` | Peso en kg (opcional, vale para repeticiones y para tiempo). |
| `note` | Nota que aparece bajo el nombre del ejercicio. |

Reglas:
- Un ejercicio lleva `reps` **o** `time`, no los dos.
- Una rutina de `fuerza` puede llevar ejercicios por tiempo (calentamiento, planchas).
- Una rutina de `intervalos` solo admite ejercicios por tiempo; si pones `reps`, la app te avisa.
- No hay rotaciones entre ejercicios: se hacen todas las series de uno y se pasa al siguiente.
- Si el JSON tiene un error, la app indica la rutina y el ejercicio donde está.

## Durante el entrenamiento
- **Ajustar**: cambia series, repeticiones o actividad/descanso, y peso. Se guarda en la rutina para la próxima vez. Subir pesos es decisión tuya.
- **Reiniciar entrenamiento**: borra las series marcadas y vuelve al primer ejercicio.
- **Salir sin guardar**: abandona la sesión sin registrarla.
- Una rutina cuenta como **completa** solo si marcas todas las series. En su tarjeta verás cuántas veces la has completado y sus últimas 4 fechas: ✓ verde si estaba completa, ✗ roja si no, con "esta semana", "hace 1 semana", etc.
- **Historial** y **Progreso** (gráfica del peso por ejercicio y resumen de 8 semanas).

## iPhone
Ábrela en Safari, **Compartir → Añadir a pantalla de inicio** y usa siempre ese icono. Haz copias de seguridad de vez en cuando desde **Plan → Exportar copia**.
