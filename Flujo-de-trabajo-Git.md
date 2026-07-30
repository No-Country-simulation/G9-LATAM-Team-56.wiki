# Flujo de trabajo Git

Este repositorio sigue un flujo basado en ramas para organizar el trabajo del equipo.

## Diagrama del flujo

![Diagrama del flujo de Git: main, dev y ramas individuales](image-1.png)

## Estructura de ramas

- **`main`**: rama principal y estable. Contiene el código listo para producción. Nadie hace push directo aquí.
- **`dev`**: rama de integración. Aquí se juntan los avances de todo el equipo antes de pasar a `main`.
- **Ramas individuales locales**: cada integrante crea su propia rama a partir de `dev` para trabajar sin afectar al resto del equipo.

## Convención de nombres de ramas

`feature/nombre-integrante`

Ejemplo: `feature/cristian-paz`

## Flujo de trabajo paso a paso

1. Actualizar la rama `dev` local:

```bash
git checkout dev
git pull origin dev
```

2. Crear tu rama individual desde `dev`:

```bash
git checkout -b feature/tu-nombre
```

3. Trabajar y hacer commits en tu rama local:

```bash
git add .
git commit -m "Descripción del cambio"
```

4. Subir tu rama al repositorio remoto:

```bash
git push origin feature/tu-nombre
```

5. Abrir un **Pull Request** de tu rama hacia `dev`.
6. Tras revisión y aprobación del equipo, se hace merge a `dev`.
7. Cuando `dev` está estable, se hace merge de `dev` hacia `main`.

## ⚠️ Importante: mantener dev actualizado

Antes de crear tu rama individual o de seguir trabajando en una que ya tengas local, siempre haz:

```bash
git checkout dev
git pull origin dev
```

Esto es clave porque `dev` puede recibir cambios de otros integrantes que afectan la configuración base del proyecto (dependencias, configuración, etc.). Por ejemplo, se agregó la configuración de **Swagger/OpenAPI** para documentación automática de endpoints:

- Dependencia `springdoc-openapi` en el `pom.xml`
- Configuración en `application.properties`
- UI disponible en: `http://localhost:8080/swagger-ui.html`

Si no traes estos cambios antes de empezar a trabajar, tu rama puede quedar desactualizada y generar conflictos innecesarios al momento del merge.

> 💡 Tip: si ya tienes una rama local en progreso, trae los cambios de `dev` con `git merge dev` (o `git rebase dev`) para incorporarlos sin perder tu trabajo.

## Reglas del equipo

- No se hace push directo a `main` ni a `dev`.
- Todo cambio pasa por Pull Request y revisión de al menos un compañero.
- Cada integrante trabaja únicamente en su propia rama individual.
- Antes de codificar, verificar si hay cambios nuevos en `dev` (ej. dependencias o configuración) con `git pull origin dev`.
