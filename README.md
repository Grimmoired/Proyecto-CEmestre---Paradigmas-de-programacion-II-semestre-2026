# Proyecto CEmestre - Etapa 4 (Paradigma Orientado a Objetos)

Cuarta y última etapa del proyecto CEmestre para el grupo 2 del curso de
Paradigmas de Programación (CE1106), segundo semestre 2026.

Elaborado por los estudiantes:
- Bryan David Abarca Quiros
- Marcelo Matey Rodriguez
- Josue Adrian Perez Perez
- Jorge Pablo Porras Alvarado

Esta etapa se desarrolló exclusivamente en el lenguaje Java, siguiendo el paradigma orientado a objetos, y su función es leer el archivo
que produjo la etapa de Prolog, convertirlo en un modelo de objetos y mostrarlo en una interfaz gráfica (Swing) donde el usuario puede explorar **todas** las combinaciones
de horario (las válidas y las rechazadas con su razón), ordenarlas con el criterio que elija y ver la combinación seleccionada como un horario semanal con el código, el nombre y el grupo de cada curso en su bloque.

Debido a que somos un grupo de 4 personas, además de los requisitos base de la etapa también se implementó el patrón **Observer**: el estado de la aplicación avisa a sus vistas cada vez que cambia el criterio de orden,
el filtro o la combinación seleccionada, de modo que el horario y el resumen de créditos (y la lista de combinaciones) se mantienen sincronizados sin que el estado conozca las vistas y sin que las vistas se llamen entre sí.
Este patrón es adicional a los dos principales que pide el enunciado.

Esta etapa **no** genera combinaciones, **no** valida reglas y **no** recalcula choques de horario, trabaja completamente en base a lo que recibe del archivo de output de Prolog; el veredicto (`complies`), la razón y los cursos que se podrían quitar se toman del archivo tal cual;
las métricas que se calculan en Java (días, huecos, hora promedio de inicio) sirven únicamente para ordenar y nunca para descartar combinaciones.

## Cómo correr el proyecto

### Requisitos
- JDK 17 o superior; El proyecto se compila con `release 17`, por lo que el jar corre en cualquier JDK 17 o más nuevo.
- Maven para crear el target release (viene incluido en IntelliJ IDEA). No se usa ninguna librería externa; JUnit 5 se usa solo para las pruebas.

### Compilación y ejecución

Desde la carpeta del proyecto de Java:

```bash
mvn clean package
java -jar target/cemestre.jar [ruta/al/ResultadosProlog.json]
```

- El argumento es opcional. Si se pasa, el archivo se carga al abrir la ventana; si no, la ventana abre vacía y el archivo se elige desde el menú **Archivo > Abrir**.
- Java puede abrir **cualquier** archivo que produzca la etapa de Prolog, sin recompilar: la ruta nunca está escrita dentro del código y se puede abrir otro archivo en cualquier momento con **Archivo > Abrir**.
- Mientras un archivo se carga (en un hilo aparte, para no congelar la ventana) la opción Abrir se desactiva y la barra de estado indica que está cargando. Si el archivo está dañado o es inconsistente, se muestra un mensaje que dice qué campo falló y los datos que ya estaban cargados se conservan.

Para ejecutarlo desde IntelliJ IDEA: clic derecho sobre `pom.xml` y abrir como proyecto, crear una configuración de ejecución de tipo *Application* con `cemestre.app.Main` como clase principal y, en
*Run > Edit Configurations > Program arguments*, poner la ruta del archivo (por ejemplo `src/test/resources/outputPrologMixto.json`).

### Recorrido completo de las 4 etapas

Cada etapa es un programa independiente que lee y escribe archivos; estos son los cuatro comandos en orden:

```
CEmestre.exe plan.txt historial.txt                                  (etapa 1, C)       -> catalogo.json
racket main.rkt prefs.rktd -c catalogo.json -o combinaciones.json    (etapa 2, Racket)  -> combinaciones.json
swipl main.pl combinaciones.json policy.pl resultados.json           (etapa 3, Prolog)  -> resultados.json
java -jar cemestre.jar resultados.json                               (etapa 4, Java)
```

Para no escribirlos uno por uno, en la raíz del repositorio están `run_all.bat` (para Windows) y `run_all.sh` (para Linux y macOS), que ejecutan las cuatro etapas en orden con los parámetros que se les den y abren la ventana de Java con el resultado.
Ambos scripts reciben los mismos cinco argumentos, todos opcionales y siempre en este orden:

```
run_all.bat [preferencias.rktd] [politica.pl] [historialCE.txt] [historialFI.txt] [CE|FI]
./run_all.sh [preferencias.rktd] [politica.pl] [historialCE.txt] [historialFI.txt] [CE|FI]
```

| Posición | Argumento | Si se omite |
|---|---|---|
| 1 | Archivo de preferencias `.rktd` | `PreferenciasAmbasCarreras.rktd` de la carpeta de Racket |
| 2 | Archivo de política `.pl` | `policy.pl` de la carpeta de Prolog |
| 3 | Historial de estudiante de Computadores | `HistorialEstudianteCE.txt` |
| 4 | Historial de estudiante de Física | `HistorialEstudianteFI.txt` |
| 5 | `CE` o `FI`: procesa **solo** esa carrera | Se procesan las dos carreras |

Un guion (`-`) en cualquier posición significa "usar el archivo por defecto"; se usa así porque PowerShell elimina los argumentos vacíos (`""`). Algunos ejemplos:

```
run_all.bat                                                  (todo por defecto, las dos carreras)
run_all.bat prefs.rktd policyCambiada.pl                     (otras preferencias y otra política)
run_all.bat - - historialCE_otro.txt                         (otro historial de Computadores)
```

**Modo de una sola carrera.** Con `CE` o `FI` en el quinto argumento, el script procesa únicamente esa carrera: C genera solo el catálogo de esa carrera, Racket recibe solo ese catálogo (un único `-c`) y solo se exige que exista el historial de esa carrera. Por ejemplo, para correr solo Computadores:

```
run_all.bat PreferenciasSoloCE.rktd policySoloCarrera.pl - - CE
./run_all.sh PreferenciasSoloCE.rktd policySoloCarrera.pl - - CE
```

Los dos guiones dejan los historiales por defecto. Para que el resultado tenga combinaciones válidas se necesitan además dos cosas: que el archivo de preferencias liste únicamente cursos de esa carrera, y que la política tenga el `max_percentage` de esa carrera en 100 (ver el caso límite de los planes de una sola carrera). Al arrancar, el script imprime `Modo: solo la carrera CE` o `Modo: las dos carreras`.

Antes de empezar, el script revisa que el primer argumento sea un `.rktd`, que el segundo sea un `.pl`, que el quinto sea `CE`, `FI` o un guion, y que existan los archivos que va a usar (los dos historiales, o solo el de la carrera elegida); además borra las salidas de corridas anteriores para que un JSON viejo no se confunda con uno nuevo. En Windows, si CMake falla al compilar la etapa de C con un error de ruta, clone el repositorio en una ruta corta (por ejemplo en la raíz de uno de los discos, como `C:\Proyecto`).

### Pruebas

```bash
mvn test
```

(o, en IntelliJ: clic derecho sobre `src/test/java` > *Run 'All Tests'*). Son más de 100 pruebas con JUnit 5 que cubren el lector JSON, el modelo y las métricas, la Factory, los criterios de orden, el estado y los observadores, y el adaptador con salidas reales de Prolog
(`src/test/resources`, incluido un archivo mixto de 347 combinaciones) y con archivos dañados a propósito (conteo incorrecto, regla desconocida, área faltante, hora inválida, archivo truncado, etc.). Tres de ellas son pruebas de arquitectura: revisan que el
modelo, los criterios, el estado y los observadores no importen Swing ni AWT, que ninguna clase tenga un `getInstance` y que las vistas no se mencionen entre sí; la mayoria de estos archivos de prueba fueron elaborados con ayuda de un asistente de inteligencia artificial, esto con el proposito de hacer una multitud de pruebas que pusieran a prueba distintos casos limite o de interes para comprobar el correcto funcionamiento del programa, pero con el limitado tiempo de entrega y las demas preocupaciones de final de semestre no podiamos darnos el lujo de idear, programar y probar cada uno de estos test manualmente.

---

## Organización del trabajo

Al igual que en las etapas anteriores, la distribución del trabajo se realizó de forma lineal o en cascada: el trabajo se dividió en 4 cuartiles y cada persona
le entregó su parte ya funcionando a la siguiente. La distribución fue la siguiente:

1. Proyecto Maven, carga y adaptación de los datos (paquete `cemestre.io`):
   Bryan David Abarca Quiros

2. Modelo de dominio, jerarquías, métricas y Factory (paquetes `cemestre.model` y `cemestre.model.reason`):
   Jorge Pablo Porras Alvarado

3. Criterios de orden (Strategy) y núcleo del Observer (paquetes `cemestre.sorting`, `cemestre.observer` y `cemestre.state`):
   Marcelo Matey Rodriguez

4. Interfaz gráfica, integración de las cuatro etapas y documentación (paquetes `cemestre.view` y `cemestre.app`, `run_all`):
   Josue Adrian Perez Perez

## Arquitectura del proyecto

El programa sigue un flujo simple: el archivo de Prolog se convierte en objetos del dominio, el estado de la aplicación guarda cuál es la lista visible, el criterio, el filtro y la selección actuales, y las vistas dibujan lo que el estado les indica:

```
archivo JSON de Prolog -> adaptador (io) -> modelo (model) -> estado (state) -> vistas (view)
                                                                  ^
                                                       criterios de orden (sorting)
```

| Paquete | Contenido |
|---|---|
| `cemestre.app` | `Main` (punto de entrada: crea el estado y la ventana y los conecta) y `SortingDemo`, una demostración por consola que carga un JSON, ordena con cada criterio e imprime los primeros ids |
| `cemestre.io` | Lector de JSON propio (`JsonParser`, `JsonObject`), `PrologResultLoader`, la interfaz `CombinationSource` y su implementación `PrologJsonAdapter` (patrón Adapter), y `DataLoadException` |
| `cemestre.model` | El dominio: `Day`, `TimeBlock`, `CourseRef`, `CourseSelection`, `PlacedBlock`, `Combination` (abstracta), `ValidCombination`, `RejectedCombination`, `WeeklySchedule`, `ScheduleMetrics`, `PolicyInfo`, `IncompatiblePair`, `CombinationSet` y `CombinationBuilder` |
| `cemestre.model.reason` | `RejectionReason` (abstracta), `BalanceReason`, `AreaReason`, `IncompatibilityReason`, `RejectionReasonFactory` (patrón Factory) y `ReasonData` |
| `cemestre.sorting` | `SortCriterion` (patrón Strategy), `MetricCriterion` y los cuatro criterios concretos, y `SortCriteria`, que los lista |
| `cemestre.observer` | `StateObserver` y `StateEvent` |
| `cemestre.state` | `AppState` (el sujeto del Observer) y `CombinationFilter` |
| `cemestre.view` | La interfaz Swing: `MainFrame`, `CombinationListPanel`, `CombinationTableModel`, `ScheduleView` y `CreditSummaryView` |

Las dependencias entre paquetes siguen una sola dirección (la flecha va de quien usa hacia quien es usado). Solo `view` usa Swing; `model`, `sorting`, `observer` y `state` no importan Swing ni AWT, y
`view` solo conoce de `io` la interfaz `CombinationSource`, nunca el formato del archivo.

```mermaid
flowchart TB
    app["cemestre.app<br/>Main, SortingDemo"]
    view["cemestre.view<br/>MainFrame, CombinationListPanel,<br/>CombinationTableModel, ScheduleView,<br/>CreditSummaryView"]
    state["cemestre.state<br/>AppState, CombinationFilter"]
    observer["cemestre.observer<br/>StateObserver, StateEvent"]
    sorting["cemestre.sorting<br/>SortCriterion y criterios"]
    io["cemestre.io<br/>PrologJsonAdapter, JsonParser,<br/>CombinationSource"]
    model["cemestre.model<br/>Combination, CourseSelection,<br/>WeeklySchedule, ScheduleMetrics,<br/>model.reason"]

    app --> view
    app --> state
    app --> sorting
    app --> io
    view --> state
    view --> observer
    view --> sorting
    view --> model
    view -- "solo la interfaz<br/>CombinationSource" --> io
    state --> observer
    state --> sorting
    state --> model
    sorting --> model
    io --> model

    classDef swing fill:#fde2c8,stroke:#c77b30
    class view swing
```

### Archivo de entrada

Es el archivo que exporta la etapa de Prolog, Java interpreta sus datos de la siguiente forma:

- Nivel superior: `policy` (porcentajes máximos, máximo de cursos por área, pares incompatibles y orden de las reglas), `combinationCount`, `compliantCount` y `results`.
- Cada elemento de `results`: `id`, `complies` (true o false), `totalCredits`, `selections`, `reason` y `removable`.
- Cada elemento de `selections`: `courseCode`, `courseName`, `groupId`, `credits`, `career`, `area` y `blocks` (lista de `day`, `startTime` y `endTime`).
- `reason` es `null` si la combinación cumple; si no, trae la `rule` (`balance`, `area` o `incompatibility`), un `message` y los datos propios de cada regla. `removable` es la lista de cursos (código y grupo) que Prolog sugiere quitar.
- Las horas son texto de cuatro dígitos (`0730`) y los días son `LUN`, `MAR`, `MIE`, `JUE`, `VIE` y `SAB`.

## Decisiones de diseño

### Lector de JSON propio

El lector de JSON, `JsonParser` fue elaborado manualmente en vez de usar una librería como Jackson, de la misma forma en que en la etapa 1 se evitó una librería de parseo para leer los historiales de estudiante y catalogo de carreras; el principal objetivo con esto es que `java -jar` no dependa de ningún jar externo para facilitar el uso del programa en computadoras que no cuentan con esas extensiones, ademas gracias a esto el `pom.xml` no necesita `maven-shade-plugin` para empaquetar dependencias, y los errores de lectura se pueden configurar para especificar la línea y columna donde falló la lectura; el texto se lee siempre en UTF-8 estricto.

### Adapter: solo una clase conoce el formato del archivo

`PrologJsonAdapter` implementa `CombinationSource` y es la **única** clase que conoce el formato del archivo de Prolog: convierte el JSON en objetos del dominio y el resto del programa (criterios, estado y vistas) solo ve `CombinationSet` y el modelo, nunca nodos ni mapas JSON.
Si Prolog cambiara el formato, solo habría que tocar esa clase. `CombinationSource.load` devuelve un `CombinationSet` (la política más todas las combinaciones, más una lista de advertencias) y no una simple lista de combinaciones, porque la interfaz también necesita la política para mostrar los máximos en el resumen.

Los errores dicen en qué parte del archivo ocurrieron (por ejemplo `falta el campo 'area' en results[0].selections[0]`). El adaptador hace verificaciones de **integridad del archivo**, que no son validación de reglas académicas: `combinationCount` igual a la cantidad de resultados, `compliantCount` igual a la
cantidad de combinaciones que cumplen, ids únicos, `reason` nulo si y solo si `complies` es `true`, regla desconocida (que produce un error claro en lugar de ignorarse), horas y días válidos y tipos de datos correctos. Si `totalCredits` no coincide con la suma de los créditos de los cursos,
el archivo igual se carga y solo se muestra una advertencia, porque el valor viene de Prolog y Java no lo corrige.

### Modelo de dominio: dos jerarquías y polimorfismo

Hay dos jerarquías, y en ambos casos el resto del programa trabaja siempre con el tipo base, sin `instanceof`:

- **`Combination`** (abstracta) con dos subclases: `ValidCombination` y `RejectedCombination`. La combinación válida **no tiene razón** (no se usa `null` para representar "sin razón"); la rechazada guarda su razón y la lista de cursos que Prolog sugiere quitar.
  La interfaz solo llama a `isValid()`, `getStatusLabel()`, `getStatusDetail()` y `getRemovable()` y cada subclase responde a su manera.
- **`RejectionReason`** (abstracta) con tres subclases, `BalanceReason`, `AreaReason` e `IncompatibilityReason`, cada una con su `describe()` armado con los campos propios de la regla; el `message` de Prolog queda como respaldo.

Todas las clases del dominio son normales, con campos privados y finales, listas devueltas como inmutables (copias defensivas con `List.copyOf`), y `equals`, `hashCode` y `toString` donde corresponde; las horas se guardan siempre como **minutos** desde la medianoche (`TimeBlock` convierte `0730` en 450 al construirse),
nunca como texto, para poder promediarlas y compararlas sin errores; `Day` es un enum con los códigos `LUN` a `SAB`.

### Métricas de orden

Las calcula `ScheduleMetrics` **una sola vez** al crear cada combinación (`combination.getMetrics()`) y el orden solo las lee. Sirven para ordenar, no para validar.

| Métrica | Definición |
|---|---|
| Días | Cantidad de días distintos con al menos un bloque |
| Huecos | Suma de los minutos libres entre bloques seguidos del mismo día. Un hueco de 10 minutos o menos (el receso normal entre lecciones) **no cuenta**. Entre días distintos no hay hueco |
| Hora promedio de inicio | Promedio de la hora de inicio de la **primera** lección de cada día con clases, en minutos desde la medianoche |
| Jornada más larga | Duración del día más largo, desde que empieza su primera lección hasta que termina la última |

Los bloques de cada día se ordenan por hora de inicio antes de calcular. Si dos bloques se traslapan, el hueco nunca es negativo (se mide desde el final más tardío visto hasta ese momento): Java **no detecta choques**, eso lo hizo la etapa 2.
Una combinación sin bloques tiene todas las métricas en 0. El hueco mínimo es una constante configurable (`ScheduleMetrics.DEFAULT_MIN_GAP_MINUTES`).

### Criterios de orden (patrón Strategy)

El criterio de orden se puede cambiar en ejecución, desde el selector de la interfaz y sin reiniciar el programa, y no hay ningún `if/else` sobre el nombre del criterio: cada criterio es un objeto que sabe entregar su `Comparator`, y cambiar de criterio es entregarle a quien ordena otro objeto.
Se implementaron cuatro:

| Criterio | Clase | Ordena por (de menor a mayor) |
|---|---|---|
| Menos días en el TEC | `FewestDaysCriterion` | Cantidad de días con clases |
| Menos huecos | `FewestGapsCriterion` | Minutos de huecos (sin contar los de 10 minutos o menos) |
| Hora promedio de inicio | `EarliestAverageStartCriterion` | Promedio de la hora de inicio de la primera lección de cada día |
| Jornada más larga más corta (criterio propio del grupo) | `ShortestLongestDayCriterion` | Duración del día más largo |

El criterio propio del grupo busca que la combinación ganadora sea aquella cuyo día más pesado dure menos, es decir, la que menos cansa en su peor día. `MetricCriterion` define **una sola vez** el desempate: compara primero por la métrica del criterio y, si hay empate, por el `id` de la combinación (menor primero).
Ese método (`comparator()`) es `final`, así que ninguna subclase puede omitir el desempate y el orden es total y siempre el mismo para los mismos datos. Cada subclase solo aporta su métrica. Ningún criterio descarta combinaciones: solo las ordena.

Con el archivo mixto de 347 combinaciones, los criterios dan ganadores distintos, lo que muestra que ninguno es "el correcto" y justifica poder cambiarlos en ejecución:

| Criterio | Primera combinación | Por qué gana |
|---|---|---|
| Menos días | 88 | 2 días (pero 460 min de huecos) |
| Menos huecos | 80 | 0 min de huecos (pero 4 días) |
| Hora promedio de inicio | 88 | Empieza en promedio a las 07:30 |
| Jornada más larga más corta | 86 | Su día más largo dura 230 min |

### Observer: estado y vistas sincronizadas

`AppState` es el sujeto: guarda la lista de combinaciones cargadas, el criterio, el filtro (Todas, Válidas o Rechazadas), la lista visible y la combinación seleccionada, y mantiene una lista de `StateObserver` a los que avisa cada cambio. Reglas de este diseño:

- **El estado no conoce las vistas.** Solo conoce la interfaz `StateObserver` (se usó una interfaz propia porque `java.util.Observable` está obsoleta); las vistas se registran solas y `AppState` no importa Swing ni AWT.
- **Las vistas no se conocen entre sí.** Ninguna llama a otra; solo `MainFrame` las crea. Todas reaccionan al mismo aviso.
- **Modelo *pull*.** El evento (`StateEvent`) solo dice qué cambió (`DATA_LOADED`, `CRITERION_CHANGED`, `FILTER_CHANGED` o `SELECTION_CHANGED`) y cada vista le pide a `AppState` los datos que necesita.
- **Cada vista reacciona solo a lo que le importa:** la lista a todos los eventos, y el horario y el resumen de créditos solo a `SELECTION_CHANGED` y `DATA_LOADED` (al cambiar el criterio la selección no cambia, así que no hay nada que redibujar en ellas).
- **No se avisa si no cambió nada**: elegir el mismo criterio o seleccionar la misma combinación otra vez no notifica a nadie. Si un filtro nuevo esconde la combinación seleccionada, se quita la selección y se avisan, seguidos, `FILTER_CHANGED` y `SELECTION_CHANGED`.
- **Sin Singleton:** `AppState` se crea en `Main` y se pasa por constructor; ninguna clase tiene `getInstance`.

### Patrones de diseño y dónde se aplican

| Patrón | Dónde | Para qué |
|---|---|---|
| Adapter | `cemestre.io.PrologJsonAdapter` (interfaz `CombinationSource`) | Convierte el JSON de Prolog en objetos del dominio; la interfaz gráfica solo conoce la interfaz |
| Strategy | `cemestre.sorting` (`SortCriterion` y 4 criterios) | Cambiar el criterio de orden en ejecución, sin `if/else` sobre nombres |
| Factory | `cemestre.model.reason.RejectionReasonFactory` | Crear la subclase de razón según el campo `rule`; es el único lugar donde se mira el nombre de la regla, y para leer los campos usa la interfaz `ReasonData`, sin conocer el JSON |
| Builder (opcional) | `cemestre.model.CombinationBuilder` | Armar combinaciones válidas o rechazadas: si se le da una razón crea una `RejectedCombination` y si no, una `ValidCombination` |
| Observer (adicional, por ser grupo de 4) | `cemestre.state.AppState`, `cemestre.observer` y las vistas | Que las vistas se actualicen solas sin que el estado las conozca |

```mermaid
classDiagram
    direction TB
    class SortCriterion {
        <<interface>>
        +getName() String
        +comparator() Comparator~Combination~
    }
    class MetricCriterion {
        <<abstract>>
        -name : String
        #primary()* Comparator~Combination~
        +getName() String
        +comparator() Comparator~Combination~
    }
    class FewestDaysCriterion
    class FewestGapsCriterion
    class EarliestAverageStartCriterion
    class ShortestLongestDayCriterion
    class SortCriteria {
        +available()$ List~SortCriterion~
    }
    class AppState {
        -criterion : SortCriterion
        +setCriterion(c : SortCriterion) void
    }
    SortCriterion <|.. MetricCriterion
    MetricCriterion <|-- FewestDaysCriterion
    MetricCriterion <|-- FewestGapsCriterion
    MetricCriterion <|-- EarliestAverageStartCriterion
    MetricCriterion <|-- ShortestLongestDayCriterion
    AppState o--> "1" SortCriterion : criterio actual
    SortCriteria ..> SortCriterion : crea
```

```mermaid
classDiagram
    direction TB
    class StateObserver {
        <<interface>>
        +onStateChanged(event : StateEvent) void
    }
    class StateEvent {
        <<enumeration>>
        DATA_LOADED
        CRITERION_CHANGED
        FILTER_CHANGED
        SELECTION_CHANGED
    }
    class AppState {
        -observers : List~StateObserver~
        -data : CombinationSet
        -criterion : SortCriterion
        -filter : CombinationFilter
        -visible : List~Combination~
        -selected : Combination
        +addObserver(o : StateObserver) void
        +removeObserver(o : StateObserver) void
        +load(data : CombinationSet) void
        +setCriterion(c : SortCriterion) void
        +setFilter(f : CombinationFilter) void
        +select(c : Combination) void
        +getVisibleCombinations() List~Combination~
        +getSelected() Optional~Combination~
    }
    class CombinationListPanel
    class ScheduleView
    class CreditSummaryView
    AppState o--> "0..*" StateObserver : avisa a
    AppState ..> StateEvent : envia
    StateObserver <|.. CombinationListPanel
    StateObserver <|.. ScheduleView
    StateObserver <|.. CreditSummaryView
    CombinationListPanel --> AppState : consulta y pide cambios
    ScheduleView --> AppState : consulta
    CreditSummaryView --> AppState : consulta
```

Cuando el usuario hace clic en una combinación la lista le dice al estado cuál se seleccionó, el estado avisa a todos los observadores, y el horario y el resumen se redibujan por su cuenta sin llamarse entre sí:

```mermaid
sequenceDiagram
    actor U as Usuario
    participant L as CombinationListPanel
    participant S as AppState
    participant H as ScheduleView
    participant R as CreditSummaryView

    U->>L: clic en la fila de la combinacion 86
    L->>S: select(combinacion 86)
    Note over S: guarda la seleccion
    S->>L: onStateChanged(SELECTION_CHANGED)
    S->>H: onStateChanged(SELECTION_CHANGED)
    H->>S: getSelected()
    Note over H: redibuja el horario semanal
    S->>R: onStateChanged(SELECTION_CHANGED)
    R->>S: getSelected()
    Note over R: muestra creditos, estado, razon y sugerencia
    Note over H,R: Ninguna vista llama a otra
```

### La interfaz gráfica

La ventana tiene la lista de combinaciones a la izquierda y, a la derecha, el horario (arriba) y el resumen (abajo), separados por divisores que el usuario puede mover:

- **Lista de combinaciones** (`CombinationListPanel` con `CombinationTableModel`, basado en `AbstractTableModel`): una tabla con id, estado, créditos, días, huecos, hora promedio de inicio, jornada máxima y razón de rechazo, con un filtro (Todas, Válidas, Rechazadas)
  y el selector de criterio de orden. Se muestran **todas** las combinaciones del archivo (entran N, se listan N); cada rechazada muestra la razón que dio Prolog, y nada se oculta salvo que el usuario elija un filtro. El modelo de la tabla no guarda datos: lee la lista visible de `AppState` cada vez, y se usa una sola tabla
  (no un componente por fila), por lo que se mantiene fluida con miles de combinaciones.
- **Horario semanal** (`ScheduleView`): se dibuja directamente con `paintComponent`. Las columnas son de lunes a viernes, más el sábado solo si la combinación tiene clases ese día; las filas van desde la primera hora completa antes del primer bloque hasta la primera hora completa
  después del último (por ejemplo, un horario de 07:30 a 20:50 se dibuja de 07:00 a 21:00). Cada bloque se coloca con `y = arriba + (minutos - inicio) * alto / (fin - inicio)`, de modo que su alto es proporcional a su duración, y como se recalcula en cada dibujo se adapta al tamaño de la ventana.
  El texto de cada bloque lleva el **código, el grupo y el nombre** del curso (más las horas cuando hay espacio); lo que no cabe se recorta con "..." y un tooltip muestra todos los datos al pasar el mouse. Todos los bloques de un mismo curso comparten color. El título del horario indica si la combinación es válida o rechazada
  con texto además del color, para que la información no dependa solo de él.
- **Resumen de créditos** (`CreditSummaryView`): el estado de la combinación y su razón, los créditos totales, los créditos por carrera (con su porcentaje y el máximo de la política), la lista de cursos y, si fue rechazada, la sugerencia de Prolog: los cursos que, quitados de uno en uno, la dejarían válida. Es solo una suma y una presentación de lo que
  viene en el archivo, no una validación.

El idioma de los identificadores es el inglés, como en las etapas anteriores, y los textos de la interfaz están en español. Los datos que vienen de las etapas anteriores (nombres de curso, carreras, razones) no llevan tildes, por lo que los textos que arma el propio modelo a partir de ellos tampoco.

## Casos límite reales y cómo se resolvieron

**La selección se perdía al reordenar la lista.** Con una combinación seleccionada, al cambiar el criterio o el filtro la tabla se refresca y Swing borra su selección; el listener de la tabla lo interpretaba como un clic del usuario y le decía al estado que no había selección,
así que la combinación se perdía cada vez que cambiaba el orden. Se resolvió con una bandera (`syncing`) en `CombinationListPanel`: mientras el panel mueve la selección por código, su propio listener ignora los cambios; después vuelve a marcar la fila donde haya quedado la combinación y desplaza la tabla hasta ella.
Además, solo el panel es observador (no el modelo de la tabla por separado), para que el orden en que se registren los observadores no pueda alterar el resultado.

**El filtro esconde la combinación seleccionada.** Si el usuario selecciona una combinación rechazada y cambia el filtro a "Válidas", el horario y el resumen seguirían mostrando una combinación que ya no aparece en la lista. `AppState.setFilter` quita la selección cuando el filtro la esconde y avisa los dos
eventos seguidos, así que las vistas vuelven a mostrar "Seleccione una combinación". Esto está cubierto por una prueba (`AppStateTest`).

**PowerShell elimina los argumentos vacíos.** Para usar las preferencias por defecto se probó `.\run_all.bat "" politica.pl`, pero PowerShell no pasa el `""`: la política llegó como primer argumento y Racket intentó leerla como preferencias (`assoc: not a proper list`). La solución fue
que un guion (`-`) signifique "archivo por defecto" y que el script revise antes de empezar que el primer argumento sea un `.rktd` y el segundo un `.pl`.

**Ruta demasiado larga en Windows.** Un integrante descargó el repositorio como ZIP en su carpeta de Descargas; el ZIP crea dos carpetas anidadas con el nombre largo del repositorio y la ruta interna de CMake llegó a 271 caracteres (el límite es 250), por lo que CMake no pudo ni compilar su programa de prueba.
Además, CMake crea `CMakeCache.txt` aunque la configuración falle, y el script se saltaba la configuración en los intentos siguientes. La solución fue clonar el repositorio en una ruta corta (por ejemplo `C:\cemestre`) y que el script decida según `build\Makefile` (que solo existe si la configuración terminó bien) y, si falla, explique qué hacer.

**Planes de una sola carrera.** Con la política de ejemplo (70 % máximo por carrera), un archivo de una sola carrera no tiene ninguna combinación válida: una combinación de una sola carrera siempre tiene el 100 % de sus créditos en esa carrera, supera el máximo y se rechaza por balance. No es una limitación del programa sino una consecuencia de los valores de la política: la regla solo rechaza si el porcentaje **supera** el máximo, así que basta poner el `max_percentage` de esa carrera en 100 en el archivo de política para que esas combinaciones cumplan.
Para demostrarlo con `run_all` se usa el modo de una sola carrera (`run_all.bat PreferenciasSoloCE.rktd policySoloCarrera.pl - - CE`), una política con ese máximo en 100 y un archivo de preferencias con cursos de esa carrera únicamente. Con la política de ejemplo, la interfaz muestra todas las combinaciones como rechazadas y, con el filtro "Válidas", la lista queda vacía sin errores.

## Estructuras de datos desarrolladas

Las clases principales del dominio y qué guarda cada una:

| Clase | Qué representa |
|---|---|
| `TimeBlock` | Un bloque de horario: día, hora de inicio y de fin en minutos |
| `CourseSelection` | Un curso con su grupo en una combinación: código, nombre, grupo, créditos, carrera, área y bloques |
| `CourseRef` | La referencia a un curso (código y grupo), usada en la lista de cursos a quitar |
| `Combination` | Una combinación: id, cursos, créditos totales, créditos por carrera, horario semanal y métricas (calculadas una sola vez) |
| `WeeklySchedule` | El horario de una combinación: para cada día, la lista de `PlacedBlock` ordenada por hora de inicio; es lo que dibuja la vista |
| `PlacedBlock` | Un bloque ya ubicado en su día, con los datos de su curso |
| `ScheduleMetrics` | Días, huecos, hora promedio de inicio y jornada más larga |
| `PolicyInfo` e `IncompatiblePair` | La política con la que Prolog evaluó el archivo (porcentajes, máximo por área, pares, orden de reglas) |
| `CombinationSet` | Todo lo que se carga de un archivo: la política, las combinaciones y las advertencias |

## Limitaciones detectadas hasta el momento

- Java **no detecta choques de horario**: si el archivo trajese dos cursos con bloques traslapados, el horario los dibujaría uno encima del otro. Esto es intencional, porque esa verificación ya la hizo la etapa 2.
- El archivo se lee completo en memoria y el modelo calcula el horario y las métricas de cada combinación al cargarla. Con la salida real esto es rápido (un archivo de unos 26 MB con 30 000 combinaciones carga en alrededor de 1,6 segundos), pero un archivo mucho más grande consumiría memoria de forma proporcional.
- Los bloques de horario muy bajos (por ejemplo, con la ventana muy pequeña o un horario que abarca muchas horas) muestran el código, el grupo y el nombre en una sola línea compacta, y las horas solo cuando hay espacio; el tooltip siempre muestra todos los datos.
- Los colores de los cursos se reutilizan cuando una combinación tiene más de 8 cursos.
- Los textos que arma el modelo (por ejemplo el estado "Valida" o la descripción de la razón) no llevan tildes, igual que los datos de las etapas anteriores.