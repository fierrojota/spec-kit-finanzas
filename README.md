# spec-kit-finanzas

App de finanzas personales construida con [Spec Kit](https://github.com/github/spec-kit) y Claude Code, con método: primero las reglas y las specs, después los tests y recién al final el código.

Es el repo de la serie de YouTube **[«Del prototipo a una app real»](https://www.youtube.com/playlist?list=PLfvJiH1vO9Jo)**, de [@fierrojota](https://www.youtube.com/@fierrojota).

> Todos los datos de este repo son ficticios. Si la usas, no pongas tus números reales en la IA.

## La app

Finanzas personales para un usuario, en pesos chilenos. Funciona por ciclo de sueldo (no por mes calendario) y reparte el ingreso con la regla 50-30-20.

## Qué hay en el repo

- `README.md`, `LICENSE` (MIT), `CHANGELOG.md`: de qué trata, qué puedes hacer con el código y cómo cambia.
- `.gitignore`, `.gitattributes`, `.editorconfig`: qué no se sube y un formato común en cualquier editor.
- `AGENTS.md` y `CLAUDE.md`: instrucciones para la IA. `CLAUDE.md` importa `AGENTS.md`.

## Cómo se construye

Constitución, spec, clarify, plan, tasks e implement, con Spec Kit. Cada historia de usuario es un slice que se construye con BDD y TDD, con dos paradas por slice para revisar.

## Requisitos

- [Claude Code](https://claude.com/claude-code)
- [Spec Kit](https://github.com/github/spec-kit) (`specify`)
- Node.js, pnpm y Docker

## Haz tuyo el proyecto

Haz un fork, cambia los principios de la constitución por los de tu app y construye con el método. Cuéntame cómo te fue en los comentarios del video.

## Licencia

[MIT](LICENSE)
