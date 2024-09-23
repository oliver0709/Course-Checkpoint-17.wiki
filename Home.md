# Course Checkpoint 17

## 1. ¿Qué significa CRUD?

CRUD es un acrónimo que representa las cuatro operaciones básicas que se pueden realizar sobre datos en una base de datos o sistema de almacenamiento. CRUD significa:


![CRUD](https://miro.medium.com/v2/resize:fit:720/format:webp/1*WxJYUNOWcV1ZDPjiwEfBbA.jpeg)

- Create (Crear): Crear o agregar nuevos datos.
- Read (Leer): Leer o recuperar datos existentes.
- Update (Actualizar): Modificar datos existentes.
- Delete (Eliminar): Borrar datos existentes.


### Beneficios de CRUD

CRUD es esencial porque cubre las acciones fundamentales en la gestión de datos. Implementar estas operaciones es crucial para cualquier aplicación basada en datos, desde sistemas simples hasta bases de datos empresariales complejas.

En ese sentido, CRUD se puede utilizar en cualquier aplicación que administre datos. Algunos ejemplos podrían ser:

- Aplicaciones de gestión: sistemas de ventas o inventario donde los productos se crean, editan y eliminan.
  
- Plataformas de redes sociales: donde los usuarios pueden crear publicaciones, leer publicaciones, actualizar su perfil y eliminar contenido.


### Comparación entre CRUD y REST

Como mencionamos anteriormente, los procedimientos relacionados con CRUD son fundamentales en cualquier sistema de gestión de bases de datos. En cambio, REST (Transferencia de Estado Representacional) es un estilo arquitectónico utilizado para diseñar aplicaciones web que interactúan con recursos en un servidor a través de HTTP. REST utiliza una serie de normas y convenciones derivadas del protocolo HTTP para realizar operaciones como crear, leer, modificar y eliminar datos.

A continuación, se detallan algunos puntos clave sobre las diferencias y similitudes entre CRUD y REST.

#### Equivalencia de Operaciones

Las operaciones CRUD se corresponden directamente con los métodos HTTP utilizados en REST. La siguiente tabla resume esta correspondencia:

| **Operación CRUD**    | **Verbo HTTP en REST** | **Acción**                               |
|-----------------------|------------------------|------------------------------------------|
| **Crear (Create)**     | **POST**               | Crear un nuevo recurso.                  |
| **Leer (Read)**        | **GET**                | Obtener la representación de un recurso. |
| **Actualizar (Update)**| **PUT/PATCH**          | Modificar un recurso existente.          |
| **Eliminar (Delete)**  | **DELETE**             | Eliminar un recurso.                     |

#### Gestión de Recursos

En REST, los recursos (como los datos en una base de datos) son identificados por una **URL única** que representa su ubicación en el servidor. Por ejemplo, un recurso de usuario podría estar disponible en /usuarios/123, donde 123 es el identificador del usuario. En un sistema CRUD tradicional, los recursos también son identificados mediante un **ID único** en una base de datos, pero el enfoque de REST expone estos recursos a través de URLs para ser consumidos por clientes (como navegadores o aplicaciones).

#### Conservación de la Sesión

Una característica clave de REST es que es **sin estado (stateless)**, lo que significa que cada solicitud del cliente debe contener toda la información necesaria para que el servidor la procese. El servidor no mantiene ningún estado de la sesión entre solicitudes. Por ejemplo, no recuerda el usuario autenticado entre una solicitud y otra, salvo que el cliente envíe dicha información en cada petición.

Por otro lado, CRUD en un sistema de bases de datos **puede** o **no puede** conservar el estado entre las operaciones. En un sistema más tradicional, podría haber un seguimiento del estado de la sesión para gestionar usuarios o transacciones de una manera más persistente.

#### Flexibilidad y Escalabilidad

REST es mucho más flexible y escalable que un enfoque estrictamente CRUD, ya que puede:

- Gestionar múltiples tipos de operaciones sobre un mismo recurso usando diferentes verbos HTTP.
- Devolver diferentes formatos de respuesta como JSON, XML, HTML, etc., dependiendo de las necesidades del cliente.
- Adaptarse a diferentes estructuras de datos y relaciones entre ellos, lo que lo hace adecuado para aplicaciones más complejas.

En cambio, CRUD tiende a ser una implementación más **simple y directa** para operaciones sobre bases de datos. Aunque CRUD es fácil de implementar, puede no ser adecuado para aplicaciones web más grandes y distribuidas que requieren una mayor flexibilidad en la interacción con los recursos.

#### Seguridad

Tanto CRUD como REST pueden ser seguros, pero la seguridad depende de cómo se implementen las capas de autenticación y autorización. Sin embargo, al ser REST sin estado y basado en HTTP, las solicitudes RESTful son susceptibles a ciertos tipos de ataques, como los ataques de repetición (_replay attacks_), si no se implementan correctamente mecanismos de autenticación, como tokens de seguridad o OAuth.

Por otro lado, en sistemas CRUD, donde las operaciones pueden estar más vinculadas a sistemas locales o en bases de datos internas, es posible que se requiera menos exposición a amenazas externas. Sin embargo, la seguridad sigue siendo un factor importante.

### Ejemplo de uso

Una aplicación de gestión de empleados puede usar las siguientes operaciones CRUD:

- Create: Añadir un nuevo empleado a la base de datos.
- Read: Consultar todos los empleados o uno específico.
- Update: Actualizar el salario o la dirección de un empleado.
- Delete: Eliminar el registro de un empleado que ha dejado la empresa.

```js
// Ejemplo de API CRUD en una aplicación Express (Node.js)

// Create - Agregar un nuevo empleado
app.post('/empleados', (req, res) => {
    // lógica para crear empleado
});

// Read - Obtener todos los empleados
app.get('/empleados', (req, res) => {
    // lógica para obtener empleados
});

// Update - Actualizar un empleado
app.put('/empleados/:id', (req, res) => {
    // lógica para actualizar empleado
});

// Delete - Eliminar un empleado
app.delete('/empleados/:id', (req, res) => {
    // lógica para eliminar empleado
});
```

## 2. ¿Qué es un operador ternario?

Un operador ternario es una expresión condicional compacta que funciona como una alternativa más corta al uso de una declaración `if...else`. Tiene la siguiente sintaxis:

```js
condición ? expresión1 : expresión2;
```
Si la condición es verdadera, se ejecuta expresión1; de lo contrario, se ejecuta expresión2.

### Beneficios del operador ternario

- Código más conciso: Permite escribir condiciones simples en una sola línea, lo que puede mejorar la legibilidad cuando se usa correctamente.

- Fácil de leer: Para condiciones simples, el operador ternario puede ser más intuitivo y menos verboso que un bloque `if...else`.

Generalmente se utiliza cuando necesitamos evaluar una expresión simple y tomar una decisión rápidamente en una sola línea de código. Sin embargo, es mejor evitarlo en condiciones más complejas, ya que puede hacer que el código sea difícil de leer. Por ejemplo, teniendo en cuenta la sintaxis de dicho operador, a modo de ilustración, podríamos hacer algo simple como esto:

![CRUD y HTTP verbs](https://www.arquitecturajava.com/wp-content/uploads/ternaryoperator.png)

En ese sentido, lo más adecuado sería usarlo para reducir el código repetitivo y para aumentar la legibilidad solo si tenemos una decisión simple que tomar.

### Ejemplo de uso

En una aplicación de gestión de usuarios, se puede utilizar el operador ternario para determinar si un usuario tiene permisos de administrador o no, y mostrar un mensaje apropiado:

```js
const esAdmin = true;
const mensaje = esAdmin ? 'Bienvenido, Administrador' : 'Bienvenido, Usuario';
console.log(mensaje);
```
En lugar de escribir un bloque `if...else`, esto compacta la condición en una sola línea.


## 3. ¿Qué tipo de solicitud de API hacemos cuando queremos eliminar datos?


La solicitud de API que se utiliza para eliminar datos es **HTTP DELETE**. A continuación, detallamos algunos aspectos a tener cuenta a la hora de efectuar dicha solicitud:

- Eliminación permanentemente datos: Permite eliminar datos innecesarios o desactualizados en la base de datos, lo que puede optimizar el rendimiento.

- Eficiencia: Permite reducir el tamaño de la base de datos eliminando registros que ya no son relevantes.
  
En ese contexto, deberíamos usar DELETE cuando deseamos eliminar un recurso específico en nuestra base de datos o sistema. Algunos ejemplos de cuándo se utiliza DELETE incluyen:

- Cuando un usuario elimina una cuenta.
- Cuando se elimina un producto de un inventario.


Así mismo, hay que tener en cuenta que es la forma adecuada de eliminar un recurso en una arquitectura RESTful. Las operaciones de DELETE son idempotentes, lo que significa que si realizamos la solicitud varias veces, solo se eliminará el recurso una vez, evitando inconsistencias.

## Ejemplo de uso

Si tenemos una aplicación de gestión de productos y deseamos eliminar un producto por su ID:
```js
fetch('https://api.tienda.com/productos/123', {
  method: 'DELETE',
})
  .then(response => response.json())
  .then(data => console.log(data))
  .catch(error => console.error('Error:', error));
```

## 4. ¿Qué tipo de solicitud de API hacemos cuando queremos actualizar los datos?

Para actualizar datos, se utiliza una solicitud **HTTP PUT o PATCH**.

- PUT: Se usa cuando deseamos reemplazar completamente un recurso.

- PATCH: Se usa cuando solo deseamos actualizar algunos campos de un recurso existente.

### Beneficios

- Actualizar información: Permite modificar datos existentes sin necesidad de eliminar o crear nuevos registros.

- Control granular con PATCH: Se puede actualizar solo las partes necesarias de un recurso, lo que puede ser más eficiente.

- Modificación de datos en tiempo real: Si usamos *React*, podemos actualizar rápidamente los datos en el servidor y reflejar los cambios en la UI utilizando el estado de React.

Generalmente usaremos PUT o PATCH cuando queramos actualizar información, como modificar el perfil de un usuario, cambiar el estado de una tarea, modificar el stock de un producto o actualizar cualquier tipo de datos dinámicos en nuestra aplicación.

En ese sentido, usaremos PUT o PATCH porque RESTful API sigue estos métodos estándar para garantizar la integridad y consistencia de los datos cuando los actualizamos.

### Ejemplo de uso

Si tenemos un sistema de inventario y deseamos actualizar la cantidad de un producto:

```js
fetch('https://api.tienda.com/productos/123', {
  method: 'PATCH',
  headers: {
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
    cantidad: 20
  }),
})
  .then(response => response.json())
  .then(data => console.log(data))
  .catch(error => console.error('Error:', error));
```

## ¿Qué es el código dinámico?

El código dinámico es código que se ejecuta o genera en tiempo de ejecución, en lugar de estar completamente definido durante el tiempo de desarrollo. Puede ser generado y ejecutado en función de condiciones, entradas del usuario u otros factores. 

En el contexto de ***React***, se refiere a la generación o ejecución de código de manera dinámica, lo que a menudo implica renderizar componentes o ejecutar funciones en respuesta a cambios en el estado o props.

### Beneficios

- Flexibilidad: Permite adaptar el comportamiento del programa a diferentes situaciones sin necesidad de reescribir el código.
  
- Optimización: Se puede generar solo el código que necesitamos para situaciones específicas, reduciendo la carga y mejorando el rendimiento.

- Interfaz reactiva: Si usamos React, permite que la interfaz de usuario se ajuste automáticamente según las entradas del usuario, eventos o cambios en los datos, generando contenido o comportamientos específicos en tiempo de ejecución.


En ese sentido, usaremos código dinámico cuando necesitemos ejecutar acciones basadas en condiciones variables. Es común en escenarios donde la UI tiene que responder de manera flexible a las acciones del usuario, como generar componentes dinámicos basados en datos externos, o modificar el layout de la página según las selecciones del usuario. 

Si hacemos un uso adecuado del código dinámico, posibilitará que nuestra aplicación sea más flexible y adaptable a diferentes contextos, entradas o situaciones. También nos permite reducir la repetición de código estático y reutilizar más lógicamente el código.

### Ejemplo de uso

Imaginemos que estamos creando un formulario dinámico que cambia dependiendo de la selección de un usuario:

```js
const generarFormulario = (tipoUsuario) => {
  if (tipoUsuario === 'admin') {
    return '<form>Formulario para administrador</form>';
  } else {
    return '<form>Formulario para usuario regular</form>';
  }
};

const tipoUsuario = 'admin';
document.body.innerHTML = generarFormulario(tipoUsuario);
```

En este ejemplo, el código dinámico genera un formulario diferente según el tipo de usuario seleccionado.





