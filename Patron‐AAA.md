# Patrón AAA — Arrange, Act, Assert

## ¿Qué es el patrón AAA?

El patrón **AAA (Arrange–Act–Assert)** es una convención para estructurar pruebas unitarias en tres fases claramente separadas. Su objetivo es que cualquier persona que lea la prueba entienda inmediatamente qué se está probando, con qué datos y cuál es el resultado esperado.

| Fase | Propósito | Pregunta que responde |
|------|-----------|----------------------|
| **Arrange** | Preparar el contexto y los datos de entrada | ¿Con qué datos trabajo? |
| **Act** | Ejecutar la acción que se quiere probar | ¿Qué operación estoy probando? |
| **Assert** | Verificar que el resultado es el esperado | ¿El resultado fue el correcto? |

---

## Estructura en el código

Todas las pruebas del proyecto siguen esta estructura, marcada explícitamente con comentarios:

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

La separación en tres bloques visuales hace que la prueba sea autoexplicativa: se sabe exactamente qué entra, qué se llama y qué se verifica, sin necesidad de leer la implementación.

---

## Ejemplos por caso de prueba

### Ejemplo 1 — Persona fallecida

```java
@Test
public void shouldReturnDeadWhenPersonIsNotAlive() {
    // Arrange — persona con alive=false
    Person person = new Person("Maria Lopez", "987654321", 45, Gender.FEMALE, false);

    // Act — se intenta registrar
    RegisterResult result = registry.register(person);

    // Assert — debe rechazarse con DEAD
    assertEquals(RegisterResult.DEAD, result);
}
```

### Ejemplo 2 — ID duplicado (Arrange con estado previo)

Cuando el contexto requiere estado previo (un primer registro), este va en la fase **Arrange**:

```java
@Test
public void shouldReturnDuplicatedWhenIdAlreadyRegistered() {
    // Arrange — primer registro exitoso, luego misma persona
    Person first  = new Person("Pedro Ramirez", "300000001", 25, Gender.MALE, true);
    Person second = new Person("Pedro Ramirez", "300000001", 25, Gender.MALE, true);
    registry.register(first);

    // Act — intento de segundo registro
    RegisterResult result = registry.register(second);

    // Assert — debe retornar DUPLICATED
    assertEquals(RegisterResult.DUPLICATED, result);
}
```

El primer `registry.register(first)` forma parte del **Arrange** porque no es el comportamiento que se está verificando — solo construye el estado necesario.

### Ejemplo 3 — Valor límite (edad 18)

```java
@Test
public void shouldReturnValidAtMinimumAge18() {
    // Arrange — edad exactamente en el límite inferior válido
    Person person = new Person("Ana Perez", "200000001", 18, Gender.FEMALE, true);

    // Act
    RegisterResult result = registry.register(person);

    // Assert — 18 años es válido, no UNDERAGE
    assertEquals(RegisterResult.VALID, result);
}
```

---

## Beneficios observados en el proyecto

1. **Diagnóstico inmediato de fallos:** cuando una prueba falla, el mensaje de JUnit señala exactamente cuál `assertEquals` no se cumplió, y el bloque Arrange ya muestra los datos que causaron el problema.

2. **Documentación viva:** cada prueba describe un escenario de negocio completo sin necesidad de comentarios adicionales.

3. **Facilita el TDD:** al escribir primero el Assert (resultado esperado) y luego el Act (qué llamar), se define el contrato de la API antes de implementarla.
