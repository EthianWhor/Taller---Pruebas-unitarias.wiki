# Resultados: cobertura y mutación

Todas las cifras de esta página fueron **medidas** sobre el proyecto final, con JDK 17 (Temurin
17.0.20.1) y Maven 3.9.9, ejecutando:

```sh
mvn clean verify                                            # JaCoCo
mvn test-compile org.pitest:pitest-maven:mutationCoverage    # PIT
```

---

## 1. Resumen

| Métrica | Valor | Umbral exigido |
|---------|-------|----------------|
| Cobertura de instrucciones (global) | **100 %** (141/141) | ≥ 80 % |
| Cobertura de líneas (global) | **100 %** (36/36) | — |
| Cobertura de ramas (global) | **100 %** (14/14) | — |
| Cobertura del paquete `domain` | **100 %** | ≥ 80 % |
| *Mutation score* | **100 %** (24/24 mutantes eliminados) | ≥ 60 % |
| *Test strength* (PIT) | **100 %** | — |
| Pruebas ejecutadas | **35** (24 por ejemplo + 11 propiedades ≈ 11 000 casos) | — |

```text
Tests run: 3,  Failures: 0, Errors: 0, Skipped: 0  -- PersonTest
Tests run: 11, Failures: 0, Errors: 0, Skipped: 0  -- RegistryPropertiesTest
Tests run: 21, Failures: 0, Errors: 0, Skipped: 0  -- RegistryTest (incluye OrdenDeEvaluacion)
BUILD SUCCESS
```

```text
>> Line Coverage (for mutated classes only): 27/27 (100%)
>> Generated 24 mutations Killed 24 (100%)
>> Mutations with no coverage 0. Test strength 100%
>> Ran 48 tests (2 tests per mutation)
BUILD SUCCESS
```

![Cobertura global JaCoCo](https://github.com/EthianWhor/Taller---Pruebas-unitarias/raw/main/entregables/evidencias/capturas/01-jacoco-global.png)

![Resumen PIT](https://github.com/EthianWhor/Taller---Pruebas-unitarias/raw/main/entregables/evidencias/capturas/04-pit-resumen.png)

![Salida de mvn clean test](https://github.com/EthianWhor/Taller---Pruebas-unitarias/raw/main/entregables/evidencias/capturas/06-salida-mvn-clean-test.png)

---

## 2. Cobertura por clase (JaCoCo)

Datos exactos de `target/site/jacoco/jacoco.csv`:

| Clase | Instrucciones | Líneas | Ramas | Métodos |
|-------|---------------|--------|-------|---------|
| `Registry` | 48/48 (100 %) | 15/15 | **14/14** | 2/2 |
| `Person` | 33/33 (100 %) | 12/12 | — | 6/6 |
| `RegisterResult` | 39/39 (100 %) | 7/7 | — | 1/1 |
| `Gender` | 21/21 (100 %) | 2/2 | — | 1/1 |
| **Total** | **141/141** | **36/36** | **14/14** | **10/10** |

Las **14 ramas** de `Registry` son las dos salidas de cada una de sus 7 condiciones (R1, R2, R3, las
dos comparaciones de R4, R5 y R6). Que estén todas cubiertas significa que cada regla se probó tanto
por el lado que rechaza como por el que deja pasar — que es exactamente lo que exigen los valores
límite documentados en [Clases de equivalencia](03-Clases-de-Equivalencia-y-Valores-Limite).

![Cobertura del paquete de dominio](https://github.com/EthianWhor/Taller---Pruebas-unitarias/raw/main/entregables/evidencias/capturas/02-jacoco-dominio.png)

![Registry linea por linea](https://github.com/EthianWhor/Taller---Pruebas-unitarias/raw/main/entregables/evidencias/capturas/03-jacoco-registry.png)

> **Sobre el 100 %.** No es una meta que se persiguiera: es consecuencia de que el dominio sea
> pequeño y esté completamente especificado por R1–R7. En un proyecto real con infraestructura, el
> 100 % global sería una señal de alarma (probablemente indicaría pruebas escritas para subir el
> número). Aquí no hay una sola línea de `src/main` que no corresponda a una regla de negocio, y por
> eso no hay ninguna que quede sin probar. La cifra que realmente vale es la de la sección
> siguiente.

---

## 3. Mutación (PIT)

PIT generó **24 mutantes** sobre el paquete `edu.unisabana.tyvs.domain` y las pruebas los eliminaron
todos.

| Operador de mutación | Qué cambia | Generados | Eliminados |
|----------------------|------------|-----------|------------|
| `NullReturnValsMutator` | el retorno se reemplaza por `null` | 8 | 8 (100 %) |
| `NegateConditionalsMutator` | invierte cada condición (`<` → `>=`, `==` → `!=`) | 7 | 7 (100 %) |
| `ConditionalsBoundaryMutator` | mueve el borde (`<` ↔ `<=`, `>` ↔ `>=`) | 4 | 4 (100 %) |
| `PrimitiveReturnsMutator` | el retorno numérico se reemplaza por `0` | 2 | 2 (100 %) |
| `EmptyObjectReturnValsMutator` | el retorno se reemplaza por `""` | 1 | 1 (100 %) |
| `BooleanTrueReturnValsMutator` | el retorno booleano se fija en `true` | 1 | 1 (100 %) |
| `BooleanFalseReturnValsMutator` | el retorno booleano se fija en `false` | 1 | 1 (100 %) |
| **Total** | | **24** | **24 (100 %)** |

Repartidos en 18 mutantes sobre `Registry` y 6 sobre `Person`. Los datos completos, con la prueba
que mató a cada mutante, están en `entregables/evidencias/pit/mutations.xml`.

Los 4 mutantes de `ConditionalsBoundaryMutator` son los más relevantes del taller: son exactamente
los errores *off-by-one* de los cuatro bordes del dominio — `id 0`/`1`, `edad -1`/`0`, `17`/`18` y
`120`/`121`. Que estén los cuatro eliminados es la verificación mecánica de que **cada frontera se
probó por ambos lados**. Sin
`shouldAcceptAdultAt18`, el mutante que convierte `edad < 18` en `edad <= 18` sobreviviría, la
cobertura seguiría en 100 % y nadie se enteraría de que las personas de 18 años quedaron excluidas
del censo electoral.

![Mutantes de Registry en PIT](https://github.com/EthianWhor/Taller---Pruebas-unitarias/raw/main/entregables/evidencias/capturas/05-pit-registry.png)

---

## 4. Análisis de los mutantes que **no** morían

El *mutation score* llegó al 100 % **después** de la iteración 7. Antes de ella —es decir, con las
mismas 21 pruebas de `RegistryTest` y las 11 propiedades, pero sin `PersonTest`— la medición fue
otra. Los números de abajo son de una ejecución real, hecha eliminando temporalmente `PersonTest`:

| Métrica | Sin `PersonTest` | Con `PersonTest` |
|---------|------------------|-------------------|
| Cobertura de instrucciones (global) | 135/141 = **95,7 %** | 141/141 = **100 %** |
| Cobertura de `Person` | 27/33 = **81,8 %** | 33/33 = **100 %** |
| Métodos de `Person` cubiertos | 4/6 | 6/6 |
| *Mutation score* | 22/24 = **91,7 %** | 24/24 = **100 %** |

Los dos mutantes que no morían:

```text
edu.unisabana.tyvs.domain.model.Person.getGender  ->  replaced return value with null
edu.unisabana.tyvs.domain.model.Person.getName    ->  replaced return value with ""
```

### 4.1 Qué comportamiento no estaba verificado

`Registry` consulta `getId()`, `isAlive()` y `getAge()`, pero **nunca** `getName()` ni `getGender()`.
Como toda la suite pasaba por `Registry`, esos dos métodos no participaban en ningún resultado
verificado: se podía hacer que `getName()` devolviera siempre la cadena vacía y ninguna prueba
protestaba. Traducido al negocio: se podía emitir un certificado electoral con el nombre en blanco y
la suite seguía en verde.

### 4.2 La prueba que los elimina

```java
@Test
@DisplayName("Person conserva los datos con los que fue construida")
void shouldExposeTheValuesItWasBuiltWith() {
    // Arrange
    Person person = new Person("Ana Maria", 42, 30, Gender.FEMALE, true);

    // Act & Assert: el objeto no transforma sus datos, los conserva
    assertEquals("Ana Maria", person.getName());
    assertEquals(42, person.getId());
    assertEquals(30, person.getAge());
    assertEquals(Gender.FEMALE, person.getGender());
    assertTrue(person.isAlive());
}
```

Con ella, ambos mutantes mueren y el score sube a 100 %. Está documentado como
[Defecto D07](https://github.com/EthianWhor/Taller---Pruebas-unitarias/blob/main/defectos.md).

### 4.3 Un matiz que la medición corrigió

El README anticipa que estos mutantes aparecerían como **SURVIVED**, porque *"los getters se
ejecutan al construir el objeto y por eso JaCoCo los cuenta como cubiertos"*. La medición real dice
otra cosa: PIT los clasificó como **`NO_COVERAGE`**, y JaCoCo reportó `Person` con **2 métodos sin
cubrir**, no con el 100 %.

La razón es que el constructor de `Person` asigna los campos directamente (`this.name = name`) sin
pasar por los getters, así que construir un objeto **no** los ejecuta. Ambas herramientas coinciden
porque en este proyecto nadie los llamaba en absoluto.

La diferencia entre las dos etiquetas importa al leer un reporte de PIT:

| Etiqueta | Significa | Qué hacer |
|----------|-----------|-----------|
| `SURVIVED` | El código **se ejecutó** y aun así ninguna prueba notó el cambio | Falta una **aserción** |
| `NO_COVERAGE` | El código **nunca se ejecutó** | Falta una **prueba** |

Ambas cuentan igual contra el *mutation score*, pero apuntan a arreglos distintos. Aquí faltaba la
prueba, no la aserción.

---

## 5. ¿Se puede tener 100 % de cobertura y 0 % de mutación?

Sí, y el README propone construir el ejemplo. Es inmediato:

```java
@Test
void pruebaInutil() {
    new Registry().registerVoter(new Person("X", 1, 30, Gender.FEMALE, true));
    // sin ningún assert
}
```

Una suite formada **solo** por pruebas de esta forma —una por cada camino de `Registry`— ejecutaría
todas las líneas y todas las ramas: **100 % de cobertura**. Y como no verifica nada, *cualquier*
mutación seguiría pasando: **0 % de mutación**. El caso extremo demuestra la asimetría entre las dos
métricas:

- La **cobertura** mide qué código se ejecutó. Se puede inflar sin escribir una sola aserción, y es
  la métrica que casi todas las organizaciones exigen. De ahí el nombre *coverage theater*.
- La **mutación** mide qué comportamiento se verificó. **No se puede inflar sin aserciones reales**:
  la única forma de matar un mutante es que alguna prueba falle cuando el código cambia.

La conclusión práctica no es que la cobertura sea inútil, sino que es un **detector de huecos, no un
certificado de calidad**: sirve para encontrar código que nadie ejecuta, y hasta ahí llega. Una
cobertura baja es una mala noticia confiable; una cobertura alta no es una buena noticia confiable.
En este proyecto las dos cifras coinciden en 100 %, y esa coincidencia —no el 100 % por sí solo— es
la evidencia de que las pruebas verifican y no solo recorren.

---

## 6. Reproducir estas cifras

```powershell
powershell -ExecutionPolicy Bypass -File entregables\scripts\generar-evidencias.ps1
```

El `pom.xml` tiene configurado `<mutationThreshold>60</mutationThreshold>`: si el *mutation score*
baja de 60, el build **falla**. Es un control de calidad activo, no un reporte informativo.
