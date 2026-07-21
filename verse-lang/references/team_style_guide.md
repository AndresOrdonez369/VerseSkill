# Verse Style Guide — UEFN Team

> **Fuente de autoridad** para el pre-review con IA y para code reviews humanos.
> Combina las prácticas internas del equipo con las convenciones oficiales de Epic Games
> y nuestro enfoque de programación orientada a expresiones.
> Cada vez que encontremos un anti-patrón nuevo en review, lo agregamos aquí.

**Cómo se usa este documento**
- **Como guía de equipo / aprendizaje:** léelo de arriba a abajo; cada regla trae ejemplos `BIEN` / `MAL`.
- **Como reglas para asistentes de IA en VSCode:** guárdalo como `.github/copilot-instructions.md` (Copilot lo lee automáticamente) o pásalo como contexto a Claude. La sección §0 configura el editor.
- **Como checklist de code review:** salta directo al final (§11 *Code Review Checklist*).

> **Regla de oro:** cuando una duda de sintaxis no esté cubierta aquí, manda la documentación oficial (Book of Verse) — esa es la autoridad última del *lenguaje*; este documento es la autoridad del *estilo del equipo*.

---

## 0. Configuración de VSCode

Nuestro formato exige **4 espacios, nunca tabs**. Agrega esto a tu `settings.json` (workspace o usuario) para que el editor lo respete en archivos `.verse`:

```json
{
  "[verse]": {
    "editor.insertSpaces": true,
    "editor.tabSize": 4,
    "editor.detectIndentation": false,
    "editor.trimAutoWhitespace": true
  },
  "files.trimTrailingWhitespace": true,
  "files.insertFinalNewline": true
}
```

---

## 1. Convenciones de Nombres (Naming)

> *Nota: todo el código y los comentarios internos del código deben estar en inglés.*

| Elemento | Convención | Ejemplo |
|---|---|---|
| Tipos / Clases / Structs / Interfaces | `lower_snake_case` | `clash_room_enemy_device`, `damageable`, `item_stats` |
| **Tipos** de enum | `lower_snake_case` | `game_state`, `team_id` |
| **Valores** de enum | `PascalCase` | `game_state.InGame`, `team_id.Neutral` |
| Módulos, Métodos y Funciones | `PascalCase` | `ActivateByForce()`, `OnPlayerJoined()` |
| Variables y Parámetros | `PascalCase` | `CurrentEnemies`, `RemainingTime`, `RoomTag` |
| Constantes (inmutables) | `PascalCase` | `MaxPlayerCount`, `DefaultTimeout` |
| Archivos | `snake_case.verse` | `round_manager.verse`, `enemy_device.verse` |

> ⚠ **Corrección (2026-06):** una versión previa de esta tabla marcaba los *valores* de enum como `lower_snake_case`. Se actualizó a **`PascalCase`** porque (a) es lo que usan los enums nativos de Epic (`text_justification.Left`, etc.) y no se pueden renombrar, (b) es lo que usa el capítulo de enums del Book of Verse (`direction.North`), y (c) es lo que ya usaban los ejemplos de esta misma guía (`team_id.Blue`). Mantener PascalCase nos da consistencia entre nuestros enums y los de la plataforma.

**Reglas:**
- **Nada de abreviaturas crípticas.** Preferimos código legible. `class_and_team_selector_device` sí; `classteam_selec_dev` no.
- **Acrónimos en mayúsculas:** si usas siglas conocidas, déjalas en mayúsculas (`XP`, `ID`, `UI`).
- **Booleanos (`logic`):** llevan prefijo verbal: `IsActive`, `HasJoined`, `CanShoot`.

---

## 2. Eventos y Handlers

Distinción estricta entre la **declaración** de un evento y la **función** que reacciona a él.

- **Eventos:** NO uses el prefijo `On`. Usa el sufijo `Event`.
  - *Bien:* `PlayerConnectedEvent` — *Mal:* `OnPlayerConnectedEvent`
- **Handlers (métodos suscritos):** SÍ usan el prefijo `On`.
  - *Bien:* `OnPlayerConnected()` — *Mal:* `PlayerConnected()`
- **Suscripciones seguras:** toda suscripción debe tener su `Unsubscribe`. Guarda el `cancelable` retornado y límpialo; no resuscribas en cada ronda sin cancelar la anterior (evita *memory leaks*).

```verse
# BIEN: se guarda la suscripción y se limpia al terminar la ronda
var ConnectionSub:?cancelable = false

StartRound():void =
    set ConnectionSub = option{PlayerConnectedEvent.Subscribe(OnPlayerConnected)}

EndRound():void =
    if (Sub := ConnectionSub?):
        Sub.Cancel()
        set ConnectionSub = false
```

---

## 3. Formato y Sintaxis

### Indentación y espaciado
- **Nunca uses tabs.** Siempre 4 espacios por nivel (ver §0 para configurar VSCode).
- **Espacios en operadores:** siempre un espacio antes y después de operadores de asignación y comparación (`=`, `:=`, `+=`, `<`, `>`, etc.).

```verse
# BIEN: consistente y fácil de leer
Logger:log = log{Channel := log_clash_room_enemy_device}
NewAge := 24 + (2 * 5)
var EliminationsPerTeam:[team_id]int = map:
    team_id.Blue => 0
    team_id.Red => 0

# MAL: inconsistente, difícil de leer
Logger:log=log{Channel:=log_clash_room_enemy_device}
NewAge:= 24+(2*5)
```

### Separadores visuales
Usa un comentario separador justo antes de cada definición de función (con una línea en blanco arriba) para mejorar la legibilidad:

```verse
    #-----------------------------------------------------------------------------------------
    OnBegin<override>()<suspends>:void =
        if (DebugMode?):
            # ...

    #-----------------------------------------------------------------------------------------
    Activate():void =
        Logger.Print("CurrentEnemies {CurrentEnemies} < MaxEnemies {MaxEnemies}")
```

---

## 4. Todo es un Valor (Expression-Oriented)

En Verse no hay *statements* tradicionales: todo es una expresión que produce un valor (incluidos `if`/`else`, `for`, `case`, `block`). **Exigimos** aprovechar esto para escribir código funcional y evitar variables mutables (`var`) innecesarias.

### Ejemplo 1 — Control de flujo como valor (`if`/`else`, `case`)

```verse
# MAL (estilo imperativo)
var Label:string = "Default"
if (Score > 100):
    set Label = "High Score"
else:
    set Label = "Low Score"

# BIEN (orientado a expresiones)
Label := if (Score > 100) then "High Score" else "Low Score"

# BIEN (case para inicializar)
DifficultyLabel := case (CurrentDifficulty):
    game_difficulty.Easy => "Beginner"
    game_difficulty.Hard => "Expert"
```

### Ejemplo 2 — Bucles `for` (mapeo y filtrado inline)
El `for` retorna un array directamente; el filtro va en la cabecera, no dentro con un `if`.

```verse
# MAL (imperativo con var + append)
var Result:[]int = array{}
for (X : Numbers):
    if (Mod[X, 2] = 0):
        set Result += array{X * 2}

# BIEN (el for ES la expresión que construye el array)
Result := for (X : Numbers, Mod[X, 2] = 0) { X * 2 }
```

> Verse ofrece varias sintaxis equivalentes para el cuerpo del `for`: llaves `{ ... }`, la forma de bloque con `do:`, y la forma de punto `. ` para una sola expresión. Elige una y sé consistente. La forma de bloque para varias cláusulas:
> ```verse
> Result := for:
>     X : Numbers
>     Mod[X, 2] = 0
> do:
>     X * 2
> ```

### Ejemplo 3 — Bloques de cálculo
Un `block` evalúa a su última expresión:

```verse
# BIEN
Result := block:
    TempA := Base * 2
    TempB := TempA + 5
    TempB * 3
```

---

## 5. Failure Contexts y Transacciones (`<decides>`, `<transacts>`)

El **fallo (failure)** es el mecanismo principal de control de flujo en Verse, no las excepciones ni los booleanos.

- Si una función puede fallar, declara **`<decides>`**. No retornes *sentinels* (`-1`, valores mágicos) ni booleanos tipo "succeed flag".
- Maneja todo `<decides>` con `if`, con el *query operator* `?`, o con `option`.
- **`<transacts>` (rollback automático):** decláralo cuando la función muta estado **y** puede fallar a mitad de camino. Si falla, Verse revierte automáticamente cualquier cambio (`set`, etc.) hecho dentro de ese contexto. No lo pongas "por si acaso" en funciones puras (usa `<computes>` ahí).

```verse
# BIEN: fallo como validación limpia + rollback automático
PurchaseItem(Item:game_item)<transacts><decides>:void =
    Price := Item.GetEffectiveValue[]
    Price <= Gold              # falla y aborta si no hay oro suficiente
    set Gold -= Price          # se descuenta
    AddItem[Item]              # si esto falla (p.ej. peso máximo), el oro se devuelve solo
```

### `option` sobre *sentinels*
Usa siempre `option{T}` o tipos opcionales `?T` cuando un valor pueda estar ausente. Desempaqueta siempre con `if (Value := MaybeValue?)`. Nada de valores mágicos vacíos.

```verse
# BIEN
FindPlayerByName(Name:string)<decides>:player = # ...

if (Found := FindPlayerByName[InputName]):
    Greet(Found)
else:
    Logger.Print("Player not found")
```

---

## 6. Desacoplamiento e Interfaces (Arquitectura)

Código altamente acoplado es frágil. Si un device conoce todos los métodos y detalles internos de otro device específico, será difícil de mantener o reusar.

- **Depende de abstracciones, no de implementaciones.** Usa `interface` para definir contratos.
- **Inyección de dependencias:** pasa referencias por `@editable` o por parámetros, en lugar de buscar devices de forma global o anidada.

```verse
# ANTI-PATRÓN (alto acoplamiento): la torreta conoce la clase interna del jugador
turret_device := class(creative_device):
    Attack(Target:player_character):void =
        set Target.Health -= 10.0
        Target.PlayHurtAnimation()
```

```verse
# CORRECTO (desacoplado mediante interface)
damageable := interface:
    TakeDamage(Amount:float):void

# La torreta solo interactúa con el contrato
turret_device := class(creative_device):
    Attack(Target:damageable):void =
        Target.TakeDamage(10.0)

# El jugador implementa la interfaz
player_character := class(damageable):
    var Health:float = 100.0
    TakeDamage<override>(Amount:float):void =
        set Health -= Amount
```

---

## 7. Concurrencia (`spawn`, `sync`, `race`, `rush`, `branch`)

Cada primitivo tiene un uso específico. Todos los estructurados (`sync`, `race`, `rush`, `branch`) requieren el efecto `<suspends>`.

| Primitivo | Comportamiento |
|---|---|
| `spawn{}` | *Fire-and-forget* fuera del flujo estructurado. NO esperas el resultado. |
| `sync:` | Ejecuta tareas en paralelo y espera a **TODAS**. |
| `race:` | Espera a la **PRIMERA** que termine y **cancela** las demás. |
| `rush:` | Espera a la primera que termine pero **NO cancela** las demás (siguen en background). |
| `branch:` | Lanza la tarea en el flujo lógico actual y continúa sin esperar; se cancela sola al salir del scope que la contiene. |

> Diferencia clave `race` vs `rush`: ambas continúan con el primer resultado; la diferencia es la **cancelación** (race cancela a los perdedores, rush los deja correr).

**Reglas duras:**
- Todo **loop infinito** dentro de un `async`/`spawn` debe tener un `Sleep()` o un `await` a un evento. De lo contrario, congela/crashea el juego.
- Toda tarea `<suspends>` debe ser cancelable o tener una condición lógica de salida. Las tareas zombie destruyen el rendimiento.

```verse
# BIEN: loop con punto de cesión (Sleep) y salida basada en estado
RunSpawner()<suspends>:void =
    loop:
        if (not IsRoundActive?):
            break
        SpawnWave()
        Sleep(WaveInterval)
```

---

## 8. Devices, `@editable` y Estado

- **`@editable` solo para diseño de nivel** (configuración que se ajusta en UEFN). Las variables internas van privadas u ocultas.
- **Opcionalidad segura:** si un `@editable` device puede quedar sin asignar en UEFN, decláralo como `?trigger_device` (u opcional correspondiente) y maneja el desempaquetado.
- **Estado inmutable por defecto:** una variable no debe ser `var` salvo que necesites mutar su valor explícitamente. Reusar valores constantes hace el código predecible y rápido.

```verse
# BIEN: device opcional manejado con seguridad
@editable var StartTrigger:?trigger_device = false

OnBegin<override>()<suspends>:void =
    if (Trigger := StartTrigger?):
        Trigger.TriggeredEvent.Subscribe(OnStart)
```

---

## 9. Comentarios y Documentación

- **Todo método/función requiere documentación**: explica *qué* hace y *por qué*. Todo en inglés.
- **Comentarios de bloque:** usa `<# ... #>` para varias líneas o *doc strings* en APIs públicas.
- **Comentarios de línea:** usa `#` para contexto dentro de la lógica.
- **No comentes código muerto. Bórralo.** El control de versiones se encarga de recordarlo.
- **TODOs con autor y ticket:** `# TODO(Camilo, JIRA-123): Refactor state machine.`

---

## 10. Anti-patrones (Auto-reject en review)

Cualquiera de estos puntos es motivo de **rechazo automático**:

1. Código altamente acoplado usando implementaciones concretas en vez de `interface` cuando hay múltiples actores.
2. Ignorar la programación orientada a expresiones: crear `var` vacíos para llenarlos en un `for` imperativo en vez de `Array := for (X : Y, Cond) { Z }`.
3. Manejo incorrecto de eventos: nombrar un evento como `OnAlgoEvent`, o no limpiar la suscripción (leaks).
4. Cualquier `<decides>` no manejado, o booleanos tipo `IsSuccess` en lugar de fallos nativos.
5. Loops infinitos sin `Sleep` ni salida basada en eventos.
6. `@editable` para datos de runtime (eso es estado transaccional, no configuración).
7. Mapas/arrays gigantes sin optimizar en *hot loops*. Cachear resultados es obligatorio en funciones per-frame.

---

## 11. Code Review Checklist

Lista rápida para reviews (humanos o IA). Marca cada punto; cualquier ❌ en la sección *Auto-reject* bloquea el merge.

**Naming & formato**
- [ ] Tipos en `lower_snake_case`; funciones/métodos/variables/constantes en `PascalCase`; valores de enum en `PascalCase`.
- [ ] Booleanos con prefijo verbal (`Is`/`Has`/`Can`).
- [ ] 4 espacios, sin tabs; espacios alrededor de `=`, `:=`, `+=`, comparadores.
- [ ] Separador visual antes de cada función.

**Expresiones & fallo**
- [ ] No hay `var` vacíos rellenados imperativamente donde un `for`/`if`/`case` expresión bastaría.
- [ ] Las funciones que pueden fallar usan `<decides>` (no sentinels ni "succeed flags").
- [ ] Todo `<decides>` se consume con `if` / `?` / `option`.
- [ ] Las que mutan estado y pueden fallar usan `<transacts>`; las puras usan `<computes>` (no `<transacts>` "por si acaso").
- [ ] Ausencia de valor modelada con `?T` / `option{}`, desempaquetada con `if (V := X?)`.

**Arquitectura**
- [ ] Dependencias vía `interface` cuando hay múltiples actores; inyección por `@editable`/parámetros, no búsqueda global.
- [ ] `@editable` solo para configuración de diseño; estado de runtime privado.
- [ ] `@editable` opcionales (`?device`) desempaquetados con seguridad.

**Concurrencia**
- [ ] Primitivo correcto (`sync`/`race`/`rush`/`branch`/`spawn`) para la intención.
- [ ] Ningún loop infinito async sin `Sleep`/`await`.
- [ ] Tareas `<suspends>` cancelables o con condición de salida; suscripciones con su `Unsubscribe`.

**Docs & limpieza**
- [ ] Cada función pública documentada (qué y por qué), en inglés.
- [ ] Sin código muerto comentado; TODOs con autor + ticket.
- [ ] Sin estructuras grandes recalculadas en *hot loops* (resultados cacheados).

---

*Last reviewed: 2026-06. Maintainers: Andres, Camilo, Juanse, Jose, Nico.*
