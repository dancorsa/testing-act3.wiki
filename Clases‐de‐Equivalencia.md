# Clases de Equivalencia y Valores Límite

## ¿Qué es una clase de equivalencia?

Una **clase de equivalencia** es un conjunto de valores de entrada que el sistema trata de la misma manera — si una prueba con un valor representativo de la clase funciona correctamente, se asume que todos los demás valores de esa clase también lo harán. Esto reduce el número de pruebas necesarias sin sacrificar cobertura lógica.

Los **valores límite** son los valores en los bordes de cada clase, donde el comportamiento tiene más probabilidad de fallar. Se prueban explícitamente los extremos de cada rango.

---

## Partición de clases para el servicio `Registry`

El método `register(Person person)` recibe un objeto `Person` con cinco atributos: `name`, `id`, `age`, `gender` y `alive`. Las clases de equivalencia se derivan de las reglas de negocio aplicadas sobre `age` y `alive`.

### Variable: `person` (referencia)

| # | Clase | Descripción | Valor representativo | Resultado esperado |
|---|-------|-------------|---------------------|--------------------|
| CE-01 | Referencia nula | La persona es `null` | `null` | `INVALID` |
| CE-02 | Referencia válida | La persona existe | Objeto `Person` construido | continúa validación |

### Variable: `alive` (estado vital)

| # | Clase | Descripción | Valor representativo | Resultado esperado |
|---|-------|-------------|---------------------|--------------------|
| CE-03 | Persona fallecida | `alive == false` | `alive = false` | `DEAD` |
| CE-04 | Persona viva | `alive == true` | `alive = true` | continúa validación |

### Variable: `age` (edad)

| # | Clase | Rango | Valores límite probados | Resultado esperado |
|---|-------|-------|------------------------|--------------------|
| CE-05 | Edad negativa (inválida) | `age < 0` | `-1` | `INVALID` |
| CE-06 | Menor de edad | `0 ≤ age ≤ 17` | `0`, `17` | `UNDERAGE` |
| CE-07 | Adulto válido | `18 ≤ age ≤ 120` | `18`, `30`, `120` | `VALID` |
| CE-08 | Edad excesiva (inválida) | `age > 120` | `121` | `INVALID` |

### Variable: `id` (documento de identidad)

| # | Clase | Descripción | Valor representativo | Resultado esperado |
|---|-------|-------------|---------------------|--------------------|
| CE-09 | ID nuevo | No registrado previamente | `"300000001"` | `VALID` |
| CE-10 | ID duplicado | Ya registrado en el sistema | `"300000001"` (repetido) | `DUPLICATED` |

---

## Matriz completa de pruebas

| CE | Método de prueba | Entrada | Resultado esperado | Resultado obtenido |
|----|-----------------|---------|-------------------|--------------------|
| CE-01 | `shouldReturnInvalidWhenPersonIsNull` | `null` | `INVALID` | `INVALID` ✅ |
| CE-03 | `shouldReturnDeadWhenPersonIsNotAlive` | `alive=false, age=45` | `DEAD` | `DEAD` ✅ |
| CE-05 | `shouldReturnInvalidWhenAgeIsNegative` | `age=-1` | `INVALID` | `INVALID` ✅ |
| CE-06a | `shouldReturnUnderageWhenAgeIsZero` | `age=0` | `UNDERAGE` | `UNDERAGE` ✅ |
| CE-06b | `shouldReturnUnderageAt17` | `age=17` | `UNDERAGE` | `UNDERAGE` ✅ |
| CE-07a | `shouldReturnValidAtMinimumAge18` | `age=18` | `VALID` | `VALID` ✅ |
| CE-07b | `shouldReturnValidWhenPersonIsAliveAndAdult` | `age=30` | `VALID` | `VALID` ✅ |
| CE-07c | `shouldReturnValidAtMaximumAge120` | `age=120` | `VALID` | `VALID` ✅ |
| CE-08 | `shouldReturnInvalidWhenAgeExceeds120` | `age=121` | `INVALID` | `INVALID` ✅ |
| CE-09 | `shouldAllowTwoDifferentPersonsToRegister` | IDs distintos | `VALID` + `VALID` | `VALID` + `VALID` ✅ |
| CE-10 | `shouldReturnDuplicatedWhenIdAlreadyRegistered` | ID repetido | `DUPLICATED` | `DUPLICATED` ✅ |

---

## Justificación de los valores límite elegidos

| Límite | Valor | Justificación |
|--------|-------|---------------|
| Edad mínima válida | 18 | Es la edad legal de votación; un año menos ya es UNDERAGE |
| Límite superior menor | 17 | El último valor de la clase "menor de edad" |
| Edad máxima válida | 120 | Límite superior del rango permitido |
| Primer valor inválido superior | 121 | Un año más que el máximo — cruza la frontera hacia INVALID |
| Edad cero | 0 | Caso extremo de menor; verifica que no se confunda con nulo |
| Edad negativa | -1 | Valor imposible biológicamente; clase separada de "menor" |
