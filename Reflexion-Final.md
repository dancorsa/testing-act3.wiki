# Reflexión Final

## Escenarios no cubiertos y justificación

Aunque la cobertura de ramas es del 100%, existen escenarios de negocio que se decidieron no cubrir con pruebas adicionales. A continuación se justifica cada uno:

### 1. Validación de campos nulos dentro de `Person`

**Escenario:** ¿Qué ocurre si `person.getId()` es `null`?

**Decisión:** No se cubrió porque `Registry` recibe un objeto `Person` construido por capas externas (controladores, adaptadores). La responsabilidad de validar los campos internos de `Person` (nombre nulo, ID vacío) corresponde a la capa de entrada del sistema, no al dominio puro. Añadir esta validación en `Registry` violaría el principio de responsabilidad única.

### 2. Concurrencia — múltiples registros simultáneos del mismo ID

**Escenario:** Dos hilos intentan registrar la misma persona al mismo tiempo.

**Decisión:** El servicio `Registry` usa un `HashSet` no sincronizado. Las pruebas de concurrencia son de integración, no unitarias, y requieren infraestructura adicional. El taller se limita a pruebas unitarias de dominio puro, por lo que este escenario queda fuera del alcance definido.

### 3. Persistencia entre instancias de `Registry`

**Escenario:** Al crear una nueva instancia de `Registry`, ¿los registros anteriores persisten?

**Decisión:** No persisten — cada instancia tiene su propio `HashSet`. Esto es correcto para pruebas unitarias que parten de estado limpio, pero en un sistema real se requeriría una base de datos. La prueba de estado compartido entre instancias es un escenario de integración.

### 4. Valores extremos de `String` en `name` e `id`

**Escenario:** Nombre vacío `""`, nombre con 10.000 caracteres, ID con caracteres especiales.

**Decisión:** `Registry` no aplica ninguna regla sobre el contenido de `name` o `id` — solo utiliza `id` como clave en el `HashSet`. La validación de formato (longitud, caracteres permitidos) es responsabilidad de la capa de presentación o de un validador de datos externos.

---

## Defectos detectados durante el desarrollo TDD

El proceso TDD permitió detectar dos defectos antes de que el código llegara a producción:

### DEF-001 — NullPointerException con persona nula

Al escribir la prueba `shouldReturnInvalidWhenPersonIsNull` en el Ciclo 3 del TDD, se descubrió que la implementación existente lanzaba `NullPointerException` en lugar de retornar `INVALID`. Esto habría causado un error 500 en cualquier API que consumiera el servicio.

**Impacto si no se detecta:** crash del sistema ante entradas inválidas del cliente.  
**Resolución:** guardar nulo como primer cheque del método `register()`.

### DEF-002 — Edad negativa clasificada como UNDERAGE

Al diseñar las clases de equivalencia se identificó que la condición `age < MIN_AGE` clasificaba incorrectamente edades negativas como `UNDERAGE`, mezclando dos clases lógicamente distintas: "menor de edad" y "edad imposible/inválida". La prueba `shouldReturnInvalidWhenAgeIsNegative` lo confirmó.

**Impacto si no se detecta:** el sistema aceptaría datos biológicamente imposibles y los trataría como menores de edad, generando inconsistencias en reportes.  
**Resolución:** añadir la validación `age < 0 || age > MAX_AGE` antes del cheque de menor de edad.

---

## Mejoras propuestas para facilitar las pruebas

### 1. Inyección de dependencia para el almacenamiento

Actualmente `Registry` instancia su propio `HashSet` internamente:

```java
private final Set<String> registeredIds = new HashSet<>();
```

Para pruebas de integración sería mejor recibir el almacenamiento por constructor:

```java
public Registry(Set<String> store) {
    this.registeredIds = store;
}
```

Esto permitiría inyectar un store pre-poblado sin necesidad de llamar `register()` en el Arrange.

### 2. Método `isRegistered(String id)` en `Registry`

Actualmente solo se puede verificar si una persona fue registrada mediante un segundo intento de registro. Un método de consulta explícito mejoraría la claridad del Arrange en pruebas complejas:

```java
public boolean isRegistered(String id) {
    return registeredIds.contains(id);
}
```

### 3. Separar `PersonValidator` de `Registry`

Las validaciones de `Person` (nulo, edad, vivo) podrían extraerse a una clase `PersonValidator` con sus propias pruebas unitarias independientes. Esto reduciría la responsabilidad de `Registry` a solo gestionar el almacenamiento, siguiendo mejor el principio de responsabilidad única.

---

## Conclusión

El ciclo TDD demostró ser eficaz para detectar defectos en etapa temprana: ambos bugs (DEF-001 y DEF-002) fueron descubiertos antes de escribir una línea de implementación definitiva. La combinación de clases de equivalencia con valores límite garantizó que todas las fronteras del dominio fueron probadas sistemáticamente, logrando un 100% de cobertura de ramas con solo 11 pruebas concisas y autoexplicativas.
