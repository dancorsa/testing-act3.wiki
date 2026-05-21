# Taller de Pruebas Unitarias — Registraduría

## Descripción del dominio

Este proyecto implementa un sistema de **registro de votantes** para una registraduría electoral. El sistema decide si una persona puede ser inscrita como votante aplicando un conjunto de reglas de negocio sobre sus datos personales.

El desarrollo se realizó siguiendo las prácticas de **Test-Driven Development (TDD)**, estructurando cada prueba con el patrón **AAA (Arrange–Act–Assert)** y expresando los escenarios en formato **BDD (Given–When–Then)**.

## Reglas de negocio

| Regla | Condición | Resultado |
|-------|-----------|-----------|
| Persona nula | `person == null` | `INVALID` |
| Persona fallecida | `alive == false` | `DEAD` |
| Edad fuera de rango | `age < 0` o `age > 120` | `INVALID` |
| Menor de edad | `age < 18` | `UNDERAGE` |
| ID duplicado | ID ya registrado | `DUPLICATED` |
| Votante válido | Vivo, 18 ≤ edad ≤ 120, ID nuevo | `VALID` |

## Estructura del proyecto

```
src/
├── main/java/edu/unisabana/tyvs/domain/
│   ├── model/
│   │   ├── Person.java          — entidad principal
│   │   ├── Gender.java          — enum: MALE, FEMALE, UNIDENTIFIED
│   │   └── RegisterResult.java  — enum: VALID, DUPLICATED, INVALID, DEAD, UNDERAGE
│   └── service/
│       └── Registry.java        — servicio con las reglas de negocio
└── test/java/edu/unisabana/tyvs/domain/service/
    └── RegistryTest.java        — 11 pruebas unitarias
```

## Equipo

| Integrante |
|------------|
| Danilo Andres Cortes Saavedra |

## Navegación de la Wiki

| Sección | Contenido |
|---------|-----------|
| [TDD](TDD) | Historia de desarrollo con 3 ciclos Red → Green → Refactor |
| [Patrón AAA](Patron-AAA) | Estructura Arrange–Act–Assert con ejemplos del código |
| [Clases de Equivalencia](Clases-de-Equivalencia) | Tabla de particiones y valores límite |
| [Escenarios BDD](Escenarios-BDD) | Escenarios Given–When–Then para cada clase |
| [Resultados JaCoCo](Resultados-JaCoCo) | Reporte de cobertura: 96% instrucciones, 100% ramas |
| [Reflexión Final](Reflexion-Final) | Escenarios no cubiertos, defectos y mejoras |
