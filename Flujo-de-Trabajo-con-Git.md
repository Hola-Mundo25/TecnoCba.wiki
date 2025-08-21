# Flujo de Trabajo con Git

Este es el flujo oficial del equipo para contribuir al código.

## Ramas
- `main`: Versión estable y en producción.
- `develop`: Versión de desarrollo donde se integran las features.
- `feature/nombre-tarea`: Ramas para desarrollar nuevas funcionalidades.

## Pasos para trabajar en una tarea

1. **Sincronizar repo local:** `git pull origin develop`
2. **Crear rama de la feature:** `git checkout -b feature/nombre-tarea`
3. **Trabajar y hacer commits:** `git add .` && `git commit -m "mensaje"`
4. **Subir la rama:** `git push origin feature/nombre-tarea`
5. **Crear un Pull Request (PR)** desde `feature/...` hacia `develop`.
6. **Esperar la revisión y aprobación** de al menos un compañero.
7. **Merge** del PR por el Scrum Master o el revisor.