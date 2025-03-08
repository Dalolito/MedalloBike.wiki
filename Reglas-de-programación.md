# Reglas del Repositorio

## Flujo de Trabajo

1. **Creación de Ramas**  
   - Cada desarrollador debe trabajar en una rama cuyo nombre siga el formato:  
     **`nombre-desarrollador/referencia-funcionalidad`**.  
     Ejemplo: `juan/implementar-login`.  
   - El nombre de la rama debe reflejar claramente la funcionalidad en la que se está trabajando, basándose en las tareas asignadas en el **Backlog del Proyecto**.

2. **Pull Requests (PR)**  
   - Una vez finalizado el trabajo, se debe crear un **Pull Request (PR)** hacia la rama `develop`.  
   - El PR debe incluir una descripción clara de los cambios realizados y cualquier información relevante para la revisión.  
   - El arquitecto revisará el código, verificará que no haya conflictos de merge y aprobará el PR si cumple con los estándares establecidos.

3. **Estándares de Código**  
   - Todo el código subido debe cumplir con el estándar de **Laravel Pint**.  
   - Si el código no cumple con este estándar, **GitHub Actions** bloqueará la subida y devolverá un error.  
   - Asegúrate de ejecutar Laravel Pint localmente antes de subir tus cambios para evitar inconvenientes.

4. **Backlog y Asignaciones**  
   - Cada desarrollador tendrá asignadas las funcionalidades que debe implementar en el **Backlog del Proyecto**.  
   - Estas tareas estarán asociadas a un nombre clave que debe utilizarse en el nombre de la rama para mantener la trazabilidad.

# Reglas para Controladores

## Buenas Prácticas en Controladores

1. **Tipado de Funciones**  
   - Todas las funciones del controlador deben tener definidos los **tipados de las variables de entrada y salida**.  
   - Ejemplo:  
     ```php
     public function show(int $id): View
     {
         // Lógica de la función
     }
     ```

2. **Paso de Datos a Vistas**  
   - Para pasar datos o variables a una vista, se debe usar un **arreglo asociativo** llamado `viewData` con los campos que se desean enviar.  
   - Utiliza el método `with` en el `return`. Ejemplo:  
     ```php
     $viewData = [];
     $viewData['field'] = 'data';

     return view('view.name')->with('viewData', $viewData);
     ```

3. **Tipado de Respuestas Específicas**  
   - Para tipar la salida de una ruta, por ejemplo, se debe importar en la cabecera:  
     ```php
     use Illuminate\Http\RedirectResponse;
     ```  
   - Luego, en el tipado de salida, se debe indicar `RedirectResponse`. Ejemplo:  
     ```php
     public function redirect(): RedirectResponse
     {
         return redirect()->route('route.name');
     }
     ```

4. **Responsabilidad del Controlador**  
   - El controlador debe funcionar **únicamente como un intermediario** entre la vista y las demás aplicaciones.  
   - Acciones como consultas MySQL o verificación de datos **no deben realizarse directamente en el controlador**. Estas acciones deben llamarse desde el controlador, pero implementarse en otros componentes (por ejemplo, modelos o requests).

5. **Llamado Estándar de Vistas**  
   - La forma estándar para llamar una vista en este proyecto es:  
     ```php
     return view('view.name');
     ```
# Reglas para Modelos

## Buenas Prácticas en Modelos

1. **Relación con Tablas**  
   - Todas las tablas en la base de datos deben tener un **modelo relacionado**.  
   - El modelo debe representar fielmente la estructura y lógica de la tabla correspondiente.

2. **Documentación de Atributos**  
   - Al principio de la clase modelo, se debe incluir un comentario que describa todos los atributos y su significado. Ejemplo:  
     ```php
     /**
      * PRODUCT ATTRIBUTES
      * $this->attributes['id'] - int - contiene la clave primaria del producto
      * $this->attributes['title'] - string - contiene el título del producto
      * $this->attributes['description'] - string - contiene la descripción del producto
      */
     ```

3. **Uso de `$fillable`**  
   - El modelo debe contar con una variable `protected $fillable` para definir los campos que pueden ser asignados masivamente. Ejemplo:  
     ```php
     protected $fillable = [
         'title',
         'description',
     ];
     ```

4. **Funciones GET y SET**  
   - Todos los atributos del modelo deben contar con una función **GET** y **SET**, excepto aquellos a los que se les asigna un valor automáticamente en la base de datos (por ejemplo, `id`). Ejemplo:  
     ```php
     public function getTitle(): string
     {
         return $this->attributes['title'];
     }

     public function setTitle(string $title): void
     {
         $this->attributes['title'] = $title;
     }
     ```
# Reglas para las Rutas

## Buenas Prácticas en la Definición de Rutas

1. **Formato de Rutas**  
   - Las rutas deben seguir el formato **string** para definir el controlador y el método. Ejemplo:  
     ```php
     Route::get('/', 'App\Http\Controllers\HomeController@index')->name('home.index');
     ```

2. **Evitar Repetición de Código**  
   - Para evitar repetir código, se recomienda almacenar en una variable **string** la parte de la ruta que se repita en varias rutas. Ejemplo:  
     ```php
     $controllerRoute = 'App\Http\Controllers\HomeController';
     Route::get('/', $controllerRoute . '@index')->name('home.index');
     ```

3. **Responsabilidad del Archivo de Rutas**  
   - El archivo de rutas **solo debe encargarse del nombramiento de la ruta**.  
   - No debe realizar funciones adicionales como pasar variables o ejecutar lógica.

4. **Rutas para Eliminación**  
   - Las rutas que lleven a un controlador con la función de eliminar (por ejemplo, `delete`) deben usar el método **`delete`**. Ejemplo:  
     ```php
     Route::delete('/delete/{id}', 'App\Http\Controllers\ProductController@delete')->name('product.delete');
     ```

5. **Rutas para Formularios**  
   - Las rutas que vengan de formularios (por ejemplo, una ruta que lleve a un controlador `save`) deben usar el método **`post`**. Ejemplo:  
     ```php
     Route::post('/save', 'App\Http\Controllers\ProductController@save')->name('product.save');
     ```



