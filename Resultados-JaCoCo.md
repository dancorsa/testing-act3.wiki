# Resultados de Cobertura — JaCoCo

## Cómo generar el reporte

Con Maven configurado, ejecutar desde la raíz del proyecto:

```bash
mvn clean test
```

JaCoCo se ejecuta automáticamente durante la fase `test` gracias a la configuración del `pom.xml`. El reporte HTML queda disponible en:

```
target/site/jacoco/index.html
```

Abrir ese archivo en el navegador para ver el reporte interactivo.

---

## Resultados obtenidos

### Resumen global del proyecto

| Métrica | Perdidas | Total | Cobertura |
|---------|----------|-------|-----------|
| Instrucciones | 6 | 169 | **96%** |
| Ramas | 0 | 12 | **100%** |
| Líneas | 2 | 30 | **93%** |
| Métodos | 2 | 10 | **80%** |
| Clases | 0 | 4 | **100%** |

> Cobertura mínima requerida: **80%** — todos los indicadores la superan.

---

## Análisis por clase

### `Registry` — servicio principal

Esta es la clase con toda la lógica de negocio. Todas las ramas del método `register()` están cubiertas al 100% gracias a las 11 pruebas que ejercitan cada condición:

| Condición en `register()` | Prueba que la cubre |
|--------------------------|---------------------|
| `person == null` | `shouldReturnInvalidWhenPersonIsNull` |
| `!person.isAlive()` | `shouldReturnDeadWhenPersonIsNotAlive` |
| `age < 0 \|\| age > MAX_AGE` | `shouldReturnInvalidWhenAgeIsNegative` + `shouldReturnInvalidWhenAgeExceeds120` |
| `age < MIN_AGE` | `shouldReturnUnderageAt17` + `shouldReturnUnderageWhenAgeIsZero` |
| `registeredIds.contains(id)` | `shouldReturnDuplicatedWhenIdAlreadyRegistered` |
| Registro exitoso | `shouldReturnValidWhenPersonIsAliveAndAdult` + límites 18 y 120 |

### `Person` — modelo de datos

La clase `Person` tiene cobertura completa de sus getters en las pruebas a través del servicio `Registry`. Los 6 métodos de acceso (`getName`, `getId`, `getAge`, `getGender`, `isAlive` y el constructor) son ejercitados indirectamente.

Las 6 instrucciones no cubiertas corresponden a los getters `getName()` y `getGender()` que `Registry` no utiliza internamente — el registro no depende del nombre ni del género, solo del ID, edad y estado vital.

### `Gender` y `RegisterResult` — enumeraciones

Ambos enums tienen 100% de cobertura de clases. Los valores no utilizados directamente en pruebas (`UNIDENTIFIED` en Gender) se cubren en los casos de límite de edad.

---

## Captura del reporte

> **Instrucción:** Abrir `target/site/jacoco/index.html` en el navegador, tomar captura de pantalla del resumen principal y adjuntarla aquí.

```
<img width="1117" height="182" alt="image" src="https://github.com/user-attachments/assets/0be506f2-3d36-4675-baec-52d631fb3217" />
```

Para el paquete `edu.unisabana.tyvs.domain.service`:

```
[Insertar captura de pantalla del detalle del paquete — Registry.java]
```

---

## Conclusión

La cobertura del **96% en instrucciones** y **100% en ramas** confirma que las pruebas ejercitan exhaustivamente todas las reglas de negocio del sistema. El 4% de instrucciones no cubiertas corresponde a getters de atributos (`name` y `gender`) que son irrelevantes para la lógica de registro — no representan un riesgo en la calidad del dominio.
