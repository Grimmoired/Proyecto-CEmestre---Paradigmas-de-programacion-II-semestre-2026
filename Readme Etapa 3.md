# Proyecto CEmestre - Etapa 3 (Paradigma Lógico)

Tercera etapa del proyecto CEmestre para el grupo 2 del curso de
Paradigmas de Programación (CE1106), segundo semestre 2026.

Elaborado por los estudiantes:
- Bryan David Abarca Quiros
- Marcelo Matey Rodriguez
- Josue Adrian Perez Perez
- Jorge Pablo Porras Alvarado

Esta etapa se desarrolló exclusivamente en el lenguaje Prolog (SWI-Prolog), siguiendo el paradigma lógico, y su
función es leer las combinaciones de horario que produjo la etapa 2 (en Racket) junto con un archivo de política
académica escrito como hechos, evaluar **cada** combinación contra tres reglas (balance entre carreras, límite de cursos por
área e incompatibilidad entre cursos) y exportar a un archivo JSON, por cada una, si cumple las reglas y, si no, cuál es
la primera regla que viola; este archivo va a ser el input de la última etapa del proyecto, la cual será implementada en Java.

Debido a que somos un grupo de 4 personas, además de los requisitos base de la etapa también se implementó el cálculo
de **qué curso podría quitarse** de cada combinación rechazada para que cumpla todas las reglas, reutilizando los mismos
predicados de validación (sin escribir las reglas una segunda vez).

Esta etapa **no** genera combinaciones nuevas, **no** vuelve a filtrar por créditos y no presenta resultados en una interfaz: entran N
combinaciones y salen exactamente N resultados, ninguna se descarta y ninguna se agrega.

## Cambios en las etapas anteriores

Esta etapa necesitaba dos datos que las anteriores no entregaban, y ambos se agregaron sin tocar la lógica ya construida (choques de horario, requisitos,
ciclos y generación de combinaciones):

- **El campo `area`**, un dato por curso (a diferencia de `career`, que es un dato por catálogo), se agregó en la etapa de C (una línea más por curso en el archivo del plan de estudios)
  y se propagó por la etapa de Racket hasta el JSON de combinaciones, donde cada curso seleccionado lo trae junto a su código, grupo, créditos y carrera.
- **Los planes de estudio se extendieron a los primeros 8 semestres** de cada carrera (antes 6), reutilizando el mismo módulo de C con más datos, y todos los cursos,
  incluidos los de los semestres que ya existían, recibieron su área.

Los README de las etapas anteriores se mantienen tal cual; lo único que cambió en ellos es lo descrito arriba.

## Cómo correr el proyecto

### Requisitos
- SWI-Prolog 9.x (`swipl` debe estar en el PATH). No se necesitan paquetes externos: la única librería usada es la de JSON que ya trae el sistema; el cargador usa
  `library(json)` cuando existe (versiones recientes) y `library(http/json)` en versiones anteriores.

### Ejecución

Desde la carpeta de Prolog del proyecto:

```bash
swipl main.pl [combinaciones.json] [policy.pl] [salida.json]
```

- Sin argumentos usa los valores por defecto definidos al inicio de `main.pl`: `CombinacionesSalidaMixta.json`, `policy.pl` y `ResultadosProlog.json`.
- Los argumentos son posicionales: primero el archivo de combinaciones (la salida de Racket), luego el de política y por último el archivo de salida.
- Como los archivos se buscan desde el directorio de trabajo, el comando debe ejecutarse dentro de la carpeta de Prolog.

Al terminar imprime la cantidad de combinaciones exportadas. Las advertencias (por ejemplo, una carrera sin porcentaje máximo en la política) salen por la salida de error. Si algo falla
(archivo inexistente, JSON dañado, campo faltante, política inválida) el programa explica qué campo o qué línea causó el problema, **no escribe** el archivo de salida y termina con código de salida 1; si todo sale bien termina con 0.

Los parámetros de la política (porcentajes, máximo por área, pares incompatibles e incluso el orden de las reglas) se cambian editando únicamente los hechos de `policy.pl`, sin tocar ninguna regla.

### Pruebas

El repositorio incluye cuatro scripts de pruebas, cada uno con su propio resumen al final (`TODAS LAS PRUEBAS PASARON` o `HAY n FALLOS`):

```bash
swipl -q -g main -t halt pruebaLoader.pl        # carga y validación de los archivos de entrada (12 pruebas)
swipl -q -g main -t halt pruebaRules.pl         # las tres reglas, sus límites y el predicado multi-modo (38 pruebas)
swipl -q -g main -t halt pruebaRazon.pl         # primera razón, orden de reglas, qué curso quitar (23 pruebas)
swipl -q -g main -t halt pruebaIntegracion.pl   # el programa completo de punta a punta (16 pruebas)
```

`pruebaRules.pl` y `pruebaIntegracion.pl` usan también el archivo real `CombinacionesSalidaMixta.json` (347 combinaciones) y los archivos de la carpeta `tests/`
(archivos dañados a propósito y tres políticas alternativas); la prueba de integración ejecuta `main.pl` como un proceso aparte, igual que lo haría un usuario, y escribe sus salidas en `tests/salidas/`.

---

## Organización del trabajo

Al igual que en las etapas anteriores, la distribución del trabajo se realizó de forma lineal o en cascada: el trabajo se dividió en 4 cuartiles y cada persona
le entregó su parte ya funcionando a la siguiente. La distribución fue la siguiente:

1. Extensión de los datos (área y 8 semestres en C y Racket), carga de las combinaciones y de la política (`loader.pl`, versión inicial de `policy.pl`):
   Bryan David Abarca Quiros

2. Reglas de política y predicado usable en más de un modo (`rules.pl`):
   Jorge Pablo Porras Alvarado

3. Razón de rechazo con corte y negación por falla, y qué curso quitar (`reasoning.pl`):
   Marcelo Matey Rodriguez

4. Exportación, integración y documentación (`export.pl`, `main.pl`):
   Josue Adrian Perez Perez

## Arquitectura del proyecto

El programa es un único ejecutable (`swipl main.pl`) que sigue un flujo de transformación de datos:

```
cargar política -> cargar combinaciones (JSON a hechos) -> recorrer cada combinación por backtracking
-> evaluar (primera regla violada, cursos a quitar) -> exportar a JSON
```

| Archivo | Función |
|---|---|
| `policy.pl` | Los hechos de política: porcentaje máximo por carrera, máximo de cursos por área, pares incompatibles, orden de las reglas y catálogo de áreas. Son los únicos valores que se editan para cambiar la política |
| `loader.pl` | Lee el JSON de Racket y la política, valida su contenido y los convierte en hechos; es el único archivo que usa `assert` y `retract`, y solo para cargar datos de entrada |
| `rules.pl` | Las tres reglas como predicados parametrizados por los hechos de política, sin cortes, más los predicados que funcionan en varios modos de consulta |
| `reasoning.pl` | La primera regla violada (corte), el veredicto (negación por falla), los cursos que se podrían quitar y `evaluate/2`, que junta todo en un resultado |
| `export.pl` | Convierte los resultados a JSON y los escribe en el archivo de salida |
| `main.pl` | Lee los argumentos, orquesta el pipeline, recorre las combinaciones y maneja los errores |

Cada archivo depende únicamente de los anteriores en esa lista: `rules.pl` solo consulta hechos de política y términos `course/6`, `reasoning.pl` solo llama a las reglas a través de `violates/3`, y `export.pl` solo conoce
la forma del resultado, así que se puede modificar la implementación de uno sin afectar a los demás. En particular, cambiar una regla o el orden de las reglas cambia automáticamente la razón y los cursos a quitar, porque estos
no escriben ninguna regla por su cuenta.

### Archivos de entrada

**Combinaciones (salida de la etapa 2).** Es el JSON que produce Racket: una lista `combinations` donde cada combinación trae su `id`, sus `totalCredits` y sus `selections`; cada selección trae
`courseCode`, `groupId`, `credits`, `career`, `area`, `courseName` y `blocks` (día, hora de inicio y hora de fin). También se usa `combinationCount` para verificar que el archivo no esté truncado.

**Política.** Es un archivo de hechos de Prolog, estos son los valores con los que se entrega:

```prolog
max_percentage('Ingenieria en Computadores', 70).
max_percentage('Ingenieria Fisica', 70).

max_courses_per_area(2).

incompatible_pair('CI3203', 'PI2609').
incompatible_pair('CI1407', 'MA1102').
incompatible_pair('MI2101', 'QU1107').
incompatible_pair('CA2125', 'QU1107').

rule_order([balance, area, incompatibility]).

known_area('Matematicas').
known_area('Programacion').
known_area('Computadores').
known_area('Electronica').
known_area('Ciencias naturales').
known_area('Humanistica').
known_area('Ingenieria').
known_area('Cultural-Deportiva').
```

Los nombres de carrera deben coincidir exactamente con el campo `career` del catálogo (los nombres no llevan tildes, igual que en las etapas anteriores). Los hechos `known_area/1` solo se usan para avisar
cuando una combinación trae un área fuera del catálogo cerrado; no afectan las reglas.

## Decisiones de diseño

### Cómo se modelaron las combinaciones

El JSON se convierte en un hecho `combination(Id, Cursos)` por cada combinación, donde `Cursos` es una lista de términos compuestos:

```prolog
combination(1, [ course('MA1102', '1', 4, 'Ingenieria en Computadores', 'Matematicas',
                        extra('Calculo Diferencial e Integral', [block('JUE','0730','1020'), block('MAR','0730','0920')])),
                 course('CE1103', '2', 4, 'Ingenieria en Computadores', 'Programacion', extra(...)),
                 course('CI1407', '1', 2, 'Ingenieria en Computadores', 'Humanistica', extra(...)) ]).
```

`course/6` guarda exactamente lo que las reglas necesitan (código, grupo, créditos, carrera y área); el nombre y los bloques de horario viajan dentro de `extra/2` porque ninguna regla los usa,
pero la etapa de Java sí los necesita para mostrar el horario, y así no hay que volver a leer el catálogo.

**Átomos y no strings.** El JSON se lee con `json_read_dict(..., [value_string_as(atom)])` para que códigos, carreras y áreas sean átomos y unifiquen con los que están escritos en `policy.pl`.
Esta decisión importa porque un desajuste entre átomo y string no produce ningún error: la unificación simplemente falla y las reglas dejarían de detectar violaciones sin avisar. Por la misma razón, las horas se conservan como átomos (`'0730'`) y no como números, y los créditos sí se cargan como enteros.

**Carga con `assertz`.** Los hechos `combination/2` y los de política se crean con `assertz` únicamente dentro de `loader.pl` (antes se borran los anteriores con `retractall`), que es el único uso de `assert` y `retract` del proyecto y solo
para cargar datos de entrada. Ningún resultado intermedio se guarda así: el veredicto, la razón y los cursos a quitar viajan siempre por argumentos y unificación, y el único resultado que se junta (la lista de todos los resultados, para escribirlos juntos) se obtiene con `findall`.

### Cómo se asignó el área

El área es una **etiqueta explícita por curso**, tomada de un catálogo cerrado y corto de 8 áreas, igual para ambas carreras: Matematicas, Programacion, Computadores, Electronica, Ciencias naturales,
Humanistica, Ingenieria y Cultural-Deportiva. Se eligió así, y no derivándola del prefijo del código del curso, porque el prefijo no siempre refleja el área. Algunos ejemplos reales de los planes:

| Curso | Plan | Área asignada | Por qué |
|---|---|---|---|
| `CE1103` Algoritmos y Estructuras de Datos I | Computadores | Programacion | Contenido de programación |
| `MA1102` Cálculo Diferencial e Integral | Computadores | Matematicas | Contenido matemático |
| `CI1407` Habilidades de Comunicación en Ingeniería | Computadores | Humanistica | Formación en comunicación, no técnica |
| `CA2125` Elementos de Computación | Física | Programacion | Su prefijo es `CA`, pero su contenido es programación |
| `MI2101` | Física | Ingenieria | Formación propia de ingeniería |
| `QU1107` | Física | Ciencias naturales | Curso de química, contenido de ciencias naturales |
| `SE1100` Actividad Cultural I | Computadores | Cultural-Deportiva | Actividad cultural o deportiva, 0 créditos |

El caso de `CA2125` es el que justifica la decisión: un curso de programación que aparece con prefijo `CA` dentro del plan de Física quedaría mal clasificado si el área se calculara a partir de las letras del código,
y la regla de límite por área necesita áreas con sentido académico. Como además es un dato por curso, viaja en el JSON junto con cada selección y Prolog nunca lo asigna por su cuenta; si un curso llega sin área o con el área vacía,
el cargador se detiene con un error en vez de adivinarla.

### Qué pares se declararon incompatibles y por qué

Se declararon cuatro pares, dos por cada plan, cada uno como **un solo hecho** (la relación es simétrica y el predicado `incompatible/2` la resuelve en ambos órdenes, así que no hace falta declarar el par al revés):

| Par | Plan | Áreas |
|---|---|---|
| `CI3203` - `PI2609` | Computadores | Humanistica - Matematicas |
| `CI1407` - `MA1102` | Computadores | Humanistica - Matematicas |
| `MI2101` - `QU1107` | Física | Ingenieria - Ciencias naturales |
| `CA2125` - `QU1107` | Física | Programacion - Ciencias naturales |

El criterio del grupo fue que los dos cursos de cada par pertenecieran a áreas que suelen considerarse "opuestas", es decir, con formas de estudio y de evaluación muy distintas: por ejemplo, la electrónica y la
programación van de la mano porque sus contenidos y sus actividades se parecen mucho, mientras que un curso de formación humanística y uno de matemática exigen formas de trabajo casi contrarias, y cargar ambos en un mismo
periodo implica alternar entre enfoques muy diferentes. Es una política de ejemplo (la etapa pide que los valores puedan cambiarse), pero tiene una ventaja práctica: los cuatro pares aparecen **juntos en combinaciones reales** generadas por
Racket (`CI3203` - `PI2609` en el archivo mixto, `CI1407` - `MA1102` en 4 de las 7 combinaciones del archivo de Computadores, y los dos pares de Física en las 24 combinaciones del archivo de Física), por lo que se pueden demostrar sin armar datos a mano.

### Orden de las reglas, y un caso donde cambia la razón

El enunciado pide reportar **la primera** regla violada, así que el orden en que se prueban las reglas es parte del diseño: vive en un hecho, `rule_order/1`, y se cambia editando solo ese hecho. El orden con el que se entrega es
el del enunciado: balance, área, incompatibilidad. El orden cambia **la razón** que se reporta, pero nunca el veredicto: una combinación cumple si no viola ninguna regla, sin importar en qué orden se revisen.

Un caso concreto, una combinación armada a propósito para violar dos reglas a la vez:

| Curso | Carrera | Créditos |
|---|---|---|
| `CI3203` | Ingenieria en Computadores | 4 |
| `PI2609` | Ingenieria en Computadores | 4 |
| (un curso de Física) | Ingenieria Fisica | 2 |

Computadores tiene 8 de los 10 créditos (80 %, por encima del máximo de 70 %) y además la combinación contiene el par incompatible `CI3203` - `PI2609`. Con el orden `[balance, area, incompatibility]` la razón reportada es
`balance`; con `[incompatibility, area, balance]` la **misma combinación** reporta `incompatibility`, y en ambos casos se rechaza. La prueba de integración lo confirma con una combinación real del archivo mixto (la 10), que pasa de `balance` a
`incompatibility` al cambiar solamente la última línea de la política. Esto también se ve a escala en una corrida de ejemplo con 168 combinaciones, donde solo se cambió la política:

| Política | Válidas | Rechazadas por incompatibilidad | por balance | por área |
|---|---|---|---|---|
| `policy.pl` (N = 2) | 16 | 104 | 48 | 0 |
| N = 1 (`tests/policyAreaN1.pl`) | 16 | 57 | 48 | 47 |
| `tests/policyCambiada.pl` | 28 | 130 | 10 | 0 |

Con N = 1, 47 combinaciones pasan a reportarse por área (porque el área se revisa antes que la incompatibilidad), pero las 16 válidas siguen siendo las mismas: ninguna tenía dos cursos de una misma área.

### Casos límite reales y cómo se resolvieron

**Una combinación de una sola carrera.** El enunciado dice que una combinación con cursos de una sola carrera es válida mientras no supere su máximo; sin embargo, con un máximo de 70 % para cada carrera, una combinación de una sola carrera
tiene el 100 % de los créditos y siempre lo supera. Al probar con los archivos de una sola carrera esto se vio claramente: el archivo de Computadores (7 combinaciones) y el de Física (24) salen **con 0 combinaciones válidas**, todas rechazadas por balance.
No se inventó ninguna excepción para estos casos, porque sería escribir una regla especial que el enunciado no pide; en cambio, se verifica que la regla se comporta como debe cuando la política cambia (con `max_percentage('Ingenieria en Computadores', 100)`, en
`tests/policyCambiada.pl`, una combinación de una sola carrera ya cumple), y se documenta aquí que la política de ejemplo, tal como está, solo deja pasar combinaciones que mezclan carreras.

**Combinaciones con 0 créditos.** Hay cursos con grupos y 0 créditos (por ejemplo `SE1100`), así que el caso es real: una combinación formada solo por cursos así tiene 0 créditos totales. Si el porcentaje se calculara dividiendo, esta
combinación daría una división entre cero. En su lugar, la regla de balance compara `CreditosCarrera * 100 > MaxPorcentaje * CreditosTotales`, que no divide, está definida cuando el total es 0 (la combinación cumple), y funciona igual si el porcentaje es entero o decimal, sin errores de redondeo.
Por la misma razón, la regla de área **cuenta cursos y no créditos**: tres cursos de 0 créditos de la misma área sí violan el límite.

### Control de flujo: backtracking, corte y negación por falla

Cada herramienta se usa en un lugar concreto y por una razón concreta:

| Dónde | Herramienta | Por qué es seguro y qué pasaría sin ella |
|---|---|---|
| `main.pl`: recorrido de todas las combinaciones | **Backtracking** con `findall` sobre `combination/2` | Prolog enumera los hechos uno por uno y `evaluate/2` se ejecuta con cada uno, sin contador ni variable global; además se verifica que se evaluaron tantas combinaciones como se cargaron |
| `rules.pl`: reglas y `course_pair/3` | **Backtracking** con `member/2` y `append/3` | Cada regla enumera por backtracking las carreras, las áreas o los pares de cursos y tiene éxito cuando encuentra una violación, entregando su detalle; por eso no llevan cortes |
| `reasoning.pl`: `first_violation/3` | **Corte** (`!`) | Es el único corte de la lógica del programa. Una vez que una regla del orden viola, se detiene la búsqueda: sin el corte, el backtracking seguiría y devolvería también las razones de las reglas siguientes, y "la primera regla violada" dejaría de ser una sola razón (una combinación que viola las tres reglas devolvería tres razones) |
| `reasoning.pl`: `complies/1` | **Negación por falla** (`\+`) | Una combinación cumple si **no existe** una razón de rechazo. Como se define a partir de la misma `rejection_reason/2`, el veredicto y la razón vienen de una sola fuente y no pueden contradecirse; es seguro porque se llama con la lista de cursos ya instanciada |
| `reasoning.pl`: `evaluate/2` | **If-then-else** (`->`) | Se queda con la primera razón de rechazo sin volver a probar otras y así el resultado es único; sin él, `evaluate/2` podría entregar más de un resultado para una misma combinación |
| `loader.pl`: `valid_policy_term/2` | **Corte** al final de cada cláusula de validación | Cada cláusula se compromete cuando su término es válido; la última, sin condición, solo se alcanza si ninguna anterior calzó y es la que lanza el error de término no válido |

Las reglas de `rules.pl` no tienen ningún corte a propósito: un corte dentro de una regla rompería los modos de consulta y el recorrido por backtracking (una prueba revisa el archivo y falla si aparece alguno).

### Predicados que funcionan en más de un modo

El predicado que más se aprovecha es `incompatible/2`, la relación simétrica entre dos cursos, que se define con dos cláusulas sobre un solo hecho por par:

```prolog
incompatible(A, B) :- incompatible_pair(A, B).
incompatible(A, B) :- incompatible_pair(B, A).
```

Ejemplos de consulta en sus cuatro modos (con la política de ejemplo cargada):

```prolog
?- ['loader.pl', 'rules.pl', 'reasoning.pl'].
?- load_policy('policy.pl').

?- incompatible('CI3203', 'PI2609').        % (+,+) verificar un par
true.
?- incompatible('PI2609', 'CI3203').        % (+,+) el mismo par, al revés
true.

?- incompatible('QU1107', Otro).            % (+,-) buscar quién es incompatible con QU1107
Otro = 'MI2101' ;
Otro = 'CA2125'.

?- incompatible(Otro, 'QU1107').            % (-,+) el mismo resultado, preguntando por el otro lado
Otro = 'MI2101' ;
Otro = 'CA2125'.

?- aggregate_all(count, incompatible(_, _), N).   % (-,-) enumerar todos
N = 8.
```

Al enumerarlos todos salen 8 resultados porque cada uno de los 4 pares declarados aparece en los dos órdenes.

Otro predicado multi-modo es `career_credits(+Cursos, ?Carrera, ?Creditos)`, que se usa en la regla de balance y que se puede consultar para verificar, para buscar o para enumerar:

```prolog
?- Cursos = [ course('X1', '1', 7, 'Ingenieria en Computadores', 'Matematicas', extra('', [])),
              course('X2', '1', 3, 'Ingenieria Fisica', 'Programacion', extra('', [])) ],
   career_credits(Cursos, 'Ingenieria en Computadores', Total).        % (+,+,-)
Total = 7.

?- ... career_credits(Cursos, Carrera, 3).                              % (+,-,+) ¿qué carrera suma 3 créditos?
Carrera = 'Ingenieria Fisica'.

?- ... career_credits(Cursos, Carrera, Total).                          % (+,-,-) enumerar cada carrera una vez
Carrera = 'Ingenieria Fisica', Total = 3 ;
Carrera = 'Ingenieria en Computadores', Total = 7.
```

### Qué curso quitar (grupo de 4)

Para cada combinación rechazada se calcula la lista de cursos que, **quitados de uno en uno**, dejarían la combinación válida:

```prolog
removable(Cursos, Curso) :-
    select(Curso, Cursos, Resto),
    Resto \== [],
    complies(Resto).
```

El predicado no contiene ninguna regla: solo quita un curso con `select/3` y le pregunta a `complies/1` (la misma que decide el veredicto) si lo que queda cumple. Por eso, si cambia una regla o el orden de las reglas, el resultado cambia solo.
Puede haber cero, uno o varios cursos que sirvan: cero cuando quitar uno solo no alcanza (por ejemplo, una combinación de una sola carrera rechazada por balance sigue siendo 100 % de esa carrera sin importar qué curso se quite). Se excluye el resto vacío porque una combinación sin cursos no es un horario.

Para la combinación armada del ejemplo anterior, los cursos sugeridos son `CI3203` y `PI2609`: al quitar cualquiera de los dos, Computadores baja a 4 de 6 créditos (66,7 %) y desaparece el par incompatible, mientras que quitar el curso de Física deja a las dos
de Computadores al 100 %.

La salida solo trae el código y el grupo de cada curso a quitar, que es el dato de Prolog; la interfaz de la etapa 4 lo muestra como sugerencia sin volver a validar nada.

## Justificación del formato de salida

Se eligió **JSON** para el archivo de salida, por consistencia con las dos etapas anteriores y porque cada resultado contiene listas anidadas de longitud variable (los cursos, y dentro de cada curso sus bloques de horario; la razón, que cambia de campos según la regla;
y los cursos a quitar), que en CSV obligarían a inventar un separador adicional dentro de cada celda. Además, SWI-Prolog lo escribe directamente con `json_write_dict`, y la etapa de Java lo lee con un lector propio.

Como este archivo es el contrato de entrada de la etapa de Java, se diseñó pensando en quien lo consume y no solo en lo mínimo que pide el enunciado (pares curso-grupo, cumple y razón). El archivo tiene esta forma (el orden de los campos dentro de cada objeto no está garantizado; se accede por nombre):

```json
{
  "policy": {
    "maxPercentages": [{"career": "Ingenieria en Computadores", "maxPercentage": 70},
                       {"career": "Ingenieria Fisica", "maxPercentage": 70}],
    "maxCoursesPerArea": 2,
    "incompatiblePairs": [{"courseA": "CI3203", "courseB": "PI2609"}, "..."],
    "ruleOrder": ["balance", "area", "incompatibility"]
  },
  "combinationCount": 7,
  "compliantCount": 0,
  "results": [
    {
      "id": 1,
      "complies": false,
      "totalCredits": 10,
      "selections": [
        {"courseCode": "MA1102", "courseName": "Calculo Diferencial e Integral", "groupId": "1",
         "credits": 4, "career": "Ingenieria en Computadores", "area": "Matematicas",
         "blocks": [{"day": "JUE", "startTime": "0730", "endTime": "1020"},
                    {"day": "MAR", "startTime": "0730", "endTime": "0920"}]},
        "..."
      ],
      "reason": {"rule": "balance", "career": "Ingenieria en Computadores", "careerCredits": 10,
                 "totalCredits": 10, "maxPercentage": 70,
                 "message": "Ingenieria en Computadores tiene 10 de 10 creditos (maximo 70 %)"},
      "removable": []
    }
  ]
}
```

| Campo | Justificación |
|---|---|
| `id` | Identifica cada combinación para que la etapa siguiente pueda referirse a ella (por ejemplo, para seleccionarla en una lista) |
| `complies` | El booleano que pide el enunciado; es `true` o `false`, nunca nulo |
| `reason` | Es `null` si la combinación cumple; si no, trae la `rule` (`balance`, `area` o `incompatibility`), un `message` ya redactado y los datos propios de cada regla (carrera, créditos y máximo; área, cantidad y máximo; o los dos cursos del par), de modo que quien lo lea pueda mostrar la razón sin volver a calcular nada |
| `selections` con `courseName`, `credits`, `area` y `blocks` | Evitan que la etapa siguiente tenga que volver a leer el catálogo para saber el nombre, los créditos, el área y el horario de cada curso (el horario es lo que se dibuja en la interfaz) |
| `totalCredits` | Suma de los créditos de la combinación, para mostrar el resumen sin recalcularla |
| `removable` | Los cursos (código y grupo) que, quitados de uno en uno, dejan la combinación válida; lista vacía si la combinación cumple o si quitar un solo curso no alcanza |
| `policy` | Deja registrado con qué política se evaluó (porcentajes, máximo por área, pares y orden de reglas), para que el archivo se pueda interpretar por sí solo |
| `combinationCount` y `compliantCount` | Cuántas combinaciones hay y cuántas cumplen, sin tener que contarlas; permiten además que quien lea el archivo detecte si está truncado |

El resultado de cada combinación se convierte a JSON **antes** de abrir el archivo de salida, por lo que si alguna combinación no se puede convertir el programa se detiene sin escribir nada y no queda un archivo incompleto.

## Estructuras de datos desarrolladas

Todo el estado del programa son hechos y términos compuestos, no hay estructuras mutables ni variables globales:

```prolog
combination(Id, Cursos)                                        % una por cada combinación del JSON
course(Codigo, Grupo, Creditos, Carrera, Area, extra(Nombre, Bloques))
block(Dia, HoraInicio, HoraFin)                                % dentro de extra/2

% Política (hechos, editables)
max_percentage(Carrera, Porcentaje)      max_courses_per_area(N)
incompatible_pair(CursoA, CursoB)        rule_order(Lista)         known_area(Area)

% Detalle de una violación, según la regla
balance(Carrera, CreditosCarrera, CreditosTotales, MaxPorcentaje)
area(Area, Cantidad, Maximo)
incompatibility(CursoA, CursoB)

% Resultados
reason(Regla, Detalle)                   removal(Codigo, Grupo)
result(Id, Cursos, Cumple, Razon, CursosAQuitar)               % Razon es null si Cumple = true
```

Los predicados principales son:

| Predicado | Archivo | Qué hace |
|---|---|---|
| `load_input/2` | `loader.pl` | Carga la política y las combinaciones; lanza un error claro si algo no cuadra |
| `violates(?Regla, +Cursos, -Detalle)` | `rules.pl` | Tiene éxito si la combinación viola esa regla y entrega el detalle; con `Regla` sin instanciar enumera todas las reglas violadas |
| `balance_violation/2`, `area_violation/2`, `incompatibility_violation/2` | `rules.pl` | Las tres reglas, parametrizadas por los hechos de política |
| `incompatible/2`, `career_credits/3`, `area_count/3` | `rules.pl` | Predicados multi-modo auxiliares de las reglas |
| `rejection_reason(+Cursos, -Razon)` | `reasoning.pl` | La primera regla violada según `rule_order/1` (con corte); falla si la combinación cumple |
| `complies(+Cursos)` | `reasoning.pl` | Cumple si no hay razón de rechazo (negación por falla) |
| `removable(+Cursos, ?Curso)` | `reasoning.pl` | Un curso que, quitado, deja la combinación válida |
| `evaluate(+Combinacion, -Resultado)` | `reasoning.pl` | Junta veredicto, razón y cursos a quitar |
| `export_results/2` | `export.pl` | Escribe el archivo de salida |

### Validaciones del cargador

El cargador revisa el contenido de los archivos (no son reglas de política) y se detiene con un mensaje que dice qué falló, o solo avisa, según el caso:

- **Se detiene (código 1):** archivo inexistente, JSON dañado o truncado, falta la lista `combinations`, `combinationCount` distinto de la cantidad real, ids repetidos o no enteros, un campo faltante en una combinación o curso (por ejemplo `area`), un área vacía, créditos negativos o no enteros, un hecho de política no válido, que falte o haya más de un `max_courses_per_area/1` o `rule_order/1`, y un `rule_order/1` con reglas desconocidas o repetidas.
- **Solo avisa:** archivo sin combinaciones (la salida queda con la lista de resultados vacía), `totalCredits` que no coincide con la suma de los cursos, un área fuera del catálogo cerrado y una carrera sin `max_percentage/2` (en ese caso se entiende que no tiene límite).

## Limitaciones detectadas hasta el momento

- El JSON de combinaciones se lee completo en memoria con `json_read_dict`, y los resultados se juntan con `findall` antes de escribirse; con una cantidad muy grande de combinaciones (Racket genera todos los subconjuntos posibles de los cursos de interés) el consumo de memoria crece de forma proporcional.
- La salida se escribe con el formato legible de `json_write_dict`, por lo que el archivo es grande: una salida de unas 30 000 combinaciones pesa alrededor de 26 MB.
- Solo se reporta **una** razón por combinación (la primera según `rule_order/1`), como pide el enunciado; las demás violaciones existen pero no se exportan.
- Los cursos a quitar se calculan de uno en uno: si una combinación solo se arregla quitando dos cursos a la vez, `removable` queda vacío.
- Una carrera sin `max_percentage/2` en la política se entiende como "sin límite" (el programa avisa por la salida de error), y `rule_order/1` puede dejar fuera una regla, en cuyo caso esa regla simplemente no se evalúa.
- Si dos cursos de una combinación tienen el mismo código (con grupos distintos), el cálculo de `removable` los trata como cursos separados, pero la política los identifica solo por código; con los datos de Racket esto no pasa porque no se genera más de un grupo por curso.
