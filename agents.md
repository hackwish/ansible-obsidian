# Agent Configuration for ansible-obsidian

## Role Developer Agent
- Responsibility: Mantener el rol `obsidian`, actualizar tareas, handlers, templates y defaults.
- Triggers: Cambios en `tasks/`, `defaults/`, `meta/`, `vars/`.
- Tools: `ansible-lint`, `yamllint`, `ansible-playbook`.

## Test Agent
- Responsibility: Ejecutar pruebas de integración locales y validar el rol.
- Triggers: PRs, cambios en `tests/`, cambios en el rol.
- Tools: `ansible-playbook`, `ansible-lint`, `molecule`

## Release Agent
- Responsibility: Gestionar versiones semánticas, changelog y publicación.
- Triggers: Etiquetas `v*`, merges a `main`.
- Tools: `semantic-release`, `conventional commits`
