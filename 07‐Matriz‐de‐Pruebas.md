# Matriz de pruebas

Trazabilidad completa: **clase de equivalencia → entrada representativa → resultado esperado →
prueba que lo cubre**. Es la tabla que permite responder dos preguntas de mantenimiento: *si cambia
esta regla, ¿qué pruebas hay que tocar?* y *si esta prueba se pone en rojo, ¿qué regla se rompió?*

Leyenda de la columna **Tipo**: `CE` = representante de clase de equivalencia · `VL` = valor límite ·
`ORD` = interacción por orden de evaluación.

---

## 1. Pruebas por ejemplo — `RegistryTest`

| # | Regla | Tipo | Clase de equivalencia | Entrada representativa | Resultado esperado | Prueba |
|---|-------|------|------------------------|------------------------|--------------------|--------|
| 1 | R1 | CE | Persona nula | `null` | `INVALID` | `shouldReturnInvalidWhenPersonIsNull` |
| 2 | R2 | **VL** | Documento inválido, borde | `Person("Ana", 0, 25, FEMALE, true)` | `INVALID` | `shouldRejectWhenIdIsZero` |
| 3 | R2 | CE | Documento inválido, interior | `Person("Ana", -5, 25, FEMALE, true)` | `INVALID` | `shouldRejectWhenIdIsNegative` |
| 4 | R2 | **VL** | Documento válido, borde inferior | `Person("Ana", 1, 25, FEMALE, true)` | `VALID` | `shouldAcceptWhenIdIsOne` |
| 5 | R3 | CE | No viva | `Person("Carlos", 2, 40, MALE, false)` | `DEAD` | `shouldRejectDeadPerson` |
| 6 | R4 | **VL** | Edad imposible, borde inferior | `Person("Juan", 101, -1, MALE, true)` | `INVALID_AGE` | `shouldRejectNegativeAge` |
| 7 | R4 | **VL** | Edad imposible, borde superior | `Person("Matusalen", 102, 121, UNIDENTIFIED, true)` | `INVALID_AGE` | `shouldRejectInvalidAgeOver120` |
| 8 | R4 | **VL** | Edad válida, borde superior | `Person("Elena", 103, 120, FEMALE, true)` | `VALID` | `shouldAcceptMaxAge120` |
| 9 | R5 | **VL** | Menor, borde inferior | `Person("Bebe", 104, 0, UNIDENTIFIED, true)` | `UNDERAGE` | `shouldRejectUnderageAtZero` |
| 10 | R5 | **VL** | Menor, borde superior | `Person("Sofia", 105, 17, FEMALE, true)` | `UNDERAGE` | `shouldRejectUnderageAt17` |
| 11 | R5 | **VL** | Adulta, borde inferior | `Person("Pedro", 106, 18, MALE, true)` | `VALID` | `shouldAcceptAdultAt18` |
| 12 | R6 | CE | Documento nuevo | `Person("Carlos", 200, 30, MALE, true)` | `VALID` | `shouldRegisterFirstOccurrenceOfAnId` |
| 13 | R6 | CE | Documento ya inscrito | `id=200` inscrito, luego `Person("Carla", 200, 25, FEMALE, true)` | `DUPLICATED` | `shouldRejectDuplicatedId` |
| 14 | R6 | CE | Documentos distintos | `id=201` inscrito, luego `id=202` | `VALID` | `shouldRegisterDifferentIds` |
| 15 | R6 | CE | Documento intentado pero rechazado | `id=203` a los 15 (rechazado), luego a los 18 | `VALID` | `shouldNotReserveIdWhenPreviousAttemptWasRejected` |
| 16 | R6 | CE | Estado aislado por instancia | `id=204` inscrito en un `Registry`, luego en otro nuevo | `VALID` | `shouldNotShareRegisteredIdsBetweenInstances` |
| 17 | R7 | CE | Camino feliz | `Person("Ana", 1, 30, FEMALE, true)` | `VALID` | `shouldRegisterValidPerson` |
| 18 | R2>R3 | **ORD** | Documento inválido y no viva | `Person("Fantasma", 0, 40, MALE, false)` | `INVALID` | `OrdenDeEvaluacion.shouldPreferInvalidOverDeadWhenIdIsAlsoInvalid` |
| 19 | R3>R5 | **ORD** | No viva y menor de edad | `Person("Nicolas", 300, 15, MALE, false)` | `DEAD` | `OrdenDeEvaluacion.shouldPreferDeadOverUnderage` |
| 20 | R3>R4 | **ORD** | No viva y edad imposible | `Person("Momia", 301, 500, UNIDENTIFIED, false)` | `DEAD` | `OrdenDeEvaluacion.shouldPreferDeadOverInvalidAge` |
| 21 | R4>R6 | **ORD** | Edad imposible y documento duplicado | `id=302` inscrito, luego `Person("Ana", 302, 130, FEMALE, true)` | `INVALID_AGE` | `OrdenDeEvaluacion.shouldPreferInvalidAgeOverDuplicated` |

---

## 2. Pruebas del modelo — `PersonTest`

| # | Tipo | Qué fija | Entrada | Resultado esperado | Prueba |
|---|------|----------|---------|--------------------|--------|
| 22 | CE | El objeto conserva sus datos | `Person("Ana Maria", 42, 30, FEMALE, true)` | los cinco getters devuelven lo recibido | `shouldExposeTheValuesItWasBuiltWith` |
| 23 | CE | Valores no habituales del modelo | `Person("N N", 7, 55, UNIDENTIFIED, false)` | `UNIDENTIFIED`, `alive = false` | `shouldSupportUnidentifiedGenderAndDeadState` |
| 24 | CE | `Person` no valida: eso es de `Registry` | `Person("", -1, -5, MALE, true)` | los getters devuelven los valores fuera de rango | `shouldAcceptOutOfRangeValuesBecauseValidationBelongsToRegistry` |

> Estas tres pruebas existen por las **pruebas de mutación**, no por la cobertura:
> ver [Defecto D07](https://github.com/EthianWhor/Taller---Pruebas-unitarias/blob/main/defectos.md) y [Resultados](06-Resultados-Cobertura-y-Mutacion).

---

## 3. Propiedades — `RegistryPropertiesTest`

| # | Regla / Tipo | Rango recorrido | Resultado esperado | Propiedad |
|---|--------------|-----------------|--------------------|-----------|
| 25 | R2 | `id ∈ [-100000, 0]`, edad `[18,120]`, 3 géneros | `INVALID` | `todoDocumentoNoPositivoEsInvalido` |
| 26 | R3 | `id ∈ [1,100000]`, edad `[0,120]`, 3 géneros, `alive=false` | `DEAD` | `unaPersonaNoVivaSiempreEsRechazada` |
| 27 | R4 | `edad ∈ [-1000, -1]` | `INVALID_AGE` | `todaEdadNegativaEsInvalida` |
| 28 | R4 | `edad ∈ [121, 10000]` | `INVALID_AGE` | `todaEdadMayorA120EsInvalida` |
| 29 | R5 | `edad ∈ [0, 17]` | `UNDERAGE` | `todoMenorDeEdadEsRechazado` |
| 30 | R7 | `edad ∈ [18, 120]`, `id > 0`, viva | `VALID` | `todoAdultoValidoSeRegistra` |
| 31 | R6 | mismo `Registry`, misma persona válida dos veces | `VALID` y luego `DUPLICATED` | `elSegundoRegistroDelMismoDocumentoSiempreEsDuplicado` |
| 32 | Determinismo | todo el espacio con `id` y edad válidos | mismo resultado en dos instancias | `elResultadoNoDependeDeLaInstancia` |
| 33 | Totalidad | `int` completo (incluye `MIN/MAX_VALUE`) | nunca `null`, nunca excepción | `nuncaDevuelveNullNiLanzaExcepcion` |
| 34 | Invariante de partición | `int` completo | el resultado está en `RegisterResult.values()` | `elResultadoSiempreEsUnaClaseDeEquivalenciaDeclarada` |
| 35 | Oráculo de especificación | `id ∈ [-50,50]`, `edad ∈ [-50,200]`, 3 géneros, `alive` ambos | lo que dicta la tabla R1–R7 | `elPrimerRegistroCoincideConLaEspecificacion` |

Cada propiedad ejecuta 1000 casos generados por defecto.

---

## 4. Cobertura de la matriz por regla

| Regla | Pruebas por ejemplo | Propiedades | ¿Bordes probados por ambos lados? |
|-------|---------------------|-------------|-----------------------------------|
| R1 — persona nula | 1 | — | N/A (no es un rango) |
| R2 — documento | 3 | 1 | ✅ `0` / `1` |
| R3 — viva | 1 | 1 | ✅ exhaustivo (`boolean`) |
| R4 — edad posible | 3 | 2 | ✅ `-1` / `0` y `120` / `121` |
| R5 — mayoría de edad | 3 | 1 | ✅ `17` / `18` |
| R6 — duplicado | 5 | 1 | ✅ incluye el caso de intento rechazado |
| R7 — camino feliz | 2 | 1 | — |
| Orden R1→R7 | 4 | 1 | ✅ 4 pares de reglas en conflicto |

**Total: 24 pruebas por ejemplo + 11 propiedades (≈ 11 000 casos generados).**

---

## 5. Huecos conocidos de la matriz

Documentados aquí para que la tabla no aparente ser exhaustiva cuando no lo es:

| Escenario no cubierto | Por qué |
|-----------------------|---------|
| `name = null` o `""` como criterio de rechazo | No hay regla que lo pida. Ver [Defecto D09](https://github.com/EthianWhor/Taller---Pruebas-unitarias/blob/main/defectos.md), dejado abierto. |
| Concurrencia sobre el mismo `Registry` | `HashSet` no es *thread-safe*, pero el dominio del taller es de un solo hilo. Ver [Reflexión final](08-Reflexion-Final). |
| Persistencia entre ejecuciones | Fuera del dominio: correspondería a un repositorio en la capa de infraestructura. |
| Efecto del `gender` sobre el resultado | Ninguna regla lo consulta; se cubre por muestreo dentro de las propiedades. |
