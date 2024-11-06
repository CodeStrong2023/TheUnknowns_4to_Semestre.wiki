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

En Python, los valores de infinito positivo y infinito negativo se representan usando el tipo `float`.

1. Infinito Positivo `(+inf)`

El infinito positivo representa un valor que es mayor que cualquier número real en Python.

* Puedes obtener el valor de infinito positivo usando `float('inf')`.

* También se obtiene mediante expresiones como `1e1000`, que excede el rango de los `float` y se convierte automáticamente en infinito.

```
# Usando float para infinito positivo
infinito_positivo = float('inf')
print(infinito_positivo)  # Salida: inf

# Generado por una expresión que excede el rango de float
infinito_positivo_2 = 1e1000
print(infinito_positivo_2)  # Salida: inf

```

2. Infinito Negativo `(-inf)`

El infinito negativo representa un valor menor que cualquier número real en Python.


* Puedes obtener el valor de infinito negativo usando `float('-inf')`.

* También puedes crear un valor de infinito negativo multiplicando infinito positivo por `-1`.

```
# Usando float para infinito negativo
infinito_negativo = float('-inf')
print(infinito_negativo)  # Salida: -inf

# Obteniendo infinito negativo al multiplicar infinito positivo por -1
infinito_negativo_2 = -float('inf')
print(infinito_negativo_2)  # Salida: -inf

```

## Python en Entorno Profesional

"Python en entorno profesional" se refiere a utilizar Python en un contexto de trabajo estructurado, donde se aplican mejores prácticas y herramientas adecuadas para desarrollar código robusto, escalable y fácil de mantener.

1. Gestión de Entornos Virtuales

* En un entorno profesional, es importante trabajar con entornos virtuales (como `venv` o conda) para aislar las dependencias del proyecto. Esto evita conflictos entre paquetes de diferentes proyectos y garantiza la portabilidad del código.

2. Manejo de Dependencias

* Las dependencias se controlan usando archivos como requirements.txt o Pipfile, donde se registran todas las bibliotecas necesarias para el proyecto. Esto facilita compartir y reproducir el entorno de desarrollo en otros equipos o entornos.

3. Control de Versiones

* Git se usa para gestionar versiones del código. Permite realizar cambios controlados, trabajar en equipo sin conflictos y tener un historial de modificaciones. Plataformas como GitHub o GitLab son populares en entornos profesionales.

4. Estructura y Organización del Código

En un entorno profesional, el código se estructura en módulos y paquetes para facilitar su comprensión y mantenimiento. Además, se aplican principios de diseño, como la separación de responsabilidades, para crear un código limpio y modular.

5. Documentación y Comentarios

Una buena documentación del código es esencial. Esto incluye docstrings en funciones y clases, un README que explique el propósito del proyecto, y documentación de API si es necesario.

Para trabajar con Python en una terminal de Linux de forma profesional, es útil conocer algunos comandos esenciales que te permiten iniciar Python, gestionar entornos, y ejecutar scripts o módulos.

1. Iniciar el Intérprete de Python

* Abre la terminal y escribe python3 para iniciar el intérprete de Python (asegúrate de tener Python 3 instalado).

* Esto abrirá un entorno interactivo donde puedes escribir y ejecutar comandos de Python en tiempo real.

```
python3

```

2. Ejecutar un Script de Python

* Para ejecutar un archivo de Python (por ejemplo, mi_script.py), usa el siguiente comando:

3. Crear y Activar un Entorno Virtual

* Un entorno virtual es un espacio aislado que te permite manejar dependencias específicas para cada proyecto.

* Crear un e**ntorno virtual:

```
python3 -m venv nombre_del_entorno

```

Activar el entorno virtual:

```
source nombre_del_entorno/bin/activate
```

Al activar el entorno, el nombre del entorno debería aparecer al inicio de tu línea de comandos. Para desactivarlo, simplemente escribe:

```
deactivate
```

4. Instalar Paquetes con `pip`

Una vez que el entorno está activo, puedes instalar paquetes específicos con `pip`:

```
pip install nombre_del_paquete
```

Con estos comandos, se puede iniciar y gestionar Python de forma profesional en la terminal Linux, ajustando cada entorno y proyecto según nuestras necesidades.



