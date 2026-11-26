---
title: "Operaciones en fórmulas"
version: "v4.2.6"
last_updated: "2026-11-26"
owner: "Product"
status: "stable"
---

# Operaciones en fórmulas

Una fórmula calcula una métrica nueva a partir de otras métricas y números. Esta página reúne todo lo que puedes escribir en ella. Para crear la métrica calculada y elegir cómo se calcula, consulta [Métricas y fórmulas](metricas.md).

La fórmula se aplica a cada punto de la serie: con resolución de 1 hora, se calcula una vez por hora con los valores de esa hora.

## Referencias a métricas

| Escribe | Significado |
| --- | --- |
| `@123` | El valor de la métrica con ID 123 en cada punto. |
| `@123[-1]` | El valor del punto anterior de esa métrica. `@123[-4]` es el de cuatro puntos antes. |

- El ID aparece en la columna **ID** del listado de métricas y puede copiarse desde el [selector](selector.md).
- Los puntos anteriores se cuentan en la resolución de la fórmula: con resolución de 1 hora, `@123[-1]` es el valor de una hora antes. Al principio del período puede no haber punto anterior y el resultado queda sin datos.
- El modo **Agrupar primero, calcular después** no admite `[-n]`.
- Una fórmula puede usar otras métricas calculadas. Cada una se calcula primero y después se alinea con la resolución de la fórmula.

## Números

Escribe los decimales con punto, por ejemplo `0.5` o `.5`. También se admite la notación científica: `1.5e3` es 1500. No uses separador de miles ni unidades.

## Operadores aritméticos

| Operador | Operación | Ejemplo |
| --- | --- | --- |
| `+` | Suma | `@1 + @2` |
| `-` | Resta, o cambio de signo delante de un valor | `@1 - @2`, `-@1` |
| `*` | Multiplicación | `@1 * 0.9` |
| `/` | División | `@1 / 1000` |
| `%` | Resto de la división | `@1 % 60` |

La multiplicación, la división y el resto se resuelven antes que la suma y la resta: `2 + 3 * 4` da 14. Usa paréntesis para cambiar el orden: `(@1 + @2) / 2`.

## Comparaciones y operadores lógicos

Se usan para escribir la condición de una [fórmula condicional](#condiciones).

| Operador | Se cumple cuando | Ejemplo |
| --- | --- | --- |
| `>` | El primer valor es mayor | `@1 > 28` |
| `<` | El primer valor es menor | `@1 < 18` |
| `>=` | Es mayor o igual | `@1 >= 28` |
| `<=` | Es menor o igual | `@1 <= 18` |
| `==` | Son iguales | `@1 == 0` |
| `&&` | Se cumplen las dos condiciones | `@1 > 0 && @2 > 0` |
| `!` | No se cumple la condición | `!(@1 == 0)` |

Para que baste con que se cumpla una de dos condiciones, únelas con `||`: `@1 > 28 || @2 > 28`.

:::info-yellow
La plataforma no acepta `!=`. Para comprobar que dos valores son distintos, usa `!(@1 == 5)` o invierte los resultados de la condición: `(@1 == 5) ? 0 : 1`.
:::

## Condiciones

Una fórmula condicional elige un resultado según una condición:

```text
(condición) ? resultado_si_se_cumple : resultado_si_no
```

- `(@777 > 5000) ? 5000 : @777` limita el valor a 5000.
- `(@701 > 28) ? 1 : 0` marca con 1 los puntos que superan 28. Con agregación **suma**, cuenta cuántos fueron.
- `(@222 > 1000) ? ((@333 > 500) ? @333 : @444) : @555` anida una condición dentro de otra.

Usa `false` como resultado para dejar el punto sin datos: `(@888 > 0) ? @888 : false` descarta los valores negativos y los ceros. Es distinto de `0`, que guarda un valor.

## Funciones

| Función | Resultado | Ejemplo |
| --- | --- | --- |
| `abs(x)` | Valor absoluto | `abs(@1 - @2)` |
| `pow(x, y)` | `x` elevado a `y` | `pow(@1, 2)` |
| `sqrt(x)` | Raíz cuadrada | `sqrt(@1)` |
| `exp(x)` | `e` elevado a `x` | `exp(@1)` |
| `log(x)` | Logaritmo natural | `log(@1 + 1)` |
| `log(x, b)` | Logaritmo en base `b` | `log(@1 + 1, 10)` |
| `sin(x)`, `cos(x)`, `tan(x)` | Seno, coseno y tangente, con `x` en radianes | `cos(deg2rad(@1))` |
| `deg2rad(x)` | Convierte grados a radianes | `deg2rad(@1)` |
| `rad2deg(x)` | Convierte radianes a grados | `rad2deg(@1)` |
| `rand(min, max)` | Número aleatorio entre `min` y `max`; `rand()` da uno entre 0 y 1 | `rand(1, 10)` |

Escribe los nombres de las funciones en minúsculas. Puedes usar una función dentro de otra, por ejemplo `sqrt(pow(@1, 2) + pow(@2, 2))`. `rand` sólo sirve para pruebas: no depende de ninguna medición.

La plataforma no admite `round`, `min` ni `max`. Para el menor de dos valores, escribe `(@1 < @2) ? @1 : @2`; para el mayor, `(@1 > @2) ? @1 : @2`. Para mostrar menos decimales, ajusta el formato del widget o de la variable que muestra la métrica.

## Ejemplos

| Fórmula | Resultado |
| --- | --- |
| `@111 - @111[-1]` | Consumo de cada intervalo a partir de un contador acumulado. |
| `(@222 + @333) / 2` | Promedio de dos medidores. |
| `@444 / 1000` | Convierte Wh a kWh. |
| `@555 * 100 / @556` | Porcentaje que representa un sector sobre el total. |
| `sqrt(pow(@601, 2) + pow(@602, 2))` | Potencia aparente (kVA) a partir de la potencia activa (kW) y la reactiva (kvar). |
| `(@1 > 0 && @2 > 0) ? @1 / @2 : false` | Divide sólo cuando ambos valores son positivos. |
| `(@1 > 0) ? log(@1) : false` | Logaritmo sólo de valores positivos. |

## Cuándo un punto queda sin datos

- **Falta un valor.** Si la fórmula sólo suma y resta, un valor faltante cuenta como 0. Con cualquier otra operación, el punto queda sin datos.
- **La operación no tiene resultado.** Por ejemplo, una división por cero, la raíz de un número negativo o el logaritmo de 0 o de un número negativo.
- **La condición devuelve `false`.**

Sin datos no significa cero: el punto no se guarda ni cuenta en sumas o promedios.

## Mensajes al guardar

Al guardar, la plataforma prueba la fórmula con valores de ejemplo, incluido 0.

| Mensaje | Qué hacer |
| --- | --- |
| Error de sintaxis | Revisa caracteres no admitidos, un `=` suelto, `!=` o una referencia mal escrita, como `@123[-1d]`. |
| Los paréntesis no están bien balanceados. | Cada `(` necesita su `)`. |
| La fórmula invoca funciones desconocidas. | Usa sólo las funciones de la tabla, en minúsculas. |
| La fórmula produce un resultado no válido. | Con algún valor de prueba da infinito, como `log(@1)` con 0. Protégela con una condición: `(@1 > 0) ? log(@1) : false`. |
| La fórmula puede resultar en una división por cero. | Es un aviso: puedes guardarla. Los puntos con divisor 0 quedarán sin datos. |
| La fórmula es una constante. | Es un aviso: la fórmula no usa ninguna métrica. |
| El cálculo por período todavía no admite referencias con desplazamientos de tiempo. | Quita los `[-n]` o usa el modo **Calcular primero, agrupar después**. |
