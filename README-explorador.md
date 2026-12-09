# Explorador de Elementos - NativeScript + Angular

Aplicación móvil hecha con **NativeScript** y **Angular** para buscar, organizar y revisar pequeños elementos o pendientes por categoría, probando listas dinámicas, gestos táctiles, validaciones y navegación entre pantallas.

\---

## Estructura del proyecto

Los archivos principales agregados para esta funcionalidad están repartidos así:

```text
src/
├── app/
│   ├── services/
│   │   └── catalogo.service.ts              # Manejo de datos en memoria, filtro y nuevos ítems
│   ├── directives/
│   │   └── texto-minimo.directive.ts        # Directiva de validación personalizada para formularios
│   └── explorador/
│       ├── explorador.component.ts          # Lógica de búsqueda, gestos, animación, action y toast
│       ├── explorador.component.html        # Vista con TextField, ListView, FlexboxLayout y PullToRefresh
│       ├── detalle-item.component.ts        # Lógica para cargar un elemento según su id
│       └── detalle-item.component.html      # Vista de detalle con botón de regreso
└── App\_Resources/
    └── Android/src/main/res/drawable-nodpi/
        └── splash\_screen.xml                # Configuración de la pantalla de inicio en Android
```

\---

## Cómo funciona cada parte

### 1\. El servicio de datos (`catalogo.service.ts`)

Es el lugar donde vive la lista de elementos (`ElementoItem`) con su `id`, `nombre`, `categoria` y `notas`.

* **`listar()` y `buscar(texto)`:** Devuelven todos los elementos o filtran por coincidencia en el nombre o la categoría sin importar mayúsculas.
* **`obtenerPorId(id)`:** Busca un elemento puntual cuando entras a su vista de detalle.
* **`agregarNuevo()`:** Toma un elemento adicional de respaldo y lo inserta al inicio del arreglo cada vez que refrescas la lista deslizando hacia abajo.
* **`actualizarCategoria(id, categoria)`:** Cambia la categoría de un elemento existente cuando la eliges desde el menú desplegable.

### 2\. La validación personalizada (`texto-minimo.directive.ts`)

Es una directiva de Angular (`\[textoMinimo]`) conectada a `NG\_VALIDATORS`:

* Revisa cuántos caracteres escribió el usuario en el campo de texto.
* Si escribe menos del mínimo configurado (por ejemplo, 2 caracteres), devuelve un error de validación para que la pantalla muestre un aviso debajo del campo.

### 3\. La pantalla principal (`explorador.component.ts` y `.html`)

Aquí es donde ocurre casi toda la interacción:

* **Búsqueda con `\[(ngModel)]`:** El `TextField` está enlazado en doble vía a `terminoBusqueda` y llama a `onBuscar()` conforme vas escribiendo.
* **Listado con `ListView` y `FlexboxLayout`:** Cada fila se dibuja usando un `FlexboxLayout` para alinear a la izquierda el nombre y la categoría del elemento, y a la derecha el botón para cambiar su categoría.
* **Navegación con `RouterExtensions`:** Al tocar una fila (`itemTap`), `onItemTap` redirige hacia `/explorador/detalle/:id`.
* **Actualizar deslizando (`PullToRefresh`):** Al hacer *pull to refresh* sobre la lista, se agrega un elemento nuevo desde el servicio, se detiene el indicador de carga y aparece un aviso corto.
* **Cambio de categoría con `action` y notificación `Toasty`:** Al tocar el botón de categoría en una fila, se abre un diálogo nativo de opciones (`Estudio`, `Hogar`, `Código`, `Personal`); al elegir una, se actualiza el objeto y sale un *toast* confirmando el cambio.
* **Gestos y animación:** El ícono superior detecta doble toque (`doubleTap`) para lanzar un mensaje en pantalla y al tocarlo (`tap`) ejecuta una animación de rotación de 360 grados usando `@ViewChild`.

### 4\. La vista de detalle (`detalle-item.component.ts` y `.html`)

Lee el parámetro `id` de la ruta con `ActivatedRoute`, pide los datos completos al `CatalogoService` y muestra el nombre, la categoría y las notas del elemento, junto con un botón para volver atrás (`router.back()`).

### 5\. Pantalla de bienvenida en Android (`splash\_screen.xml`)

Dentro de `App\_Resources/Android/src/main/res/drawable-nodpi/splash\_screen.xml` se define un `layer-list` con el color de fondo y el logotipo centrado para personalizar el arranque de la aplicación en Android.

\---

## Cómo ejecutar el proyecto

1. **Instalar dependencias:**

```bash
   npm install
   ```

2. **Correr en Android:**

```bash
   ns run android
   ```

3. **Correr en iOS (en macOS):**

```bash
   ns run ios
   ```

