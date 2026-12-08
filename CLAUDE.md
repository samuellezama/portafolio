# portafolio

El **portafolio de proyectos web**: sitio estático con una portada (`index.html`) que enlaza a varios proyectos de práctica, cada uno en su carpeta.

## Cómo se reparte el trabajo

La sesión principal (Opus) **piensa y orquesta**: entiende lo que pide el usuario, decide el plan, delega, revisa los resultados y se encarga de commits y pull requests.

- **Explore** (Haiku, solo lectura): úsalo para leer el proyecto antes de decidir un cambio. Puedes lanzar varios en paralelo para preguntas independientes.
- **programador** (Sonnet): úsalo para escribir el código una vez decidido el plan. Pásale los archivos y líneas que encontró Explore y qué debe hacer el cambio.

Flujo habitual: Explore → plan (Opus) → programador → revisión del diff (Opus) → commit en una rama, pull request y aviso al usuario.

Para cambios muy pequeños (una línea, un texto) la sesión principal puede hacerlos directamente sin delegar.

## Convenciones
- Código y textos en español.
- Cada cambio va en una rama propia con pull request; se integra a `main` solo cuando el usuario lo aprueba.
