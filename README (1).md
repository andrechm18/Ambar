# Ambár 🌾

Descubre el impacto ambiental real de los productos cotidianos del supermercado: rápido, visual y riguroso.

## Qué hace

- Compara 23 productos por **huella de carbono** (kg CO₂e/kg), **uso de suelo** (m²/kg) y **uso de agua** (L/kg).
- Nota de **A a E** según las emisiones de carbono.
- **Cesta** con cantidades en gramos, totales y equivalencia en km de coche.
- Búsqueda, filtro por categoría y orden por impacto.
- Modo claro/oscuro y diseño adaptable a móvil.

## Cómo usarlo

No necesita instalación ni dependencias. Abre `index.html` en tu navegador.

Para publicarlo gratis con GitHub Pages: *Settings → Pages → Deploy from a branch → `main` / root*.

## Datos y rigor

Medias globales de Poore y Nemecek (2018), *Reducing food's environmental impacts through producers and consumers*, *Science*, vía [Our World in Data](https://ourworldindata.org/environmental-impacts-of-food).

Son valores de referencia aproximados: el impacto real varía según el país, el método de cultivo y el transporte. Antes de difundir la app, contrasta las cifras de la tabla `D` de `index.html` con la fuente original.

## Cómo ampliar

Cada producto es una fila en el array `D` de `index.html`:

```js
["Nombre", "Categoría", kgCO2e_por_kg, m2_suelo_por_kg, litros_agua_por_kg]
```

## Ideas siguientes

- Escáner de código de barras con Open Food Facts.
- Comparador de dos productos lado a lado.
- Alternativas más sostenibles para cada producto.
- Añadir transporte y embalaje.

## Licencia

MIT
