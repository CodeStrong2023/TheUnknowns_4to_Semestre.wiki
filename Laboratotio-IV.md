En esta sección veremos los contenidos aprendidos durante todo el semestre en python.

## Profundizando en Python con Sistemas Numéricos

Comenzamos el semestre profundizando conocimientos donde vimos cómo Python maneja y opera con distintos sistemas de numeración (como binario, octal, decimal y hexadecimal), y cómo estos sistemas son utilizados en cálculos y representaciones de datos.

Los sistemas numéricos más comunes son:
* Binario (base 2): Usa solo `0` y `1`. Se representa en Python con el prefijo `0b` (por ejemplo, `0b1010`).
* Octal (base 8): Usa del `0` al `7`. Se representa con el prefijo 0o (por ejemplo, `0o12`).
* Decimal (base 10): El sistema numérico estándar. No tiene prefijo.
* Hexadecimal (base 16): Usa del `0` al `9` y de la `A` a la `F`. Se representa con el prefijo 0x (por ejemplo, `0xA3`). 

![image](https://github.com/user-attachments/assets/4c6ad5b0-6021-4dc7-99d4-120ded6b94c1)

## Tipo float como constructor y comienzo de exponencial
En Python, el tipo float es un tipo de dato que representa números de punto flotante, es decir, números con decimales o en notación científica (exponencial). La clase float puede utilizarse como un constructor para convertir valores a punto flotante, y Python también permite representar valores de punto flotante en notación exponencial.

1. El Constructor `float()`:
El constructor `float()` convierte un valor a un número de punto flotante. Puede usarse con varios tipos de entrada:

* Números enteros (`int`): `float(5`) devolverá `5.0`.

* Cadenas de texto (`str`): `float("3.14")` devuelve `3.14`. Si la cadena tiene un formato válido de número decimal o exponencial, se convertirá a float.

* Valores especiales: `float('inf')` para infinito positivo, `float('-inf')` para infinito negativo y float('nan') para representar "Not a Number" (valor indefinido).

## Valor Infinito Positivo y negativo

En Python, los valores de infinito positivo y infinito negativo se representan usando el tipo float.









