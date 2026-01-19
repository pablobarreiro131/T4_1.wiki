# BarAPP

---

## Portada
- **Versión:** 1.0
- **Fecha:** 19/01/2026
- **Desarrollado por:** Pablo Barreiro Iglesias
- **Contacto:** pablobarreiro131@gmail.com

---

## Índice
1. [Portada](#Portada)

---
## Funcionamiento de la app

### 1. Ver Todos los Pedidos (Pantalla Principal)

Al abrir la aplicación verás todos los pedidos en formato de tickets:

- Cada ticket muestra el número de pedido, la mesa y los productos
- Toca cualquier ticket para ver el resumen completo
- Usa el botón "+" arriba a la derecha para crear un nuevo pedido

---

### 2. Crear un Nuevo Pedido

**Paso 1: Asignar Mesa**
- Escribe el nombre o número de la mesa (ejemplo: "Mesa 1")
- Este campo es obligatorio

**Paso 2: Añadir Productos**
- Toca el botón "Añadir Producto"
- Se abrirá la lista de productos disponibles
- Cuando vuelvas, verás los productos que seleccionaste

**Paso 3: Guardar**
- **"Ver Resumen"**: Muestra cómo quedará el pedido sin guardarlo
- **"Guardar Pedido"**: Crea el pedido definitivamente

**Importante:** Ambos botones están siempre activos. Si falta información (mesa o productos), verás un mensaje indicando qué falta.

---

### 3. Seleccionar Productos

En esta pantalla verás todos los productos disponibles organizados por categorías (Bebidas, Entrantes, Platos principales, Postres).

**Cómo añadir productos:**
- Toca el botón **"+"** para añadir una unidad
- Toca el botón **"-"** para quitar una unidad
- El número del centro muestra cuántas unidades llevas

**¡Atención!** Si reduces la cantidad a 0, el producto desaparece completamente del pedido.

**Diferencia importante:**
- **Productos diferentes**: Si tienes Coca Cola y Cerveza = 2 productos
- **Total de unidades**: Si tienes 5 Coca Colas y 3 Cervezas = 8 unidades

El botón "Añadir Producto" en la pantalla anterior muestra el número de productos diferentes (2), no las unidades totales (8).

---

### 4. Identificación de Pedidos y Mesas

**Número de Pedido:**
- Lo asigna automáticamente el sistema (#1, #2, #3...)
- No se puede cambiar
- Es único para cada pedido

**ID de Mesa:**
- Lo escribes tú (puede ser cualquier texto)
- Puedes usar el mismo nombre para varios pedidos
- Ejemplo: "Mesa 5" puede tener 3 pedidos diferentes (#1, #2, #3)

**¿Por qué varios pedidos en la misma mesa?**
- Primera ronda de bebidas → Pedido #1
- Más tarde piden comida → Pedido #2
- Después piden postres → Pedido #3

---

### 5. Guardar y Pérdida de Datos

**MUY IMPORTANTE:**

**Lo que SÍ se guarda (mientras la app está abierta):**
- Todos los pedidos que crees
- Los productos que selecciones (al tocar "Aceptar")

**Lo que NO se guarda (se PIERDE al cerrar la app):**
- Todos los pedidos creados
- Todo vuelve a cero cuando cierras y abres la aplicación

**Recomendaciones:**
- Si necesitas guardar un pedido importante, toma una captura de pantalla
- Completa siempre el pedido antes de salir de la pantalla
- Si sales sin tocar "Aceptar" en selección de productos, pierdes los cambios

---

### 6. Botones Siempre Activos

Los botones NO se desactivan cuando falta información. Esto es intencional.

**Ventaja:** Siempre puedes tocar el botón y el sistema te dice exactamente qué falta:
- "Debe asignar una mesa"
- "Debe añadir al menos un producto"
- "Debe asignar mesa y productos"

Es mejor recibir un mensaje claro que tener un botón gris sin explicación.

---

### 7. Resumen del Pedido

Esta pantalla muestra el pedido completo en formato de ticket de compra:

- Número de pedido y mesa en la parte superior
- Lista de productos con formato: "2x Coca Cola .......... 4.00€"
- Total del pedido al final
- Diseño con bordes dentados simulando papel de ticket

**Navegación:** Usa el botón de retroceso para volver a la pantalla anterior.


