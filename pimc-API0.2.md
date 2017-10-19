# API para la base de datos de la aplicación PIMC.
Esta página contiene la información de como acceder a la base de datos desde nuestra RESTfull API en desarrollo. Esta API aún se encuentra en estado beta y por eso puede que la información que se encuentra acá pueda variar en el futuro. 

## Listado Elementos Relacionales Principales
1. Actividades
2. Archivos
1. Documentos
4. Embarcaciones
5. EmbarcacionesRutas
6. Eventos
7. Instituciones
8. Lugares
9. Personajes
10. Territorios

## Listado de operaciones API0.2
1. Consultar
2. ConsultarTodos
3. Insertar
4. Modificar
5. Eliminar

### Consultar
Esta operación permite consultar una entrada unica dentro de un elemento relacional especifico. La consulta espera un elemento relacional y un parametro enviado por método GET que contiene el elementoID en la base de datos.

`/PIMC0.2/Consulta/<elemento_relacional>  (GET con id Elemento Relacional)`

### ConsultarTodos
Permite consultar todos los elementos de la base de datos de un elemento relacional especifico. Addicionalmente permite realizar filtros a los resultados. Si el valor enviado es numerico (entero o float), se filtrará por el valor específico. Pero si es una cadena, se filtrará por similitud (LIKE %...%). 

`/PIMC0.2/ConsultarTodo/<elemento_relacional> (GET con valores para filtrar`

### Insertar
Permite agregar una nueva entrada a la base de datos. Esta función revisa que los parámetros enviados si sean campos de la base de datos.

`/PIMC0.2/Insertar/<elemento_relacional> (GET/POST con valores a insertar`

### Modificar
Dado un id de un elemento relacional, se modifican las columnas que sean enviadas adicionalmente a la consulta. 

`/PIMC0.2/Modificar/<elemento_relacional> (POST con elemento relacional ID y valores a modificar`

### Eliminar
Elimina una entrada dentro de la base de datos dado un elemento relacional ID

`/PIMC0.2/Eliminar/<elemento_relacional> (DELETE con elemento relacional ID`

 