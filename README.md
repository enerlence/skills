# enerlence/skills

Agent skills para las APIs de la plataforma **Suntropy**. Cada carpeta es una skill autocontenida
con un `SKILL.md` que documenta un flujo de trabajo completo (endpoints, payloads, interpretación de
resultados y gotchas verificados contra el entorno real).

Están pensadas para agentes de codificación y asistentes (Claude Code, OpenCode, Codex, Alexandria…)
que consumen las APIs de Suntropy directamente por HTTP.

## Skills disponibles

| Skill | Descripción |
|---|---|
| [`billing-comparison`](billing-comparison/SKILL.md) | Comparativas de facturación de luz y gas: compara la factura actual de un cliente contra tarifas de comercializadoras, calcula el ahorro, persiste la comparativa y genera el enlace público de la propuesta. |

## Instalación

```bash
# Claude Code (proyecto)
cp -r billing-comparison .claude/skills/

# Claude Code (usuario, disponible en todos los proyectos)
cp -r billing-comparison ~/.claude/skills/

# Otros agentes (.agents/, .opencode/, .codex/)
cp -r billing-comparison .agents/skills/
```

## Autenticación

Todas las skills asumen un JWT de Suntropy en la cabecera `Authorization: Bearer <jwt>`. Si tienes
la CLI instalada, el token vive en `~/.suntropy/config.json`:

```bash
TOKEN=$(jq -r '.profiles.default.token' ~/.suntropy/config.json)
```

| Entorno | Base URL |
|---|---|
| prod | `https://api.enerlence.com` |
| dev | `https://api-dev.suntropy.domain.eu.axebow.cloud` |

Cada microservicio se enruta por path: `/billing`, `/energy-crm`, `/solar`, `/security`, `/periods`,
`/profiles`, `/templates`.

## Repos relacionados

- [`enerlence/suntropy-cli-skills`](https://github.com/enerlence/suntropy-cli-skills) — skills de la
  CLI `@enerlence/suntropy-cli` (estudios solares, inventario, configuración de tenant).
