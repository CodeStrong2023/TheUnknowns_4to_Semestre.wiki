![image](https://github.com/user-attachments/assets/49050096-1065-4b23-8da5-91bd1f9f5ec2)

![image](https://github.com/user-attachments/assets/e6943edf-4f19-4024-a77e-f3f888593ade)

# Nodemon: El guardián de tu código Node.js

Nodemon es una herramienta que se encarga de reiniciar automáticamente tu servidor Node.js cada vez que se detecta un cambio en los archivos de tu proyecto. Esto significa que ya no tienes que reiniciar manualmente tu servidor cada vez que guardas un cambio en tu código, lo que acelera el proceso de desarrollo y te permite ver los resultados de tus modificaciones en tiempo real.

## ¿Para qué sirve Nodemon?

* **Acelera el flujo de trabajo:** Elimina la necesidad de reiniciar manualmente el servidor después de cada cambio.

* **Aumenta la productividad:** Te permite concentrarte en escribir código sin interrupciones.

* **Facilita la depuración:** Puedes ver los cambios en tiempo real y detectar errores más rápidamente.

Nodemon monitoreará los archivos de tu proyecto y reiniciará el servidor automáticamente cuando se detecte un cambio

## Características adicionales:

Opciones de configuración: Nodemon ofrece opciones de configuración para personalizar su comportamiento, como:

* `--watch`: Especificar los archivos o directorios que se deben monitorear.

* `--ignore`: Ignorar archivos o directorios específicos.

* `--delay`: Establecer un retraso antes de reiniciar el servidor.

* `--exec`: Especificar un comando a ejecutar después de cada reinicio.

Integración con otras herramientas: Nodemon se integra fácilmente con otras herramientas de desarrollo como:

* `Webpack`: Para reiniciar el servidor cuando se actualizan los archivos de tu aplicación.

* `Babel`: Para compilar código JavaScript moderno antes de ejecutarlo.

* `TypeScript`: Para compilar código TypeScript a JavaScript.

En resumen, Nodemon es una herramienta esencial para cualquier desarrollador Node.js que busca mejorar su flujo de trabajo y aumentar su productividad.

## Callbacks en Node.js: La magia de la asincronía

En Node.js, las operaciones como la lectura de archivos, las peticiones HTTP o las operaciones de base de datos son asíncronas. Esto significa que no se ejecutan de forma secuencial, sino que se ejecutan en segundo plano y se completan en algún momento posterior.

¿Qué son los Callbacks?

Un callback es una función que se pasa como argumento a otra función. Esta función se ejecutará cuando la función a la que se pasó como argumento haya completado su tarea asíncrona.

```javascript
const fs = require('fs');

// Función asíncrona para leer un archivo
fs.readFile('archivo.txt', 'utf8', (err, data) => {
  // Callback se ejecuta cuando la lectura del archivo termina
  if (err) {
    console.error('Error al leer el archivo:', err);
  } else {
    console.log('Contenido del archivo:', data);
  }
});

console.log('Esta línea se imprimirá antes del callback, ya que la lectura del archivo es asíncrona.');
```

Explicación:

`fs.readFile()` es una función asíncrona que lee el contenido del archivo archivo.txt.
`(err, data) => { ... }` es la función callback que se ejecutará cuando la lectura del archivo termine.
Si hay un `error (err)`, se imprime un mensaje de error.
Si la lectura es exitosa, se imprime el contenido del archivo (data).
La línea `console.log('Esta línea...')` se imprimirá antes del callback, ya que la lectura del archivo es asíncrona y se completa en segundo plano.

Por qué son importantes los Callbacks en Node.js?

* **Gestionar la asincronía:** Permiten que el código se ejecute sin bloquearse mientras se esperan las tareas asíncronas.

* **Manejar errores:** Puedes capturar errores dentro del callback y manejarlos de forma apropiada.

* **Control de flujo:** Permiten ejecutar código específico después de que se completen las tareas asíncronas.

## Callback Hell: El infierno que todos queremos evitar

El "Callback Hell" es una situación que surge al anidar muchos callbacks uno dentro del otro, lo que crea un código difícil de leer, entender y mantener.

```javascript
fs.readFile('archivo1.txt', 'utf8', (err1, data1) => {
  if (err1) {
    // Manejar error
  } else {
    fs.readFile('archivo2.txt', 'utf8', (err2, data2) => {
      if (err2) {
        // Manejar error
      } else {
        fs.readFile('archivo3.txt', 'utf8', (err3, data3) => {
          if (err3) {
            // Manejar error
          } else {
            // Procesar data1, data2 y data3
          }
        });
      }
    });
  }
});
```

Problemas del Callback Hell:

* **Dificultad de lectura:** El código se vuelve difícil de seguir y entender.

* **Mantenimiento complejo:** Cualquier cambio en el código puede afectar otras partes del código.

* **Manejo de errores:** Los errores pueden ser difíciles de rastrear y manejar.

* **Flujo de control confuso:** El flujo de ejecución del código se vuelve difícil de predecir.

## Soluciones para evitar el Callback Hell:

1. **Promesas:** Las promesas son una forma de manejar la asincronía de forma más limpia y legible.

```javascript
const fs = require('fs').promises;

fs.readFile('archivo1.txt', 'utf8')
  .then(data1 => fs.readFile('archivo2.txt', 'utf8'))
  .then(data2 => fs.readFile('archivo3.txt', 'utf8'))
  .then(data3 => {
    // Procesar data1, data2 y data3
  })
  .catch(err => {
    // Manejar error
  });
```

2. **Async/Await: **Async/Await es una sintaxis más moderna para trabajar con promesas, lo que hace que el código sea más legible y similar a la programación síncrona. 

```javascript
const fs = require('fs').promises;

async function leerArchivos() {
  try {
    const data1 = await fs.readFile('archivo1.txt', 'utf8');
    const data2 = await fs.readFile('archivo2.txt', 'utf8');
    const data3 = await fs.readFile('archivo3.txt', 'utf8');
    // Procesar data1, data2 y data3
  } catch (err) {
    // Manejar error
  }
}

leerArchivos();
```

## Promesas en JavaScript: Resolve y Reject

Las promesas en JavaScript son objetos que representan el resultado eventual de una operación asíncrona. Básicamente, una promesa te dice que algo va a suceder en el futuro y te ofrece dos posibles resultados:

* **Resolve:** La operación se completó con éxito y se devuelve un valor.

* **Reject:** La operación falló y se devuelve un error.

## Estructura de una Promesa:

```javascript
const miPromesa = new Promise((resolve, reject) => {
  // Código asíncrono
  if (condiciónDeÉxito) {
    resolve(valorExitoso); // Resuelve la promesa con un valor
  } else {
    reject(error); // Rechaza la promesa con un error
  }
});
```

**Beneficios de usar Promesas:**

**Manejo de asincronía:** Permiten gestionar el flujo de código asíncrono de forma más limpia y organizada.

**Lecturabilidad:** El código se vuelve más legible y fácil de entender.

**Control de errores:** Facilita la gestión de errores y la propagación de errores a través de la cadena de promesas.

**Encadenamiento de operaciones:** Puedes encadenar múltiples operaciones asíncronas utilizando .then() y .catch().

## Async/Await: Una sintaxis más dulce para la asincronía

Async/Await es una sintaxis más limpia y legible para trabajar con promesas en JavaScript. Te permite escribir código asíncrono que se parece mucho al código síncrono tradicional, haciendo que sea más fácil de leer, entender y mantener.

**¿Cómo funciona Async/Await?**

`async`: Se utiliza para declarar una función asíncrona. Las funciones asíncronas siempre retornan una promesa.

`await`: Se utiliza dentro de una función asíncrona para esperar que una promesa se resuelva. La ejecución del código se pausará hasta que la promesa se resuelva y luego continuará con el valor de la promesa.

```javascript
const fs = require('fs').promises;

async function leerArchivo(nombreArchivo) {
  try {
    const contenido = await fs.readFile(nombreArchivo, 'utf8');
    console.log('Contenido del archivo:', contenido);
  } catch (error) {
    console.error('Error al leer el archivo:', error);
  }
}

leerArchivo('archivo.txt');
```

Explicación:

`leerArchivo()` es una función asíncrona declarada con async.

`await fs.readFile(nombreArchivo, 'utf8')` espera que la promesa de fs.readFile() se resuelva.

Si la promesa se resuelve, el valor de la promesa (el contenido del archivo) se asigna a la variable contenido.

Si la promesa se rechaza, se captura el error en el bloque catch.

**Beneficios de Async/Await:**

`Lecturabilidad`: El código se vuelve más legible y similar al código síncrono.

`Control de flujo`: El flujo de control del código es más fácil de seguir.

`Manejo de errores`: Los errores se manejan de forma más natural utilizando try...catch.

`Integración con promesas`: Async/Await funciona en conjunto con las promesas, lo que te permite utilizar las funciones .then() y .catch() si es necesario.


## Módulos en Node.js: El ámbito global 

En Node.js, los módulos son archivos JavaScript que encapsulan código reutilizable. Estos módulos pueden ser archivos locales dentro de tu proyecto o módulos externos instalados desde npm.

**El ámbito global en Node.js**

En Node.js, el ámbito global es diferente al de los navegadores web. En un navegador, el ámbito global es window, pero en Node.js, el ámbito global es un objeto llamado global.

**¿Qué significa que un módulo sea "global"?**

Un módulo se considera "global" cuando está disponible para ser utilizado en cualquier parte de tu aplicación, sin importar dónde esté definido. Esto se logra a través de la instalación global del módulo usando npm.

```javascript
npm install -g <nombre_del_modulo>
```

Al instalar un módulo globalmente, este se coloca en una carpeta específica de tu sistema operativo, y se vuelve accesible desde cualquier terminal o proyecto.

**Diferencias entre módulos globales y locales:**

**Módulos globales:**

     * Se instalan con npm install -g.

     * Están disponibles en cualquier parte del sistema.

     * Se utilizan generalmente para herramientas de línea de comandos o módulos que se necesitan en varios proyectos.

**Módulos locales:**

* Se instalan con npm install dentro de un proyecto.

* Están disponibles solo dentro del proyecto en el que se instalaron.

* Se utilizan generalmente para funcionalidades específicas del proyecto.

**¿Por qué no se recomienda usar módulos globales a menudo?**

* **Conflictos de versiones:** Si dos proyectos utilizan la misma biblioteca pero con diferentes versiones, pueden surgir conflictos.

* **Dependencias ocultas:** Los módulos globales pueden crear dependencias ocultas que pueden ser difíciles de rastrear.

* **Seguridad:** Los módulos globales pueden ser más vulnerables a ataques de seguridad.


En resumen:

Los módulos globales en Node.js están disponibles en cualquier parte del sistema.

Se utilizan generalmente para herramientas de línea de comandos o módulos que se necesitan en varios proyectos.

No se recomienda usar módulos globales a menudo debido a posibles conflictos de versiones y problemas de seguridad.

**Módulos y el Sistema de Archivos en Node.js**

En Node.js, el módulo fs (File System) te permite interactuar con el sistema de archivos de tu sistema operativo. Este módulo proporciona una amplia gama de funciones para:

* **Leer archivos:** Puedes leer archivos de texto, archivos binarios y archivos de cualquier tipo.

* **Escribir archivos:** Puedes escribir datos en archivos existentes o crear nuevos archivos.

* **Crear y eliminar directorios:** Puedes crear nuevos directorios y eliminar directorios existentes.

* **Obtener información sobre archivos y directorios:** Puedes obtener información como el tamaño, la fecha de modificación, los permisos y otros detalles.

* **Mover y copiar archivos:** Puedes mover archivos de un lugar a otro o copiar archivos.

**Características del módulo fs:**

**Asincronía: **La mayoría de las funciones del módulo fs son asíncronas, lo que significa que no bloquean la ejecución del código mientras se realizan las operaciones del sistema de archivos.

**Callbacks:** Las funciones asíncronas del módulo fs utilizan callbacks para manejar el resultado de las operaciones.

**Promesas:** Desde Node.js v10, el módulo fs también proporciona funciones que devuelven promesas, lo que facilita la gestión de la asincronía.

**Funciones síncronas:** El módulo fs también incluye funciones síncronas, pero se recomienda evitarlas, ya que pueden bloquear la ejecución del código.

![image](https://github.com/user-attachments/assets/d086b6c1-8476-480d-9504-c82035107e2f)
