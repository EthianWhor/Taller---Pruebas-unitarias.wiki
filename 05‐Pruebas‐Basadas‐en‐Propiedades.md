# Pruebas basadas en propiedades (jqwik)

Las clases de equivalencia parten de una idea potente: *si todos los valores de un grupo se tratan
igual, basta probar un representante*. Pero esa idea tiene un supuesto escondido: **que uno acertó
al definir el grupo**. Si el código tratara distinto al 17 y al 0 aunque ambos sean "menores de
edad", el representante elegido a mano nunca lo revelaría.

Las pruebas basadas en propiedades eliminan ese supuesto: se declara la regla sobre **todo el
rango** y jqwik genera cientos de casos intentando refutarla.

---

## 1. Las 11 propiedades implementadas

Archivo: [`RegistryPropertiesTest.java`](https://github.com/EthianWhor/Taller---Pruebas-unitarias/blob/main/registraduria/src/test/java/edu/unisabana/tyvs/domain/service/RegistryPropertiesTest.java)

### 1.1 Propiedades de regla de negocio (7)

| Propiedad | Regla | Espacio que recorre |
|-----------|-------|---------------------|
| `todoDocumentoNoPositivoEsInvalido` | R2 | `id ∈ [-100000, 0]` × edad adulta × 3 géneros × nombres |
| `unaPersonaNoVivaSiempreEsRechazada` | R3 | todo `id` positivo × toda edad `0..120` × 3 géneros × nombres |
| `todaEdadNegativaEsInvalida` | R4 | `edad ∈ [-1000, -1]` |
| `todaEdadMayorA120EsInvalida` | R4 | `edad ∈ [121, 10000]` |
| `todoMenorDeEdadEsRechazado` | R5 | `edad ∈ [0, 17]` — la clase completa |
| `todoAdultoValidoSeRegistra` | R7 | `edad ∈ [18, 120]` — la clase completa |
| `elSegundoRegistroDelMismoDocumentoSiempreEsDuplicado` | R6 | todo `id` y edad válidos, dos veces sobre el mismo `Registry` |

### 1.2 Propiedades estructurales (4)

| Propiedad | Tipo | Qué garantiza |
|-----------|------|---------------|
| `elResultadoNoDependeDeLaInstancia` | **Determinismo** | La misma entrada produce el mismo resultado en dos `Registry` recién creados. Se rompe en cuanto alguien convierte `registeredIds` en `static`. |
| `nuncaDevuelveNullNiLanzaExcepcion` | **Totalidad** | Ninguna entrada —incluidos `Integer.MIN_VALUE` e `Integer.MAX_VALUE`— produce excepción ni `null`. |
| `elResultadoSiempreEsUnaClaseDeEquivalenciaDeclarada` | **Invariante de partición** | Ninguna combinación cae en un hueco no contemplado del enum. |
| `elPrimerRegistroCoincideConLaEspecificacion` | **Oráculo de especificación** | El resultado coincide con la tabla R1–R7 para todo el espacio de entradas. Fija el **orden** de las reglas de forma exhaustiva. |

jqwik genera **1000 combinaciones por propiedad** por defecto: 11 propiedades ≈ **11 000 casos**
adicionales a las pruebas por ejemplo, ejecutados en cada `mvn test`.

---

## 2. La propiedad que más aportó: el oráculo de especificación

```java
@Property
void elPrimerRegistroCoincideConLaEspecificacion(
        @ForAll("nombres") String nombre,
        @ForAll @IntRange(min = -50, max = 50) int id,
        @ForAll @IntRange(min = -50, max = 200) int edad,
        @ForAll("generos") Gender genero,
        @ForAll boolean viva) {

    Person p = new Person(nombre, id, edad, genero, viva);

    RegisterResult esperado = segunLaEspecificacion(id, edad, viva);

    assertEquals(esperado, new Registry().registerVoter(p));
}

/** Traduccion literal de la tabla de reglas de negocio del README. */
private RegisterResult segunLaEspecificacion(int id, int edad, boolean viva) {
    if (id <= 0)                 return RegisterResult.INVALID;
    if (!viva)                   return RegisterResult.DEAD;
    if (edad < 0 || edad > 120)  return RegisterResult.INVALID_AGE;
    if (edad < 18)               return RegisterResult.UNDERAGE;
    return RegisterResult.VALID;
}
```

Los rangos son **deliberadamente estrechos** (`id ∈ [-50, 50]`, `edad ∈ [-50, 200]`): concentran la
generación alrededor de todas las fronteras a la vez, de modo que las combinaciones de reglas
incumplidas simultáneamente aparecen con frecuencia alta. Con `id ∈ [-100000, 100000]` casi ningún
caso caería cerca del borde y la propiedad, aun siendo correcta, casi nunca ejercitaría lo
interesante.

> ⚠️ **La trampa de esta técnica.** El oráculo debe derivarse de la **especificación**, no copiarse
> de la implementación. Si se copia, la propiedad solo confirma que el código es igual a sí mismo, y
> pasa incluso cuando ambos están mal. Aquí `segunLaEspecificacion` se transcribió de la tabla R1–R7
> del README, y su valor real es que **fija el orden de evaluación para todo el espacio de
> entradas** en vez de para los cuatro ejemplos de `RegistryTest.OrdenDeEvaluacion`.

---

## 3. El *shrinking* en acción

Esta es la parte que justifica la técnica. Se hizo el experimento comentando la guarda R5 en
`Registry` y ejecutando solo la propiedad afectada:

```sh
mvn test -Dtest=RegistryPropertiesTest#todoMenorDeEdadEsRechazado
```

<!-- INICIO EVIDENCIA JQWIK -->
```text
timestamp = 2026-09-06T21:22:33.504554300, RegistryPropertiesTest:todoMenorDeEdadEsRechazado =
  org.opentest4j.AssertionFailedError:
    expected: <UNDERAGE> but was: <VALID>

                              |-----------------------jqwik-----------------------
tries = 1                     | # of calls to property
checks = 1                    | # of not rejected calls
generation = RANDOMIZED       | parameters are randomly generated
after-failure = SAMPLE_FIRST  | try previously failed sample, then previous seed
when-fixed-seed = ALLOW       | fixing the random seed is allowed
edge-cases#mode = MIXIN       | edge cases are mixed in
edge-cases#total = 200        | # of all combined edge cases
edge-cases#tried = 0          | # of edge cases tried in current run
seed = -8498873301511335896   | random seed to reproduce generated values

Shrunk Sample (3 steps)
-----------------------
  arg0: ""
  arg1: 1
  arg2: 0
  arg3: MALE

Original Sample
---------------
  arg0: "ND"
  arg1: 10248
  arg2: 7
  arg3: MALE

  Original Error
  --------------
  org.opentest4j.AssertionFailedError:
    expected: <UNDERAGE> but was: <VALID>
```
<!-- FIN EVIDENCIA JQWIK -->

![Contraejemplo reducido por jqwik](https://github.com/EthianWhor/Taller---Pruebas-unitarias/raw/main/entregables/evidencias/capturas/07-jqwik-shrinking.png)

Los parámetros son, en orden: `nombre`, `id`, `edad`, `genero`.

| | Muestra original | Muestra reducida (3 pasos) |
|---|---|---|
| `nombre` | `"ND"` | `""` |
| `id` | `10248` | `1` |
| `edad` | `7` | `0` |
| `genero` | `MALE` | `MALE` |

`tries = 1`: el primer caso generado ya rompió la propiedad. Eso es esperable —con la guarda R5
comentada, **cualquier** edad del rango `0..17` falla—, y es justamente lo que hace tan visible el
valor del *shrinking*: jqwik no se conformó con ese primer contraejemplo, sino que invirtió 3 pasos
más en reducirlo antes de reportarlo.

**Lectura del resultado:**

| | Muestra original (aleatoria) | Muestra reducida (*shrunk*) |
|---|---|---|
| Utilidad | Es *un* caso que falla | Es el caso **más simple** que falla |
| Diagnóstico | Hay que descartar a mano si el nombre, el género o el id tienen algo que ver | Todo lo irrelevante quedó en su valor mínimo: lo que queda **es** la causa |
| Reproducción | Difícil de recordar y de escribir a mano | Se copia directo a una prueba por ejemplo |

Por qué la versión mínima es más útil: la muestra original mezcla la causa del fallo con ruido —un
nombre aleatorio, un id de cinco cifras, un género cualquiera—. Con ella, lo primero que uno hace
es probar variaciones para descubrir **cuál** de los cuatro parámetros importa. El
*shrinking* hace ese trabajo automáticamente: reduce cada parámetro a su valor más simple mientras
el fallo persista, así que todo lo que sobrevive en la muestra reducida es, por construcción,
**necesario** para reproducir el defecto. En este caso deja claro de un vistazo que el nombre, el
género y el documento son irrelevantes y que lo único que importa es que la edad esté por debajo de
18.

Además, jqwik guarda el contraejemplo en `.jqwik-database` y lo vuelve a probar **primero** en la
siguiente ejecución, de modo que la corrección se verifica contra el caso que falló antes de
gastar tiempo generando otros mil.

---

## 4. Qué encontraron las propiedades que los ejemplos no habrían encontrado

1. **`nuncaDevuelveNullNiLanzaExcepcion`** generó `Integer.MIN_VALUE` e `Integer.MAX_VALUE` como
   edad y documento. Ninguna prueba por ejemplo del taller los habría elegido, y son justo los
   valores donde aparecen los desbordamientos si algún día la validación de edad se escribe como una
   resta (`edad - 18 < 0`, que desborda con `Integer.MIN_VALUE`).
2. **`elResultadoNoDependeDeLaInstancia`** es la red de seguridad ante la "optimización" más
   tentadora de este diseño: hacer `static` el `Set` de documentos. La propiedad falla de inmediato;
   ninguna prueba por ejemplo que use `@BeforeEach` lo notaría, porque cada una empieza limpia.
3. **`elPrimerRegistroCoincideConLaEspecificacion`** cubre exhaustivamente las combinaciones de
   reglas incumplidas a la vez. Enumerarlas a mano serían 2⁵ casos; aquí salen gratis.

---

## 5. Cuándo NO usar property-based

Las propiedades no reemplazan a las pruebas por ejemplo: las complementan.

| | Ejemplo | Propiedad |
|---|---|---|
| Se lee como | Especificación concreta | Regla general |
| Documenta | *Por qué* ese caso importa al negocio | *Qué* se cumple siempre |
| Falla mostrando | El caso que usted escribió | El caso mínimo que la rompe |

Un caso de negocio importante merece **ambas**. `shouldRejectUnderageAt17` explica por qué 17
importa (es el borde legal); `todoMenorDeEdadEsRechazado` garantiza que ningún otro valor del rango
se comporta distinto. Quitar la primera dejaría la suite correcta pero ilegible como especificación;
quitar la segunda la dejaría legible pero confiada en un solo punto del rango.
