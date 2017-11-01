

# pimcListado

Listados de palabras. Tiene tres possibles formatos, recibe un string con palabras separadas por comas.

| binding | descripcion |
| ------- | ----------- |
| nombre  | Nombre del listado |
| listado | array con las palabras |
| csvString | string con las palabras separadas por comas |
| ignorarPrimeroActivado |  Permite no mostrar el primer elemento. Esto es cuando el primer elemento se utiliza de manera diferente |
| volverPrincipalActivado | permite agregar un icono en cada palabra para poder volver cualquier elemento el primero |
| reportarCambio | funcion que se usa como callback cuando algo cambia en el listado |
| tipo | opcion entre barra, pipe y capsula (por defecto) |

Ejemplo:

```html

<pimc-listado 
  nombre="palabrasClaves" 
  listado="palabrasClavesArray" 
  csv-string="datosPrincipales.contenido.palabrasClaves" 
  reportar-cambio="cambioDatoPrincipal()">
</pimc-listado>

```

# pimcComentariosAnotaciones

lista de comentarios o anotaciones. Los elementos relacionales tienen una base de datos de comentarios o anotaciones. Todos estos manejan la misma estructura. Este componente permite create un bloque de comentarios y anotaciones. Utilice el servicio pimcComentarios para poder cargarNotas o guardarNotas. 

| binding | descripcion |
| ------- | ----------- |
| notas | lista de notas. Las notas son devueltas por el servicio pimcComentarios | 
| reportarCambio | callback para cuando hay un cambio de alguna anotacion |

ejemplo:

```html
<pimc-comentarios-anotaciones 
  notas="notas.notas" 
  reportar-cambio="notificarNotasCambios()">
</pimc-comentarios-anotaciones>
```
