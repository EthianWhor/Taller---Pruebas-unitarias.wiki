# Escenarios BDD (Given – When – Then)

Cada regla de negocio se expresó como un escenario en lenguaje de negocio antes de escribir la
prueba. La tabla mantiene la **trazabilidad en las dos direcciones**: de la regla al escenario, del
escenario al método de prueba que lo verifica.

Contexto común a todos los escenarios (el `@BeforeEach`):

```gherkin
Antecedentes:
  Dado un servicio de Registraduría recién iniciado, sin inscripciones previas
```

---

## 1. Escenarios de regla de negocio

### R1 — Persona nula

```gherkin
Escenario: Rechazar una solicitud sin persona
  Dado que la solicitud de inscripción no contiene ninguna persona
  Cuando intento registrarla
  Entonces el resultado debe ser INVALID
```

→ `shouldReturnInvalidWhenPersonIsNull`

---

### R2 — Documento inválido

```gherkin
Escenario: Rechazar un documento no positivo
  Dado que existe una persona viva de 25 años con número de documento 0
  Cuando intento registrarla
  Entonces el resultado debe ser INVALID

Escenario: Rechazar un documento negativo
  Dado que existe una persona viva de 25 años con número de documento -5
  Cuando intento registrarla
  Entonces el resultado debe ser INVALID

Escenario: Aceptar el primer documento válido
  Dado que existe una persona viva de 25 años con número de documento 1
  Cuando intento registrarla
  Entonces el resultado debe ser VALID
```

→ `shouldRejectWhenIdIsZero`, `shouldRejectWhenIdIsNegative`, `shouldAcceptWhenIdIsOne`

---

### R3 — Persona fallecida

```gherkin
Escenario: Rechazar a una persona fallecida
  Dado que existe una persona fallecida de 40 años con documento válido
  Cuando intento registrarla
  Entonces el resultado debe ser DEAD
```

→ `shouldRejectDeadPerson`

---

### R4 — Edad biológicamente imposible

```gherkin
Escenario: Rechazar una edad negativa
  Dado que existe una persona viva con edad registrada de -1 años
  Cuando intento registrarla
  Entonces el resultado debe ser INVALID_AGE

Escenario: Rechazar una edad superior a la máxima posible
  Dado que existe una persona viva con edad registrada de 121 años
  Cuando intento registrarla
  Entonces el resultado debe ser INVALID_AGE

Escenario: Aceptar la edad máxima posible
  Dado que existe una persona viva de 120 años con documento válido
  Cuando intento registrarla
  Entonces el resultado debe ser VALID
```

→ `shouldRejectNegativeAge`, `shouldRejectInvalidAgeOver120`, `shouldAcceptMaxAge120`

---

### R5 — Mayoría de edad

```gherkin
Escenario: Rechazar a una persona menor de edad
  Dado que existe una persona viva de 17 años con documento válido
  Cuando intento registrarla
  Entonces el resultado debe ser UNDERAGE

Escenario: Rechazar a un recién nacido
  Dado que existe una persona viva de 0 años con documento válido
  Cuando intento registrarla
  Entonces el resultado debe ser UNDERAGE

Escenario: Aceptar a quien acaba de alcanzar la mayoría de edad
  Dado que existe una persona viva de 18 años con documento válido
  Cuando intento registrarla
  Entonces el resultado debe ser VALID
```

→ `shouldRejectUnderageAt17`, `shouldRejectUnderageAtZero`, `shouldAcceptAdultAt18`

---

### R6 — Una inscripción por documento

```gherkin
Escenario: Rechazar una segunda inscripción con el mismo documento
  Dado que una persona con documento 200 ya quedó inscrita
  Cuando intento registrar a otra persona con el mismo documento 200
  Entonces el resultado debe ser DUPLICATED

Escenario: Permitir inscripciones con documentos distintos
  Dado que una persona con documento 201 ya quedó inscrita
  Cuando intento registrar a otra persona con documento 202
  Entonces el resultado debe ser VALID

Escenario: Un intento rechazado no bloquea el documento
  Dado que una persona de 15 años con documento 203 fue rechazada por minoría de edad
  Cuando esa misma persona intenta registrarse al cumplir 18 años
  Entonces el resultado debe ser VALID

Escenario: Cada servicio lleva su propio registro
  Dado que una persona con documento 204 quedó inscrita en un servicio
  Cuando intento registrarla en otro servicio recién iniciado
  Entonces el resultado debe ser VALID
```

→ `shouldRejectDuplicatedId`, `shouldRegisterDifferentIds`,
`shouldNotReserveIdWhenPreviousAttemptWasRejected`, `shouldNotShareRegisteredIdsBetweenInstances`

El tercer escenario es el que descubrió el [Defecto D06](https://github.com/EthianWhor/Taller---Pruebas-unitarias/blob/main/defectos.md). Escrito en
Given–When–Then, la pregunta de negocio que estaba sin responder salta a la vista: *«¿qué le pasa a
quien intentó inscribirse antes de tiempo?»*. En código, esa pregunta estaba escondida en el orden
de dos líneas.

---

### R7 — Camino feliz

```gherkin
Escenario: Inscribir a un votante válido
  Dado que existe una persona viva de 30 años con documento único
  Cuando intento registrarla
  Entonces el resultado debe ser VALID
```

→ `shouldRegisterValidPerson`

---

## 2. Escenarios de orden de evaluación

Cuando una solicitud incumple **varias** reglas a la vez, el ciudadano debe recibir un único motivo
de rechazo. Cuál sea es una decisión de negocio, no un detalle técnico.

```gherkin
Escenario: El documento se valida antes que el estado de vida
  Dado que existe una persona fallecida con documento 0
  Cuando intento registrarla
  Entonces el resultado debe ser INVALID
  # Y no DEAD: sin un documento válido no hay a quién consultar en el registro civil

Escenario: El estado de vida prevalece sobre la minoría de edad
  Dado que existe una persona fallecida de 15 años
  Cuando intento registrarla
  Entonces el resultado debe ser DEAD
  # Y no UNDERAGE: informar "es menor de edad" sobre alguien fallecido sería incorrecto

Escenario: El estado de vida prevalece sobre una edad imposible
  Dado que existe una persona fallecida con edad registrada de 500 años
  Cuando intento registrarla
  Entonces el resultado debe ser DEAD

Escenario: La validez de la edad prevalece sobre el duplicado
  Dado que una persona con documento 302 ya quedó inscrita
  Cuando intento registrar a alguien con ese documento y edad registrada de 130 años
  Entonces el resultado debe ser INVALID_AGE
  # Y no DUPLICATED: el dato está corrupto, no es un intento legítimo de doble inscripción
```

→ pruebas anidadas en `RegistryTest.OrdenDeEvaluacion`

---

## 3. Trazabilidad regla ↔ escenario ↔ prueba

| Regla | Escenarios | Pruebas | Propiedad jqwik equivalente |
|-------|-----------|---------|------------------------------|
| R1 | 1 | `shouldReturnInvalidWhenPersonIsNull` | — (no aplica: `null` no es un rango) |
| R2 | 3 | `shouldRejectWhenIdIsZero`, `shouldRejectWhenIdIsNegative`, `shouldAcceptWhenIdIsOne` | `todoDocumentoNoPositivoEsInvalido` |
| R3 | 1 | `shouldRejectDeadPerson` | `unaPersonaNoVivaSiempreEsRechazada` |
| R4 | 3 | `shouldRejectNegativeAge`, `shouldRejectInvalidAgeOver120`, `shouldAcceptMaxAge120` | `todaEdadNegativaEsInvalida`, `todaEdadMayorA120EsInvalida` |
| R5 | 3 | `shouldRejectUnderageAtZero`, `shouldRejectUnderageAt17`, `shouldAcceptAdultAt18` | `todoMenorDeEdadEsRechazado` |
| R6 | 4 | `shouldRejectDuplicatedId`, `shouldRegisterDifferentIds`, `shouldNotReserveIdWhenPreviousAttemptWasRejected`, `shouldNotShareRegisteredIdsBetweenInstances` | `elSegundoRegistroDelMismoDocumentoSiempreEsDuplicado` |
| R7 | 1 | `shouldRegisterValidPerson`, `shouldRegisterFirstOccurrenceOfAnId` | `todoAdultoValidoSeRegistra` |
| Orden R1–R7 | 4 | `RegistryTest.OrdenDeEvaluacion` | `elPrimerRegistroCoincideConLaEspecificacion` |

**Ninguna regla queda sin escenario y ningún escenario sin prueba.** Esa doble cobertura es lo que
permite responder, ante un cambio de requisito, qué pruebas hay que tocar — y ante una prueba en
rojo, qué le importa al negocio.

---

## 4. Nota sobre la implementación

Los escenarios se escribieron en Gherkin como **especificación**, y se implementaron con JUnit 5 +
`@DisplayName` en lugar de Cucumber. La razón es de alcance: introducir un runner de Gherkin
añadiría una capa de *glue code* e infraestructura al proyecto sin cambiar lo que se verifica, y el
taller es explícito en que todas las pruebas se enfocan en el **dominio** y se mantienen libres de
frameworks. El `@DisplayName` de cada prueba conserva la redacción de negocio en el reporte de
Surefire, que es el beneficio concreto que aporta BDD aquí.
