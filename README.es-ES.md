

# Generador de Módulos Vuex (VMG)

`VMG` te permite crear un módulo de `vuex` fácilmente.

Ver [Todas las implementaciones](https://github.com/abdullah/vuex-module-generator/blob/master/example-vmg-modules). 

Ver [Ejemplo de Cliente](https://abdullah.github.io/vuex-module-generator/).  

### Tipos de módulos admitidos

* Clonar
* Crud
* Exportar
* Importar
* Mover
* Ordenar

## Motivación

La mayoría de las aplicaciones web contienen acciones CRUD. Vuex u otras bibliotecas de gestión de estado como `redux` implementan `stores` (almacenes) que manejan acciones CRUD.
Según algunos patrones de almacén, cada módulo debe contener las propiedades `isLoading`, `isLoaded`, `data` y `errors` en su propio estado; por lo tanto, el estado de un módulo puede implementarse así:

```javascript
const customerState = {
  list: {
    isLoading: false,
    isLoaded: false,
    data: [],
    errors: {}
  }
};
```

Por supuesto, deben existir otros miembros del módulo como `type`, `actions` y `mutations`. Consulta el [módulo de vuex](https://github.com/abdullah/vuex-module-generator/blob/master/example-module-patterns/example-module.js) completo según el patrón de módulo.

Este módulo contiene el estado `list` con las propiedades `isLoading`, `isLoaded`, `data` y `errors`. Cuando se llama a la acción `fetchCustomer`, estos estados cambiarán según tres tipos de acción.

  * `INDEX.REQUEST`, establece `isLoading` en true, lo que significa que la lista está siendo obtenida
  * `INDEX.SUCCESS`, establece `isLoading` en false, `isLoaded` en true y `data` con `payload.data`, lo que significa que la lista se ha obtenido y no hubo problemas durante el proceso
  * `INDEX.FAILURE`, establece `isLoading` en false, `isLoaded` en false, `data`: array vacío (porque es una lista), lo que significa que ocurrió un error y falló

Finalmente, el desarrollador puede utilizar estos diferentes estados del módulo en distintos casos. Por ejemplo, el estado `isLoading` puede usarse en una lista para mostrar un indicador o `error` que puede usarse para mostrar un componente de error.

El propósito de `VMG` es reducir las líneas de código y facilitar el desarrollo.

## Casos de uso

* Si tienes una aplicación grande que contiene acciones **CRUD** en cada página/módulo/componente.
* Si quieres controlar estados **async** (asincrónicos).
* Si quieres establecer una regla que limite las acciones **CRUD**.

## Uso

Importa los miembros del generador.

```
import { createCrudActions, createCrudActionTypes, createCrudMutation, createCrudState } from 'vuex-module-generator';
```

**`createCrudState`** devuelve un objeto que contiene las propiedades `list`, `active`, `creating`, `updating`, `destroying`.
Estas propiedades contienen algunas subpropiedades. Consulta el [estado CRUD](https://github.com/Vispera/vuex-module-generator/blob/master/src/state/crud.js) .

**`createCrudActions`** devuelve métodos CRUD para gestionar recursos como `index`, `show`, `create`, etc.
Consulta las [acciones CRUD](https://github.com/Vispera/vuex-module-generator/blob/master/src/action/crud.js) .


**`createCrudActionTypes`** devuelve tipos de acción que serán utilizados por `createCrudActions`.

**`createCrudMutation`** devuelve funciones que manejan las mutaciones de estado `CRUD`. Consulta las [mutaciones CRUD](https://github.com/Vispera/vuex-module-generator/blob/master/src/mutations/crud.js) .


# Ejemplo completo

**Nota**: Este ejemplo puede usarse para otros miembros de `VMG`.

```javascript
/* eslint-disable no-param-reassign */
import { createCrudActions, createCrudActionTypes, createCrudMutation, createCrudState } from 'vuex-module-generator';

export const types = {
  ...createCrudActionTypes('MODULE_NAME')
};

export const actions = createCrudActions(types);

export default {
  state: { ...createCrudState() },
  mutations: { ...createCrudMutation(types) },
  actions: {
    async fetchSomeResource({ commit }) {
      commit(actions.index.request());
      try {
        const res = await asyncSomeResourceAction();
        const { data, meta } = res.data;
        commit(actions.index.success({ data }));
        return { data, meta };
      } catch (error) {
        commit(actions.index.failure(error));
        return Promise.reject(error);
      }
    }
  }
};
```


Créditos

Gracias a [Altay Aydemir](https://github.com/altayaydemir), fue mi desarrollador anterior que escribió esta fábrica para redux, yo la he implementado para vuex. Eso es todo :)
