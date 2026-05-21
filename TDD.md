# Historia TDD — Red → Green → Refactor

El desarrollo del servicio `Registry` se realizó en tres ciclos iterativos de TDD. Cada ciclo comenzó con una prueba que fallaba (**Rojo**), seguida de la implementación mínima para hacerla pasar (**Verde**), y finalmente una mejora del código sin romper las pruebas existentes (**Refactor**).

---

## Ciclo 1 — Registro de persona válida

### Rojo: prueba que falla

Se escribe la prueba antes de tener cualquier implementación. La clase `Registry` aún no existe, por lo que la prueba no compila.

```java
@Test
public void shouldReturnValidWhenPersonIsAliveAndAdult() {
    // Arrange
    Person person = new Person("Juan Perez", "123456789", 30, Gender.MALE, true);

    // Act
    RegisterResult result = registry.register(person);

    // Assert
    assertEquals(RegisterResult.VALID, result);
}
```

**Error en esta etapa:** `cannot find symbol: class Registry` — la clase no existe todavía.

### Verde: implementación mínima

Se crea `Registry` con la implementación más simple posible para que la prueba pase:

```java
public class Registry {
    public RegisterResult register(Person person) {
        return RegisterResult.VALID;
    }
}
```

La prueba pasa. El código es incompleto, pero el ciclo Verde se cumple.

### Refactor

No se refactoriza en este punto — el código es tan pequeño que no hay nada que mejorar aún. El siguiente ciclo añadirá complejidad real.

---

## Ciclo 2 — Rechazo de persona fallecida

### Rojo: prueba que falla

Con la implementación actual (siempre retorna `VALID`), esta prueba falla:

```java
@Test
public void shouldReturnDeadWhenPersonIsNotAlive() {
    // Arrange
    Person person = new Person("Maria Lopez", "987654321", 45, Gender.FEMALE, false);

    // Act
    RegisterResult result = registry.register(person);

    // Assert
    assertEquals(RegisterResult.DEAD, result);
}
```

**Error en esta etapa:** `expected: <DEAD> but was: <VALID>`

### Verde: implementación mínima

Se añade la condición para personas fallecidas:

```java
public RegisterResult register(Person person) {
    if (!person.isAlive()) {
        return RegisterResult.DEAD;
    }
    return RegisterResult.VALID;
}
```

Ambas pruebas pasan.

### Refactor

Se mantiene el código limpio y sin duplicación. Las condiciones son simples y no requieren extracción aún.

---

## Ciclo 3 — Validación de entrada nula

### Rojo: prueba que falla

La implementación actual lanza `NullPointerException` cuando se pasa `null`, porque intenta llamar `person.isAlive()` sin verificar antes:

```java
@Test
public void shouldReturnInvalidWhenPersonIsNull() {
    // Arrange
    Person person = null;

    // Act
    RegisterResult result = registry.register(person);

    // Assert
    assertEquals(RegisterResult.INVALID, result);
}
```

**Error en esta etapa:** `NullPointerException` en `Registry.register()` — defecto DEF-001 registrado en `defectos.md`.

### Verde: implementación mínima

Se añade la validación de nulo como primera instrucción del método:

```java
public RegisterResult register(Person person) {
    if (person == null) {
        return RegisterResult.INVALID;
    }
    if (!person.isAlive()) {
        return RegisterResult.DEAD;
    }
    return RegisterResult.VALID;
}
```

Las tres pruebas pasan.

### Refactor — implementación completa

Con las tres pruebas base en verde, se completa la lógica de negocio añadiendo las reglas de edad y duplicados, extrayendo las constantes `MIN_AGE` y `MAX_AGE`:

```java
public class Registry {

    private static final int MIN_AGE = 18;
    private static final int MAX_AGE = 120;

    private final Set<String> registeredIds = new HashSet<>();

    public RegisterResult register(Person person) {
        if (person == null) {
            return RegisterResult.INVALID;
        }
        if (!person.isAlive()) {
            return RegisterResult.DEAD;
        }
        if (person.getAge() < 0 || person.getAge() > MAX_AGE) {
            return RegisterResult.INVALID;
        }
        if (person.getAge() < MIN_AGE) {
            return RegisterResult.UNDERAGE;
        }
        if (registeredIds.contains(person.getId())) {
            return RegisterResult.DUPLICATED;
        }
        registeredIds.add(person.getId());
        return RegisterResult.VALID;
    }
}
```

Las 11 pruebas pasan tras el refactor — el ciclo TDD se completa exitosamente.

---

## Resumen de ciclos

| Ciclo | Prueba (Rojo) | Cambio (Verde) | Resultado |
|-------|--------------|----------------|-----------|
| 1 | `shouldReturnValidWhenPersonIsAliveAndAdult` | Crear clase `Registry` con retorno `VALID` | Compila y pasa |
| 2 | `shouldReturnDeadWhenPersonIsNotAlive` | Añadir validación `!alive` | 2 pruebas en verde |
| 3 | `shouldReturnInvalidWhenPersonIsNull` | Añadir guarda `null` + refactor completo | 11 pruebas en verde |
