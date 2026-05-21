# Escenarios BDD — Given, When, Then

## ¿Qué es BDD?

**BDD (Behavior-Driven Development)** es una práctica que expresa los casos de prueba en lenguaje cercano al negocio usando la estructura **Given–When–Then**:

- **Given** (Dado): el contexto o estado inicial del sistema antes de la acción.
- **When** (Cuando): la acción que el actor realiza sobre el sistema.
- **Then** (Entonces): el resultado o comportamiento observable esperado.

Esta estructura conecta directamente los requisitos de negocio con el código de prueba, haciendo que los tests sean legibles tanto por desarrolladores como por personas del negocio.

---

## Escenarios del sistema Registraduría

### Escenario 1 — Registro exitoso de votante válido

```
Given  una persona viva, de 30 años, con un ID no registrado
When   se intenta registrar en el sistema
Then   el resultado debe ser VALID
```

**Método:** `shouldReturnValidWhenPersonIsAliveAndAdult()`

---

### Escenario 2 — Rechazo por persona fallecida

```
Given  una persona con estado vital = fallecida (alive = false)
When   se intenta registrar en el sistema
Then   el resultado debe ser DEAD
```

**Método:** `shouldReturnDeadWhenPersonIsNotAlive()`

---

### Escenario 3 — Rechazo por entrada nula

```
Given  una referencia nula en lugar de un objeto Person
When   se intenta registrar en el sistema
Then   el resultado debe ser INVALID
```

**Método:** `shouldReturnInvalidWhenPersonIsNull()`

---

### Escenario 4 — Registro en el límite inferior de edad válida

```
Given  una persona viva con exactamente 18 años de edad
When   se intenta registrar en el sistema
Then   el resultado debe ser VALID
       (18 es el primer valor de la clase "adulto válido")
```

**Método:** `shouldReturnValidAtMinimumAge18()`

---

### Escenario 5 — Registro en el límite superior de edad válida

```
Given  una persona viva con exactamente 120 años de edad
When   se intenta registrar en el sistema
Then   el resultado debe ser VALID
       (120 es el último valor de la clase "adulto válido")
```

**Método:** `shouldReturnValidAtMaximumAge120()`

---

### Escenario 6 — Rechazo por menor de edad (límite superior de menores)

```
Given  una persona viva con exactamente 17 años de edad
When   se intenta registrar en el sistema
Then   el resultado debe ser UNDERAGE
       (17 es el límite superior de la clase "menor de edad")
```

**Método:** `shouldReturnUnderageAt17()`

---

### Escenario 7 — Rechazo por menor de edad (caso extremo: recién nacido)

```
Given  una persona viva con 0 años de edad
When   se intenta registrar en el sistema
Then   el resultado debe ser UNDERAGE
       (0 es el límite inferior de la clase "menor de edad")
```

**Método:** `shouldReturnUnderageWhenAgeIsZero()`

---

### Escenario 8 — Rechazo por edad que supera el máximo permitido

```
Given  una persona viva con 121 años de edad
When   se intenta registrar en el sistema
Then   el resultado debe ser INVALID
       (121 cruza la frontera superior del rango válido)
```

**Método:** `shouldReturnInvalidWhenAgeExceeds120()`

---

### Escenario 9 — Rechazo por edad negativa

```
Given  una persona viva con edad = -1
When   se intenta registrar en el sistema
Then   el resultado debe ser INVALID
       (edad negativa es biológicamente imposible — clase separada de "menor")
```

**Método:** `shouldReturnInvalidWhenAgeIsNegative()`

---

### Escenario 10 — Rechazo por registro duplicado

```
Given  una persona ya registrada exitosamente en el sistema
When   se intenta registrar nuevamente con el mismo número de documento
Then   el resultado debe ser DUPLICATED
```

**Método:** `shouldReturnDuplicatedWhenIdAlreadyRegistered()`

---

### Escenario 11 — Registro independiente de dos personas distintas

```
Given  dos personas vivas, adultas, con documentos de identidad diferentes
When   se registran en secuencia
Then   ambas deben retornar VALID
       (el sistema no confunde IDs de personas distintas)
```

**Método:** `shouldAllowTwoDifferentPersonsToRegister()`

---

## Trazabilidad: escenario → clase de equivalencia → método

| Escenario | Clase de Equivalencia | Método de prueba |
|-----------|----------------------|-----------------|
| Esc. 1 | CE-07b (adulto válido, representativo) | `shouldReturnValidWhenPersonIsAliveAndAdult` |
| Esc. 2 | CE-03 (persona fallecida) | `shouldReturnDeadWhenPersonIsNotAlive` |
| Esc. 3 | CE-01 (referencia nula) | `shouldReturnInvalidWhenPersonIsNull` |
| Esc. 4 | CE-07a (límite inferior: 18) | `shouldReturnValidAtMinimumAge18` |
| Esc. 5 | CE-07c (límite superior: 120) | `shouldReturnValidAtMaximumAge120` |
| Esc. 6 | CE-06b (límite superior menor: 17) | `shouldReturnUnderageAt17` |
| Esc. 7 | CE-06a (límite inferior menor: 0) | `shouldReturnUnderageWhenAgeIsZero` |
| Esc. 8 | CE-08 (edad excesiva: 121) | `shouldReturnInvalidWhenAgeExceeds120` |
| Esc. 9 | CE-05 (edad negativa: -1) | `shouldReturnInvalidWhenAgeIsNegative` |
| Esc. 10 | CE-10 (ID duplicado) | `shouldReturnDuplicatedWhenIdAlreadyRegistered` |
| Esc. 11 | CE-09 (IDs distintos) | `shouldAllowTwoDifferentPersonsToRegister` |
