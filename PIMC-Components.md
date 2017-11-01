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

```
<pimc-listado nombre="palabrasClaves" listado="palabrasClavesArray" csv-string="datosPrincipales.contenido.palabrasClaves" reportar-cambio="cambioDatoPrincipal()" tipo>

```