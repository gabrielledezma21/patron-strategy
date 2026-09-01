# Patrón Strategy — Calculadora

Esta rama, `agregarEstrategia`, extiende el ejercicio disponible en `main` para mostrar cómo el patrón **Strategy** permite incorporar nuevas operaciones sin modificar la clase `Calculadora` ni el contrato común de las estrategias.

## Objetivo

Separar las distintas operaciones matemáticas de la clase `Calculadora`, permitiendo cambiar el algoritmo de cálculo en tiempo de ejecución.

La calculadora delega la operación a una estrategia que implementa `OperacionStrategy`.

## Diferencias respecto de `main`

La rama `main` contiene las estrategias para **sumar** y **multiplicar**.

En esta rama se agrega:

- `RestarStrategy`, una nueva implementación de `OperacionStrategy`.
- Un nuevo caso de prueba que configura la calculadora con `RestarStrategy` y verifica el resultado de una resta.
- El resto del diseño se mantiene sin cambios: `Calculadora` continúa trabajando únicamente contra la interfaz `OperacionStrategy`.

Esto demuestra una de las ventajas principales del patrón Strategy: es posible agregar un nuevo comportamiento sin modificar el contexto que lo utiliza.

## Patrón aplicado: Strategy

**Strategy** permite definir una familia de algoritmos, encapsular cada uno en una clase diferente y hacerlos intercambiables desde el objeto que los utiliza.

### Participantes

- `Calculadora`: contexto que utiliza una estrategia para resolver una operación.
- `OperacionStrategy`: contrato común de las operaciones.
- `SumarStrategy`: estrategia concreta para sumar.
- `MultiplicarStrategy`: estrategia concreta para multiplicar.
- `RestarStrategy`: nueva estrategia concreta incorporada en esta rama.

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

    class RestarStrategy {
        +calcular(Integer a, Integer b) Integer
    }

    Calculadora --> OperacionStrategy : utiliza
    OperacionStrategy <|.. SumarStrategy : implementa
    OperacionStrategy <|.. MultiplicarStrategy : implementa
    OperacionStrategy <|.. RestarStrategy : implementa
```

## Funcionamiento

1. Se crea una `Calculadora`.
2. Se configura una implementación de `OperacionStrategy` mediante `setEstrategia`.
3. Al llamar a `resolver`, la calculadora delega el cálculo en la estrategia seleccionada.
4. La estrategia puede reemplazarse en tiempo de ejecución.
5. En esta rama también puede utilizarse `RestarStrategy` sin cambiar la clase `Calculadora`.

## Estructura principal

```text
src/
├── main/java/ar/edu/unahur/obj2/calculadora/
│   ├── Calculadora.java
│   └── operaciones/
│       ├── OperacionStrategy.java
│       ├── SumarStrategy.java
│       ├── MultiplicarStrategy.java
│       └── RestarStrategy.java
└── test/java/ar/edu/unahur/obj2/calculadora/
    └── CalculadoraTest.java
```

## Ejecutar las pruebas

Desde la raíz del proyecto:

```bash
mvn test
```

## Conceptos practicados

- Patrón Strategy.
- Programación contra interfaces.
- Composición y delegación.
- Sustitución de comportamiento en tiempo de ejecución.
- Extensión del sistema sin modificar el contexto.
- Pruebas unitarias con JUnit.
