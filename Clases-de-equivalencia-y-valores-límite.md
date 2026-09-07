# Clases de equivalencia y valores límite

El espacio de entradas de `registerVoter(Person)` es, en teoría, enorme: `int × int × Gender ×
boolean × String`, más el caso `null`. Son del orden de 10¹⁹ combinaciones. La partición en clases
de equivalencia lo reduce a **15 clases** y 24 casos representativos, sin perder poder de detección, bajo el
supuesto de que el sistema trata igual a todos los valores de una misma clase.

> Ese supuesto —*que uno acertó al definir el grupo*— es exactamente lo que las
> [pruebas basadas en propiedades](05-Pruebas-Basadas-en-Propiedades) verifican después,
> recorriendo la clase entera en vez de un representante.

---

## 1. Partición por atributo

### 1.1 Nulidad de la persona

| Clase | Condición | Resultado | Representante |
|-------|-----------|-----------|---------------|
| Nula | `person == null` | `INVALID` | `null` |
| No nula | `person != null` | continúa | cualquiera |

### 1.2 Documento (`id`)

| Clase | Condición | Resultado | Representantes | Justificación del borde |
|-------|-----------|-----------|----------------|-------------------------|
| Inválida | `id ≤ 0` | `INVALID` | **`0`**, `-5` | `0` es el borde exacto. Es donde se distingue `id < 0` (incorrecto) de `id <= 0` (correcto): un `-5` pasaría con ambas implementaciones. |
| Válida | `id > 0` | continúa | **`1`** | Primer valor aceptado. Sin esta prueba, una guarda `id <= 1` seguiría en verde. |
| Duplicada | `id` ya registrado | `DUPLICATED` | `200` repetido | Ver §1.5. |

### 1.3 Estado de vida (`alive`)

`boolean` solo tiene dos valores, así que **la partición es exhaustiva**: no hay muestreo, se prueban ambos.

| Clase | Resultado | Representante |
|-------|-----------|---------------|
| `alive = false` | `DEAD` | `false` |
| `alive = true` | continúa | `true` |

### 1.4 Edad

Es el atributo con más clases y por eso el que concentra más pruebas.

```text
        INVALID_AGE          UNDERAGE                VALID              INVALID_AGE
   ┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄|┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄|┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄|┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄
   ... -2  -1            0    ...    17   18   ...   120        121   122 ...
        ▲    ▲           ▲            ▲    ▲          ▲           ▲
      (clase) borde    borde        borde borde     borde       borde
```

| Clase | Condición | Resultado | Representantes | Justificación del borde |
|-------|-----------|-----------|----------------|-------------------------|
| Imposible inferior | `edad < 0` | `INVALID_AGE` | **`-1`** | Primer valor imposible. Distingue `< 0` de `<= 0`, y detecta el error de ubicar la guarda de edad **después** de la de minoría (un `-1` caería en `< 18` y devolvería `UNDERAGE`). |
| Menor | `0 ≤ edad < 18` | `UNDERAGE` | **`0`**, **`17`** | `0` es el borde inferior de la clase (frontera con `INVALID_AGE`); `17` el superior (frontera con `VALID`). |
| Adulta válida | `18 ≤ edad ≤ 120` | `VALID` | **`18`**, **`120`**, `30` | `18` es el primer valor aceptado (distingue `< 18` de `<= 18`); `120` el último (distingue `> 120` de `>= 120`). |
| Imposible superior | `edad > 120` | `INVALID_AGE` | **`121`** | Primer valor rechazado por el borde superior. |

**Los bordes se prueban por parejas.** Cada frontera tiene una prueba *a cada lado*: `17`/`18` y
`120`/`121`. Probar solo el lado que rechaza permite que una corrección exagerada (rechazar también
al 18 o al 120) pase inadvertida. Es el error de *off-by-one* más común y la razón de que 6 de las
24 pruebas por ejemplo sean valores límite de edad.

### 1.5 Unicidad del documento

Esta clase es distinta de todas las anteriores: **no depende del valor de un atributo sino del
historial del `Registry`**.

| Clase | Condición | Resultado | Representante |
|-------|-----------|-----------|---------------|
| Primera inscripción | `id` no registrado | continúa a `VALID` | `id = 200`, 1ª vez |
| Duplicada | `id` ya registrado con éxito | `DUPLICATED` | `id = 200`, 2ª vez |
| Rechazada previamente | `id` intentado pero **no** inscrito | `VALID` | `id = 203` a los 15 y luego a los 18 |

La tercera fila no aparece en el enunciado del taller: surgió al preguntarse si un intento fallido
consume el documento. Es el [Defecto D06](https://github.com/EthianWhor/Taller---Pruebas-unitarias/blob/main/defectos.md), y es un buen ejemplo de que la partición
de un atributo con estado tiene más clases de las que se ven a simple vista.

### 1.6 Género y nombre

| Atributo | Clases | Tratamiento |
|----------|--------|-------------|
| `gender` | `MALE`, `FEMALE`, `UNIDENTIFIED` | **Una sola clase de equivalencia**: ninguna regla lo consulta. Se cubre por muestreo dentro de las propiedades jqwik, que generan los tres valores. |
| `name` | cualquier cadena, incluidas `""` y `null` | Igual: ninguna regla lo consulta. Ver [Defecto D09](https://github.com/EthianWhor/Taller---Pruebas-unitarias/blob/main/defectos.md), dejado abierto a propósito. |

Declararlos explícitamente como clase única es parte del análisis: dice que **se consideraron** y
por qué no multiplican los casos. Si mañana aparece una regla sobre el nombre, esta tabla es donde
se ve que la partición cambió.

---

## 2. Interacción entre clases: el orden de evaluación

Una entrada puede pertenecer a varias clases inválidas a la vez. Como las reglas se evalúan
R1 → R7 y la primera que falla decide, la partición **no es un producto cartesiano**: está ordenada.

| Entrada | Clases que viola | Resultado | Prueba |
|---------|------------------|-----------|--------|
| `id=0`, `alive=false` | R2 y R3 | `INVALID` | `shouldPreferInvalidOverDeadWhenIdIsAlsoInvalid` |
| `edad=15`, `alive=false` | R3 y R5 | `DEAD` | `shouldPreferDeadOverUnderage` |
| `edad=500`, `alive=false` | R3 y R4 | `DEAD` | `shouldPreferDeadOverInvalidAge` |
| `edad=130`, `id` duplicado | R4 y R6 | `INVALID_AGE` | `shouldPreferInvalidAgeOverDuplicated` |

Sin estas cuatro pruebas, cualquier reordenamiento de las guardas durante un refactor pasaría
inadvertido ([Defecto D08](https://github.com/EthianWhor/Taller---Pruebas-unitarias/blob/main/defectos.md)).

---

## 3. Cuenta final

| Atributo | Clases | Valores límite probados |
|----------|--------|-------------------------|
| Nulidad | 2 | — |
| Documento | 3 | `0`, `1` |
| Estado de vida | 2 | exhaustivo |
| Edad | 4 | `-1`, `0`, `17`, `18`, `120`, `121` |
| Unicidad | 3 | — |
| Género / nombre | 1 cada uno | — |

**Total: 15 clases de equivalencia** cubiertas por 24 pruebas por ejemplo (el exceso corresponde a
los bordes por pareja y a las cuatro pruebas de orden). El taller pedía al menos 5.

La tabla completa entrada → resultado esperado → prueba que lo cubre está en
[Matriz de pruebas](07-Matriz-de-Pruebas).
