# Reflexión final

---

## 1. ¿Qué escenarios **no** se cubrieron y por qué?

### 1.1 Validación del nombre

`Person` acepta `name = null` o `""` y `Registry` lo inscribe sin objeción. Un sistema real no puede
emitir un certificado electoral a nombre de nadie.

**Por qué no se cubrió:** ninguna de las reglas R1–R7 menciona el nombre. Implementarlo habría sido
inventar un requisito, y en TDD ninguna línea de producción se escribe sin una prueba que la exija,
ni ninguna prueba se escribe sin una regla que la justifique. Además, la decisión no es técnica sino
de negocio: ¿se devuelve `INVALID` o se agrega una constante nueva al enum? Eso lo define el dueño
del producto. Queda registrado como [Defecto D09](https://github.com/EthianWhor/Taller---Pruebas-unitarias/blob/main/defectos.md) en estado **Abierto**, que es la
forma honesta de dejar un hueco conocido.

### 1.2 Concurrencia

`registeredIds` es un `HashSet` sin sincronización. Si dos hilos llamaran a `registerVoter` con el
mismo documento simultáneamente, ambos podrían obtener `VALID` — una condición de carrera que
habilita exactamente el doble voto que R6 pretende impedir.

**Por qué no se cubrió:** el dominio del taller es de un solo hilo y las pruebas unitarias no son la
herramienta adecuada para verificar esto (una prueba de concurrencia es no determinista por
naturaleza y produce *flaky tests*). En un sistema real, la unicidad del documento no se resolvería
en memoria sino con una **restricción única en la base de datos**, que es el único punto donde la
garantía es atómica de verdad. Vale la pena señalar que la propiedad
`elResultadoNoDependeDeLaInstancia` sí protege contra el error relacionado y mucho más probable:
convertir el `Set` en `static`.

### 1.3 Persistencia y el ciclo de vida real

`Registry` olvida todo al terminar el proceso. En producción la lista de inscritos vive en una base
de datos, y "duplicado" significa "ya existe una fila con ese documento", no "ya lo vi en este
objeto".

**Por qué no se cubrió:** es infraestructura, y la Arquitectura Limpia la mantiene deliberadamente
fuera del dominio. La forma correcta de incorporarla se discute en §3.

### 1.4 Desbordamiento aritmético

No hay una prueba por ejemplo con `Integer.MAX_VALUE`. **Sí está cubierto**, pero por otra vía: la
propiedad `nuncaDevuelveNullNiLanzaExcepcion` genera el rango completo de `int`, extremos incluidos.
Es un buen ejemplo de división del trabajo: los ejemplos documentan los casos que le importan al
negocio, las propiedades barren los que solo le importan a la máquina.

---

## 2. ¿Qué defectos reales detectaron los tests?

Nueve defectos documentados en [`defectos.md`](https://github.com/EthianWhor/Taller---Pruebas-unitarias/blob/main/defectos.md), en tres categorías muy distintas:

**Los esperados (D01–D05).** Las cuatro reglas sin implementar más el registro duplicado. Salieron
exactamente donde se esperaba, porque cada uno fue la fase *Rojo* de un ciclo TDD. Su valor no está
en el hallazgo sino en el **orden**: se detectaron antes de escribir la corrección, que es lo que
distingue a TDD de escribir pruebas al final.

**El que introdujo la propia corrección (D06).** Al implementar R6, la primera versión hacía
`registeredIds.add()` **antes** de validar la edad. Consecuencia: quien intentaba inscribirse a los
15 años quedaba inhabilitado para siempre. No aparece en ninguna tabla del enunciado; salió de
preguntarse qué efectos secundarios tenía la nueva guarda. **Es el defecto más costoso de los
nueve** si hubiera llegado a producción, y el que ninguna lectura de la especificación habría
anticipado.

**Los que encontró la herramienta, no la persona (D07, D08).** PIT mostró que `Person.getName()` y
`Person.getGender()` podían devolver basura sin que ninguna prueba se enterara, pese a que JaCoCo los
reportaba como cubiertos. Y el oráculo de `elPrimerRegistroCoincideConLaEspecificacion` hizo visible
que el orden de evaluación —una decisión de diseño explícita del README— no estaba fijado por
ninguna prueba, de modo que cualquier reordenamiento durante un refactor habría pasado
desapercibido.

**El aprendizaje transversal:** los defectos D01–D05 los encontró *el proceso* (TDD); D06 lo encontró
*el pensamiento crítico* sobre efectos secundarios; D07 y D08 los encontraron *las herramientas*.
Ninguna de las tres fuentes sustituye a las otras dos.

---

## 3. ¿Cómo mejorar la clase `Registry` para facilitar su prueba?

`Registry` es hoy fácil de probar, y eso no es casualidad: no tiene dependencias, no toca I/O y su
única operación es una función de entrada a resultado. El diseño limpio es lo que permite que
`RegistryTest` no necesite ni un solo *mock*. Dicho eso, hay cuatro mejoras concretas:

### 3.1 Extraer la persistencia detrás de un puerto

El problema real de `Registry` no es que tenga estado, sino que **tiene el estado equivocado**: un
`HashSet` en memoria es un detalle de infraestructura viviendo dentro del dominio.

```java
public interface VoterRepository {          // el puerto vive en el dominio
    boolean exists(int id);
    void save(int id);
}

public class Registry {
    private final VoterRepository repository;

    public Registry(VoterRepository repository) {   // inyección por constructor
        this.repository = repository;
    }
}
```

Qué gana la prueba: hoy `shouldRejectDuplicatedId` tiene que **provocar** el estado registrando
primero a alguien. Con un repositorio inyectado, la prueba declara el estado directamente
(`repository.save(200)`), lo que separa el *Arrange* del *Act* de verdad y permite probar el caso
"documento duplicado" sin depender de que R7 funcione. Hoy, si `VALID` se rompiera, la prueba de
duplicados fallaría también — un fallo en cascada que apunta al lugar equivocado.

### 3.2 Inyectar los umbrales en lugar de fijarlos como constantes

`MIN_VOTING_AGE = 18` es una constante de compilación. La mayoría de edad es una decisión
legislativa que puede cambiar, y hay países donde es 16.

```java
public Registry(VoterRepository repository, int minVotingAge) { ... }
```

Qué gana la prueba: se podría verificar la **regla** ("se rechaza a quien esté por debajo del
umbral") independientemente del **valor** del umbral, que es lo que realmente se quiere garantizar.

### 3.3 Devolver el motivo junto con el dato, no solo el motivo

`RegisterResult` dice qué pasó pero no con quién. Un `RegistrationOutcome` que llevara el resultado y
el documento afectado permitiría afirmaciones más específicas y mensajes de error útiles para el
ciudadano. Es un cambio de mayor alcance y aquí habría sido sobre-ingeniería: el taller no lo pide.

### 3.4 Lo que **no** hay que cambiar

- **No convertir `registeredIds` en `static`.** Es la "optimización" más tentadora y rompe la
  independencia de las pruebas. La propiedad `elResultadoNoDependeDeLaInstancia` existe precisamente
  para que ese cambio falle de inmediato.
- **No agregar `logging` ni excepciones al dominio.** El retorno de un valor del enum es lo que hace
  que cada prueba se resuelva en un `assertEquals`.
- **No dividir `registerVoter` en siete métodos públicos** "para probarlos por separado". Serían
  pruebas de implementación, no de comportamiento, y quedarían acopladas a la estructura interna: el
  refactor de la iteración 6 (mover el `add()`) las habría roto todas sin que ninguna regla de
  negocio cambiara.

---

## 4. Sobre el valor del enfoque

Tres cosas quedaron claras al terminar:

1. **La cobertura no mide lo que uno cree.** Llegar a un porcentaje alto fue fácil; el *mutation
   score* mostró que parte de ese porcentaje era código ejecutado pero no verificado. La diferencia
   entre las dos cifras es la medida honesta de cuánto vale realmente una suite.

2. **El paso *Refactor* no es opcional.** El `@BeforeEach` de la iteración 2 se introdujo como
   limpieza estética y resultó ser la condición necesaria para que las pruebas siguieran siendo
   independientes cuando `Registry` adquirió estado, cuatro iteraciones después. Los refactores no
   se pagan solos en el momento; se pagan más adelante.

3. **Los ejemplos y las propiedades responden preguntas distintas.** `shouldRejectUnderageAt17`
   explica *por qué* 17 importa; `todoMenorDeEdadEsRechazado` garantiza que ningún otro valor del
   rango se comporta distinto. Quitar la primera deja la suite correcta pero ilegible como
   especificación; quitar la segunda la deja legible pero confiada en un solo punto del rango.
