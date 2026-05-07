# KLYP — Página web lista para GitHub Pages

Este paquete contiene la página web estática de KLYP lista para publicar en GitHub Pages.

## Estructura

```text
klyp-digital-marketing/
├── index.html
├── .nojekyll
└── assets/
    └── logo-klyp.png
```

## URL recomendada

Nombre recomendado para el repositorio:

```text
klyp-digital-marketing
```

URL pública gratuita esperada después de activar GitHub Pages:

```text
https://TU_USUARIO.github.io/klyp-digital-marketing/
```

También puedes usar el nombre que propusiste:

```text
digitalmarketing_klyp
```

En ese caso, la URL quedaría así:

```text
https://TU_USUARIO.github.io/digitalmarketing_klyp/
```

## Pasos para publicar

1. Crea un repositorio en GitHub.
2. Sube `index.html`, `.nojekyll` y la carpeta `assets`.
3. Entra a **Settings > Pages**.
4. En **Build and deployment**, selecciona:
   - Source: Deploy from a branch
   - Branch: main
   - Folder: /root
5. Guarda los cambios.
6. GitHub generará la URL pública.

## Cambios aplicados

- Se reemplazó el logo externo por un archivo local: `assets/logo-klyp.png`.
- Se corrigieron los enlaces del logo para navegar dentro de la misma página.
- Se agregó `id="inicio"` para que el logo y los enlaces puedan volver al inicio.
- Se corrigió el JavaScript de scroll suave para evitar errores con enlaces vacíos.
- Se agregaron campos `name` al formulario para facilitar una futura conexión con Formspree, EmailJS, Google Sheets o backend propio.
- Se agregó `.nojekyll` para evitar problemas de procesamiento en GitHub Pages.

## Nota sobre el formulario

El formulario actualmente muestra una confirmación visual local. Para recibir solicitudes reales, conecta el formulario con un servicio externo o backend.
