# Patrón AAA (Arrange – Act – Assert)

Todas las pruebas por ejemplo de la entrega están escritas con la estructura **Arrange – Act –
Assert**, con las tres fases separadas y rotuladas con un comentario.

---

## 1. El ejemplo canónico

```java
@Test
@DisplayName("R5: una persona de 17 anios se rechaza con UNDERAGE (valor limite)")
void shouldRejectUnderageAt17() {
    // Arrange: preparar los datos
    Person person = new Person("Sofia", 105, 17, Gender.FEMALE, true);

    // Act: ejecutar la accion que queremos probar
    RegisterResult result = registry.registerVoter(person);

    // Assert: verificar el resultado esperado
    assertEquals(RegisterResult.UNDERAGE, result);
}
```

| Fase | Qué hace aquí |
|------|---------------|
| **Arrange** | Construye la persona de 17 años. El `Registry` lo prepara el `@BeforeEach`, porque es común a todas las pruebas. |
| **Act** | Una sola llamada: `registerVoter`. Es la acción bajo prueba y no comparte línea con nada más. |
| **Assert** | Una afirmación sobre el resultado observado. |

---

## 2. Pautas adoptadas en la entrega

### 2.1 Un solo `Act` por prueba

Si una prueba necesita ejecutar dos veces la acción, esa segunda llamada **no** es el `Act`: es
parte del `Arrange`. El caso de duplicados lo hace explícito:

```java
@Test
void shouldRejectDuplicatedId() {
    // Arrange: el primer registro es CONTEXTO, no la acción bajo prueba
    Person first  = new Person("Carlos", 200, 30, Gender.MALE, true);
    Person second = new Person("Carla",  200, 25, Gender.FEMALE, true);
    registry.registerVoter(first);

    // Act: lo que realmente estamos probando es el SEGUNDO registro
    RegisterResult result = registry.registerVoter(second);

    // Assert
    assertEquals(RegisterResult.DUPLICATED, result);
}
```

Esta distinción no es burocrática: deja claro que el fallo, si ocurre, está en el segundo registro.
Si ambas llamadas estuvieran en el bloque `Act`, un fallo del primero se leería como un fallo de la
regla de duplicados.

### 2.2 El `@BeforeEach` es parte del *Arrange* compartido

```java
@BeforeEach
void setUp() {
    registry = new Registry();
}
```

Extraer `new Registry()` empezó como una limpieza de duplicación, pero se volvió **obligatorio** al
implementar R6: `Registry` guarda los documentos ya registrados, así que compartir la instancia
haría que una prueba contaminara a la siguiente y que el resultado dependiera del orden de
ejecución. Ver [Historia TDD, iteración 6](01-Historia-TDD).

Lo que **no** se puso en el `@BeforeEach` son los objetos `Person`: son distintos en cada prueba y
llevarlos a campos compartidos escondería el dato que da sentido al caso.

### 2.3 El nombre del método dice el comportamiento, no la implementación

Convención usada: `should<Resultado>When<Condición>()`.

| Bien | Mal |
|------|-----|
| `shouldRejectUnderageAt17` | `testRegisterVoter2` |
| `shouldRejectWhenIdIsZero` | `testId` |
| `shouldNotReserveIdWhenPreviousAttemptWasRejected` | `testDuplicateBug` |

El `@DisplayName` complementa el nombre técnico con la regla de negocio (`"R5: ..."`), de modo que
el informe de Surefire y el reporte del IDE se leen como una especificación.

### 2.4 Cada prueba verifica **una** regla

La única excepción son las pruebas de `PersonTest`, donde varios `assertEquals` verifican el mismo
comportamiento (un objeto de datos conserva lo que recibió) sobre atributos distintos. Partirla en
cinco pruebas de una línea no aportaría información de diagnóstico adicional.

### 2.5 Sin lógica en las pruebas

Ninguna prueba contiene `if`, bucles ni cálculos: los valores esperados están escritos literalmente
(`UNDERAGE`, `17`, `120`). Una prueba que **calcula** el valor esperado tiende a repetir el error de
la implementación y a pasar por las razones equivocadas. La única excepción controlada es el oráculo
de la propiedad `elPrimerRegistroCoincideConLaEspecificacion`, y allí el oráculo se derivó de la
**tabla de reglas del README**, no del código de `Registry` (ver
[Pruebas basadas en propiedades](05-Pruebas-Basadas-en-Propiedades)).

### 2.6 Casos límite agrupados con `@Nested`

Las cuatro pruebas que fijan el orden de evaluación viven en una clase anidada:

```java
@Nested
@DisplayName("Orden de evaluacion: la primera regla que falla decide el resultado")
class OrdenDeEvaluacion { ... }
```

Siguen siendo AAA; el `@Nested` solo agrupa un tema transversal que no pertenece a ninguna regla en
particular sino a la relación **entre** reglas.

---

## 3. Por qué AAA importa aquí

- **Diagnóstico rápido.** Cuando `shouldNotReserveIdWhenPreviousAttemptWasRejected` se puso en rojo,
  el bloque `Arrange` decía exactamente en qué estado estaba el `Registry`. El defecto se localizó
  sin depurar.
- **Las pruebas se leen como documentación.** `RegistryTest` es hoy la especificación ejecutable de
  las siete reglas; el README es la versión en prosa.
- **Frena la tentación de "probar de paso".** Con las tres fases visibles, agregar un `assert` sobre
  otra cosa se ve claramente fuera de lugar, y eso mantiene una razón de fallo por prueba.
