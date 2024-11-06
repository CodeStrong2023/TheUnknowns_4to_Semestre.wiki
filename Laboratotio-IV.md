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

```python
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

```python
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

## Profundizando en String:

### Documentación:

**Doc string:** Una cadena de documentación (docstring) es una cadena de texto especial dentro de tu código. Se utiliza para describir qué hace una función, clase, módulo o método. Es una práctica recomendada usar docstrings para documentar tu código.

**Dunder doc (doc):** Este atributo especial contiene el docstring asociado a un objeto. Puedes acceder al docstring de un objeto usando `objeto.__doc__`.

### Método join para colecciones a cadenas:

**Método `join`:** Este método te permite unir los elementos de una colección (como una lista o tupla) en una sola cadena, utilizando un separador que especificas.

```python
lista = ["Hola", "mundo", "!"]
cadena_unida = " ".join(lista)
print(cadena_unida) # Salida: Hola mundo !
```

### Método split cadena a lista:

### Método `split`: Este método te permite dividir una cadena en una lista de subcadenas, utilizando un separador que especificas. Si no se proporciona ningún separador, se utiliza el espacio en blanco como separador por defecto.

```python
cadena = "Hola mundo!"
lista_palabras = cadena.split()
print(lista_palabras) # Salida: ['Hola', 'mundo!']
```

## Profundizando en Strings: Formato y Salida

### Parámetro posicional de tipo String:

En Python, puedes pasar cadenas como parámetros posicionales a funciones. Esto significa que el orden en que se pasan los parámetros determina cómo se asignan a las variables dentro de la función.

```python
def saludar(nombre, mensaje):
  print(f"Hola {nombre}, {mensaje}!")

saludar("Ana", "Buen día") # Salida: Hola Ana, Buen día!
```


### Uso del método format():

**`format()`:** Este método te permite formatear cadenas utilizando "placeholders" (marcadores de posición). Los placeholders se representan con llaves `{}`.

```python
nombre = "Pedro"
edad = 30
mensaje = "Mi nombre es {} y tengo {} años.".format(nombre, edad)
print(mensaje) # Salida: Mi nombre es Pedro y tengo 30 años.
```

### Uso del template literal:

**Template literal:** Se utiliza la letra `"f"` antes de la cadena para indicar que es un template literal. Puedes insertar variables directamente dentro de la cadena con llaves {}.

```python
nombre = "Sofia"
ciudad = "Madrid"
mensaje = f"Hola {nombre}, ¿cómo estás en {ciudad}?"
print(mensaje) # Salida: Hola Sofia, ¿cómo estás en Madrid?
```

### Uso del método print() para dar formato en la salida:

`print()`: Este método te permite imprimir cadenas en la consola. Puedes usar el argumento sep para especificar un separador entre los elementos impresos y el argumento end para especificar un carácter final.

```python
nombre = "Juan"
edad = 25
print("Nombre:", nombre, "Edad:", edad, sep=" - ", end=".\n") # Salida: Nombre: Juan - Edad: 25.
```

## Pygame: Creando juegos en Python

Pygame es una biblioteca de Python diseñada para crear juegos y aplicaciones multimedia. Es de código abierto, fácil de usar y ofrece una amplia gama de funciones para:

**Gráficos:** Dibujar formas básicas, cargar imágenes, gestionar sprites, crear animaciones.

**Sonido:** Reproducir y mezclar sonidos, música y efectos de sonido.

**Entrada:** Manejar eventos del teclado, el mouse y el joystick.

**Colisiones:** Detectar colisiones entre objetos.

**Reloj:** Controlar la velocidad del juego y mantener una tasa de cuadros estable.

### Instalación:

Puedes instalar Pygame usando pip:

```bash
pip install pygame
```

Ejemplo básico: 

```python
import pygame

# Inicializar Pygame
pygame.init()

# Crear una ventana
pantalla = pygame.display.set_mode((800, 600))
pygame.display.set_caption("Mi primer juego")

# Bucle principal del juego
ejecutando = True
while ejecutando:
  # Gestionar eventos
  for evento in pygame.event.get():
    if evento.type == pygame.QUIT:
      ejecutando = False

  # Rellenar la pantalla con un color
  pantalla.fill((255, 255, 255)) # Blanco

  # Actualizar la pantalla
  pygame.display.flip()

# Salir de Pygame
pygame.quit()
```

**Explicación:**

`import pygame`: Importa la biblioteca Pygame.

`pygame.init()`: Inicializa todos los módulos de Pygame.

`pantalla = pygame.display.set_mode((800, 600))`: Crea una ventana de 800x600 píxeles.

`pygame.display.set_caption("Mi primer juego")`: Establece el título de la ventana.

`while ejecutando:`: El bucle principal del juego, donde se ejecuta el código del juego.

`for evento in pygame.event.get():`: Gestiona los eventos que ocurren en la ventana.

`if evento.type == pygame.QUIT:`: Si el usuario cierra la ventana, ejecutando se vuelve False.

`pantalla.fill((255, 255, 255))`: Rellena la pantalla con blanco (RGB: 255, 255, 255).

`pygame.display.flip()`: Actualiza la pantalla para mostrar los cambios.

`pygame.quit()`: Cierra Pygame al final del juego.



