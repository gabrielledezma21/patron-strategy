# Patrón Strategy — Calculadora

Ejercicio de **Patrones de Diseño** que implementa el patrón de comportamiento **Strategy** sobre el dominio de una calculadora.

## Objetivo

Separar las distintas operaciones matemáticas de la clase `Calculadora`, permitiendo cambiar el algoritmo de cálculo en tiempo de ejecución sin modificar la calculadora.

En este ejercicio, la calculadora delega la operación a una estrategia que implementa la interfaz `OperacionStrategy`.

## Patrón aplicado: Strategy

**Strategy** permite definir una familia de algoritmos, encapsular cada uno en una clase diferente y hacerlos intercambiables desde el objeto que los utiliza.

### Participantes

- `Calculadora`: contexto que utiliza una estrategia para resolver una operación.
- `OperacionStrategy`: contrato común de las operaciones.
- `SumarStrategy`: estrategia concreta para sumar.
- `MultiplicarStrategy`: estrategia concreta para multiplicar.

## Diagrama UML del dominio

```mermaid
classDiagram
    class Calculadora {
        -OperacionStrategy estrategia
        +setEstrategia(OperacionStrategy estrategia) void
        +resolver(Integer primerNumero, Integer segundoNumero) Integer
    }

    class OperacionStrategy {
        <<interface>>
        +calcular(Integer a, Integer b) Integer
    }

    class SumarStrategy {
        +calcular(Integer a, Integer b) Integer
    }

    class MultiplicarStrategy {
        +calcular(Integer a, Integer b) Integer
    }

    Calculadora --> OperacionStrategy : utiliza
    OperacionStrategy <|.. SumarStrategy : implementa
    OperacionStrategy <|.. MultiplicarStrategy : implementa
```

## Funcionamiento

1. Se crea una `Calculadora`.
2. Se configura una implementación de `OperacionStrategy` mediante `setEstrategia`.
3. Al llamar a `resolver`, la calculadora delega el cálculo en la estrategia seleccionada.
4. La estrategia puede reemplazarse sin modificar la clase `Calculadora`.

## Estructura principal

```text
src/
├── main/java/ar/edu/unahur/obj2/calculadora/
│   ├── Calculadora.java
│   └── operaciones/
│       ├── OperacionStrategy.java
│       ├── SumarStrategy.java
│       └── MultiplicarStrategy.java
└── test/java/ar/edu/unahur/obj2/calculadora/
    └── CalculadoraTest.java
```

## Ejecutar las pruebas

El proyecto utiliza Maven. Desde la raíz del repositorio:

```bash
mvn test
```

## Conceptos practicados

- Patrón Strategy.
- Programación contra interfaces.
- Composición y delegación.
- Sustitución de comportamiento en tiempo de ejecución.
- Pruebas unitarias con JUnit.
