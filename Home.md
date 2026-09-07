# Taller de Pruebas Unitarias — Registraduría

**Curso:** Testing y Validación de Software · **Programa:** Maestría en Ingeniería de Software, Universidad de La Sabana
**Autor:** Ethian White (352225)
**Repositorio:** <https://github.com/EthianWhor/Taller---Pruebas-unitarias> · **Rama principal:** `main`

---

## 1. El dominio

La Registraduría inscribe ciudadanos con intención de votar en las próximas elecciones y emite el
certificado electoral de quienes queden inscritos válidamente. Todo el taller gira alrededor de una
sola operación de dominio:

```java
RegisterResult registerVoter(Person p)
```

El dominio se modeló siguiendo **Arquitectura Limpia**: `Person`, `Gender` y `RegisterResult` son
modelos puros, `Registry` es el servicio que concentra las reglas de negocio, y **nada** en
`src/main` conoce bases de datos, HTTP ni frameworks. Esa es la razón por la que las pruebas no
necesitan mocks, contenedores ni configuración: el dominio es directamente instanciable.

### Reglas de negocio

| # | Regla | Resultado |
|---|-------|-----------|
| R1 | La persona no puede ser nula | `INVALID` |
| R2 | El documento debe ser positivo (`id > 0`) | `INVALID` |
| R3 | La persona debe estar viva | `DEAD` |
| R4 | La edad debe ser biológicamente posible (`0 ≤ edad ≤ 120`) | `INVALID_AGE` |
| R5 | La persona debe ser mayor de edad (`edad ≥ 18`) | `UNDERAGE` |
| R6 | Solo una inscripción por documento | `DUPLICATED` |
| R7 | Si cumple todo lo anterior, queda registrada | `VALID` |

> **Decisión de diseño — orden de evaluación.** Las reglas se evalúan en orden R1 → R7 y **la
> primera que falla determina el resultado**. Consecuencias concretas: una persona muerta de 15 años
> devuelve `DEAD` (no `UNDERAGE`), y una persona muerta con `id = 0` devuelve `INVALID` (no `DEAD`).
> Esta decisión no es cosmética: cambia el resultado esperado de varias pruebas, por lo que está
> fijada por las pruebas anidadas en `RegistryTest.OrdenDeEvaluacion` y por la propiedad
> `elPrimerRegistroCoincideConLaEspecificacion`. Ver [Defecto D08](https://github.com/EthianWhor/Taller---Pruebas-unitarias/blob/main/defectos.md).

---

## 2. Alcance de la entrega

| Elemento | Estado |
|----------|--------|
| Iteraciones 1 y 2 (guiadas en el README) | Punto de partida recibido |
| Iteraciones 3 a 7 (`id`, edad, minoría de edad, duplicados, refactor guiado por mutación) | **Construidas con TDD en este trabajo** |
| Pruebas por ejemplo con patrón AAA | 24 pruebas (`RegistryTest`, `PersonTest`) |
| Pruebas basadas en propiedades (jqwik) | 11 propiedades (`RegistryPropertiesTest`) |
| Cobertura (JaCoCo) y mutación (PIT) | Medidas y analizadas |
| Registro de defectos | 9 defectos documentados ([`defectos.md`](https://github.com/EthianWhor/Taller---Pruebas-unitarias/blob/main/defectos.md)) |

**Fuera de alcance (deliberadamente):** validación del nombre, persistencia entre ejecuciones,
concurrencia y capas de aplicación/infraestructura. Las razones están en
[Reflexión final](08-Reflexion-Final).

---

## 3. Índice del Wiki

| Página | Contenido |
|--------|-----------|
| [01 · Historia TDD](01-Historia-TDD) | Los 5 ciclos Rojo → Verde → Refactor construidos, con el código de cada paso |
| [02 · Patrón AAA](02-Patron-AAA) | Cómo se estructuró cada prueba y las pautas adoptadas |
| [03 · Clases de equivalencia y valores límite](03-Clases-de-Equivalencia-y-Valores-Limite) | Partición del espacio de entradas y justificación de cada borde |
| [04 · Escenarios BDD](04-Escenarios-BDD) | Given–When–Then de cada regla, trazado a su prueba |
| [05 · Pruebas basadas en propiedades](05-Pruebas-Basadas-en-Propiedades) | Las 11 propiedades y el contraejemplo reducido por *shrinking* |
| [06 · Resultados: cobertura y mutación](06-Resultados-Cobertura-y-Mutacion) | JaCoCo vs. PIT, capturas y análisis de mutantes sobrevivientes |
| [07 · Matriz de pruebas](07-Matriz-de-Pruebas) | Tabla entrada → resultado esperado → prueba que lo cubre |
| [08 · Reflexión final](08-Reflexion-Final) | Qué no se cubrió, qué defectos reales salieron y cómo mejorar `Registry` |

---

## 4. Cómo ejecutar

Desde la carpeta `registraduria/` (donde está el `pom.xml`):

```sh
mvn clean test                                              # solo pruebas
mvn clean verify                                            # pruebas + reporte JaCoCo
mvn test-compile org.pitest:pitest-maven:mutationCoverage   # pruebas de mutación
```

Reportes generados:

- Cobertura → `registraduria/target/site/jacoco/index.html`
- Mutación → `registraduria/target/pit-reports/index.html`

---

## 5. Enlaces al código

| Clase | Ruta |
|-------|------|
| `Registry` (servicio de dominio) | [`registraduria/src/main/java/edu/unisabana/tyvs/domain/service/Registry.java`](https://github.com/EthianWhor/Taller---Pruebas-unitarias/blob/main/registraduria/src/main/java/edu/unisabana/tyvs/domain/service/Registry.java) |
| `Person` | [`.../domain/model/Person.java`](https://github.com/EthianWhor/Taller---Pruebas-unitarias/blob/main/registraduria/src/main/java/edu/unisabana/tyvs/domain/model/Person.java) |
| `RegisterResult` | [`.../domain/model/RegisterResult.java`](https://github.com/EthianWhor/Taller---Pruebas-unitarias/blob/main/registraduria/src/main/java/edu/unisabana/tyvs/domain/model/RegisterResult.java) |
| `Gender` | [`.../domain/model/Gender.java`](https://github.com/EthianWhor/Taller---Pruebas-unitarias/blob/main/registraduria/src/main/java/edu/unisabana/tyvs/domain/model/Gender.java) |
| `RegistryTest` (pruebas por ejemplo) | [`.../test/.../domain/service/RegistryTest.java`](https://github.com/EthianWhor/Taller---Pruebas-unitarias/blob/main/registraduria/src/test/java/edu/unisabana/tyvs/domain/service/RegistryTest.java) |
| `RegistryPropertiesTest` (propiedades) | [`.../test/.../domain/service/RegistryPropertiesTest.java`](https://github.com/EthianWhor/Taller---Pruebas-unitarias/blob/main/registraduria/src/test/java/edu/unisabana/tyvs/domain/service/RegistryPropertiesTest.java) |
| `PersonTest` | [`.../test/.../domain/model/PersonTest.java`](https://github.com/EthianWhor/Taller---Pruebas-unitarias/blob/main/registraduria/src/test/java/edu/unisabana/tyvs/domain/model/PersonTest.java) |
