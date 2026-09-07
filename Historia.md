# Historia TDD — Rojo → Verde → Refactor

Las iteraciones 1 y 2 vienen guiadas en el README y son el punto de partida del repositorio.
**Las iteraciones 3 a 7 son el trabajo de este taller.** Cada una documenta los tres pasos del
ciclo, con el código exacto de cada paso.

Regla que se respetó en todo el proceso: **ninguna línea de producción se escribió sin una prueba
en rojo que la exigiera**, y **ningún refactor se hizo con la barra en rojo**.

---

## Estado de partida (iteraciones 1 y 2, recibidas)

```java
public RegisterResult registerVoter(Person p) {
    if (p == null) {
        return RegisterResult.INVALID;   // R1
    }
    if (!p.isAlive()) {
        return RegisterResult.DEAD;      // R3
    }
    return RegisterResult.VALID;         // devuelve VALID para todo lo demás
}
```

Tres pruebas en verde (`shouldRegisterValidPerson`, `shouldRejectDeadPerson`,
`shouldReturnInvalidWhenPersonIsNull`) y cuatro reglas sin implementar. Ese último `return VALID`
es un mentiroso: pasa las pruebas que existen y falla todo lo demás. Las siguientes iteraciones
consisten en escribir las pruebas que lo desenmascaran, una a la vez.

---

## Iteración 3 — Documento inválido (R2)

### 🔴 Rojo

```java
@Test
@DisplayName("R2: un documento igual a cero se rechaza con INVALID (valor limite)")
void shouldRejectWhenIdIsZero() {
    // Arrange
    Person person = new Person("Ana", 0, 25, Gender.FEMALE, true);

    // Act
    RegisterResult result = registry.registerVoter(person);

    // Assert
    assertEquals(RegisterResult.INVALID, result);
}
```

```text
expected: <INVALID> but was: <VALID>
```

Se eligió `id = 0` y no `id = -1` **a propósito**: `0` es el valor límite de la clase inválida y es
donde falla la confusión clásica entre `id < 0` e `id <= 0`. Un `-1` habría pasado con una
implementación defectuosa. Este es el [Defecto D01](https://github.com/EthianWhor/Taller---Pruebas-unitarias/blob/main/defectos.md).

### 🟢 Verde

Implementación mínima, una sola guarda:

```java
if (p.getId() <= 0) {
    return RegisterResult.INVALID;
}
```

Barra verde. Se agregó de inmediato `shouldRejectWhenIdIsNegative` (que ya pasaba) como prueba de
regresión, y `shouldAcceptWhenIdIsOne` para **fijar el borde por el otro lado**: sin ella, cambiar
la guarda a `p.getId() <= 1` seguiría pasando toda la suite.

### 🔵 Refactor

Nada que limpiar todavía. Un refactor vacío también es una respuesta válida del ciclo: lo que no se
puede omitir es **preguntarse** si hay algo que limpiar.

---

## Iteración 4 — Edad biológicamente imposible (R4)

### 🔴 Rojo

```java
@Test
@DisplayName("R4: una edad negativa se rechaza con INVALID_AGE (valor limite -1)")
void shouldRejectNegativeAge() {
    Person person = new Person("Juan", 101, -1, Gender.MALE, true);
    RegisterResult result = registry.registerVoter(person);
    assertEquals(RegisterResult.INVALID_AGE, result);
}
```

La prueba **no compila**: `RegisterResult.INVALID_AGE` no existía en el enum del punto de partida.
Un error de compilación en la prueba también es rojo — es la señal de que el dominio debe crecer.
Defectos [D02](https://github.com/EthianWhor/Taller---Pruebas-unitarias/blob/main/defectos.md) y [D03](https://github.com/EthianWhor/Taller---Pruebas-unitarias/blob/main/defectos.md).

### 🟢 Verde

Primero la constante que la prueba exige:

```java
public enum RegisterResult { VALID, DUPLICATED, INVALID, DEAD, UNDERAGE, INVALID_AGE }
```

Y luego la guarda:

```java
if (p.getAge() < 0 || p.getAge() > 120) {
    return RegisterResult.INVALID_AGE;
}
```

### 🔵 Refactor

Los literales `0` y `120` son *números mágicos*: dicen **qué** vale la frontera pero no **por qué**.
Se extrajeron a constantes con nombre de negocio:

```java
static final int MIN_BIOLOGICAL_AGE = 0;
static final int MAX_BIOLOGICAL_AGE = 120;
```

Y se añadió `shouldAcceptMaxAge120`, que fija el borde superior **aceptado**. Es la prueba que impide
la sobrecorrección: sin ella, escribir `>= 120` en vez de `> 120` seguiría en verde y dejaría por
fuera a las personas de exactamente 120 años.

---

## Iteración 5 — Menor de edad (R5)

### 🔴 Rojo

```java
@Test
@DisplayName("R5: una persona de 17 anios se rechaza con UNDERAGE (valor limite)")
void shouldRejectUnderageAt17() {
    Person person = new Person("Sofia", 105, 17, Gender.FEMALE, true);
    RegisterResult result = registry.registerVoter(person);
    assertEquals(RegisterResult.UNDERAGE, result);
}
```

```text
expected: <UNDERAGE> but was: <VALID>
```

Es el [Defecto D04](https://github.com/EthianWhor/Taller---Pruebas-unitarias/blob/main/defectos.md), el de mayor severidad de todos: no produce un dato malo, produce
una violación de la ley electoral.

### 🟢 Verde

```java
if (p.getAge() < 18) {
    return RegisterResult.UNDERAGE;
}
```

**Punto no obvio:** esta guarda tiene que ir *después* de la de R4, no antes. Si fuera al revés,
una edad de `-1` entraría por `< 18` y devolvería `UNDERAGE` en vez de `INVALID_AGE`. Es la primera
vez en el taller en que el **orden** de dos guardas cambia el resultado, y la prueba
`shouldRejectNegativeAge` de la iteración anterior es la que lo detecta: al ubicar mal la guarda,
esa prueba se pone en rojo inmediatamente. *Las pruebas viejas son las que protegen los cambios
nuevos.*

### 🔵 Refactor

`18` se extrajo a `MIN_VOTING_AGE`, y se añadieron los dos bordes que faltaban:
`shouldAcceptAdultAt18` (borde aceptado) y `shouldRejectUnderageAtZero` (borde inferior de la clase
"menor").

---

## Iteración 6 — Documento duplicado (R6)

Esta es la iteración más interesante del taller, porque no se resuelve agregando una condición sino
**cambiando la naturaleza del objeto**: `Registry` pasa de ser una función pura a un objeto con
estado.

### 🔴 Rojo

```java
@Test
@DisplayName("R6: el segundo registro con el mismo documento se rechaza con DUPLICATED")
void shouldRejectDuplicatedId() {
    // Arrange
    Person first  = new Person("Carlos", 200, 30, Gender.MALE, true);
    Person second = new Person("Carla",  200, 25, Gender.FEMALE, true);
    registry.registerVoter(first);

    // Act
    RegisterResult result = registry.registerVoter(second);

    // Assert
    assertEquals(RegisterResult.DUPLICATED, result);
}
```

```text
expected: <DUPLICATED> but was: <VALID>
```

[Defecto D05](https://github.com/EthianWhor/Taller---Pruebas-unitarias/blob/main/defectos.md). Ninguna guarda puede arreglarlo: `Registry` **no tiene memoria**.

### 🟢 Verde

```java
private final Set<Integer> registeredIds = new HashSet<>();
...
if (!registeredIds.add(p.getId())) {
    return RegisterResult.DUPLICATED;
}
```

`Set.add` devuelve `false` si el elemento ya estaba, así que consulta y registro ocurren en una sola
operación.

### 🔁 Sub-ciclo: el defecto que introdujo la propia corrección

Al agregar la memoria surgió una pregunta que la especificación no responde: **¿un intento
rechazado consume el documento?** Se escribió la prueba antes de mirar el código:

```java
@Test
@DisplayName("R6: un intento rechazado no reserva el documento")
void shouldNotReserveIdWhenPreviousAttemptWasRejected() {
    // Arrange: el primer intento se rechaza por menor de edad, no se inscribe
    Person underage = new Person("Sofia", 203, 15, Gender.FEMALE, true);
    registry.registerVoter(underage);
    Person adultWithSameId = new Person("Sofia", 203, 18, Gender.FEMALE, true);

    // Act
    RegisterResult result = registry.registerVoter(adultWithSameId);

    // Assert
    assertEquals(RegisterResult.VALID, result);
}
```

Rojo: `expected: <VALID> but was: <DUPLICATED>`. La primera versión hacía el `add()` **antes** de
validar la edad, de modo que quien intentaba inscribirse a los 15 quedaba inhabilitado para siempre.
Es el [Defecto D06](https://github.com/EthianWhor/Taller---Pruebas-unitarias/blob/main/defectos.md), y el más valioso del registro: **no estaba en el enunciado**.

Verde: mover el `add()` para que sea la **última** guarda, justo antes de `return VALID`. La lección
generalizable es que el orden de las guardas deja de ser estético en cuanto una de ellas **muta
estado**.

### 🔵 Refactor

`Registry` ahora tiene estado, lo que vuelve **obligatorio** el `@BeforeEach` que la iteración 2
había introducido por limpieza: sin una instancia nueva por prueba, `shouldRejectDuplicatedId`
contaminaría a `shouldRegisterValidPerson` y el resultado dependería del orden de ejecución. Se
añadió `shouldNotShareRegisteredIdsBetweenInstances` para dejar esa garantía **verificada** y no
solo confiada al `@BeforeEach`.

Lo que empezó como una limpieza estética resultó ser una condición necesaria para la independencia
de las pruebas. Es el mejor argumento del taller de por qué el paso *Refactor* no es opcional.

---

## Iteración 7 — Refactor guiado por las pruebas de mutación

Esta iteración no la pidió una regla de negocio: la pidió **PIT**.

### 🔴 Rojo (rojo de *calidad*, no de comportamiento)

Con toda la suite en verde y la cobertura global en 95,7 %, el reporte de mutación se quedaba en
**91,7 % (22/24)**. Dos mutantes no morían:

```text
Person.getGender() -> replaced return value with null   NO_COVERAGE
Person.getName()   -> replaced return value with ""     NO_COVERAGE
```

Traducción: se podía hacer que `Person` devolviera basura sin que ninguna prueba se enterara, porque
`Registry` solo consulta `getId()`, `isAlive()` y `getAge()`. Es el [Defecto D07](https://github.com/EthianWhor/Taller---Pruebas-unitarias/blob/main/defectos.md).

### 🟢 Verde

Se añadió `PersonTest`, que afirma que el objeto conserva exactamente los datos con los que se
construyó:

```java
Person person = new Person("Ana Maria", 42, 30, Gender.FEMALE, true);

assertEquals("Ana Maria", person.getName());
assertEquals(Gender.FEMALE, person.getGender());
```

Ambos mutantes mueren.

### 🔵 Refactor

Se documentó en `Registry` el orden de evaluación como decisión de diseño explícita y se añadieron
las pruebas anidadas `OrdenDeEvaluacion` para que ese orden quede **fijado por pruebas** y no por un
comentario ([Defecto D08](https://github.com/EthianWhor/Taller---Pruebas-unitarias/blob/main/defectos.md)).

---

## Resumen de la traza

| Iteración | Regla | Prueba que puso el rojo | Cambio mínimo (verde) | Refactor |
|-----------|-------|-------------------------|------------------------|----------|
| 1 (recibida) | R7 | `shouldRegisterValidPerson` | `return VALID` | — |
| 2 (recibida) | R3 | `shouldRejectDeadPerson` | guarda `!isAlive()` | `@BeforeEach` + guarda `null` |
| **3** | R2 | `shouldRejectWhenIdIsZero` | guarda `getId() <= 0` | prueba de borde `id = 1` |
| **4** | R4 | `shouldRejectNegativeAge` (no compilaba) | enum + guarda de rango | constantes `MIN/MAX_BIOLOGICAL_AGE` |
| **5** | R5 | `shouldRejectUnderageAt17` | guarda `getAge() < 18` | constante `MIN_VOTING_AGE` + bordes |
| **6** | R6 | `shouldRejectDuplicatedId` | `Set<Integer> registeredIds` | mover el `add()` al final (D06) |
| **7** | — | mutantes sobrevivientes en PIT | `PersonTest` | pruebas de orden de evaluación |

---

## Mensajes de commit sugeridos para esta traza

```text
test: reject non-positive id (RED)
feat: minimal id guard (GREEN)
refactor: pin lower boundary with id=1 test (REFACTOR)

test: reject biologically impossible age (RED)
feat: add INVALID_AGE and range guard (GREEN)
refactor: extract MIN/MAX_BIOLOGICAL_AGE constants (REFACTOR)

test: reject underage voter (RED)
feat: minimal voting age guard (GREEN)
refactor: extract MIN_VOTING_AGE and add boundary tests (REFACTOR)

test: reject duplicated document (RED)
feat: add registeredIds set (GREEN)
fix: do not reserve id on rejected attempt (D06)
refactor: verify per-instance state isolation (REFACTOR)

test: kill surviving Person getter mutants (RED via PIT)
test: pin rule evaluation order (D08)
```
