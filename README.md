# Biblioteca de Componentes UI - PixelFlow

Este proyecto implementa una biblioteca de componentes UI con CSS avanzado y una demo realista tipo dashboard.

## Estructura

- demo/index.html → Página demo donde todos los componentes se usan en un escenario real.
- styles/styles.css → Archivo de estilos completo de la biblioteca.
- components/ → Componentes separados en archivos HTML y CSS:
  - buttons.html / buttons.css
  - cards.html / cards.css
  - forms.html / forms.css
  - modal.html / modal.css
  - tooltip.html / tooltip.css
  - alerts.html / alerts.css
  - accordion.html / accordion.css
  - navbar.html / navbar.css

## Uso

1. Importar el CSS principal:

```html
<link rel="stylesheet" href="styles/styles.css">
```

2. Copiar el HTML de los componentes necesarios desde `demo/index.html` o desde la carpeta `components/`.

3. Opcionalmente, importar solo los CSS de ciertos componentes desde `components/` si se desea una integración más modular.
