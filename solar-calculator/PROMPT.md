# Prompt base: calculadora solar con Suntropy

Copia el bloque y pégalo en tu agente de programación (Claude Code, Codex, Cursor, Windsurf,
Lovable, Bolt, v0, Replit…) **dentro del proyecto de tu web**. Cambia lo que va entre `< >`.

```text
Quiero añadir a mi web una calculadora solar conectada con Suntropy (cálculo de la instalación,
kits y precios de mi cuenta, y los leads entrando en Suntropy).

Antes de escribir código, lee la skill completa y síguela al pie de la letra:
https://github.com/enerlence/skills/tree/main/solar-calculator
(empieza por SKILL.md; las referencias están en references/. Si no puedes navegar, descarga
https://raw.githubusercontent.com/enerlence/skills/main/solar-calculator/SKILL.md y cada
archivo que cite).

Mi web: <dominio, p. ej. www.misolar.es>
Dónde la quiero: <página o sección, p. ej. una página nueva /calculadora enlazada en el menú>
Idioma y país: <p. ej. español, España>
Qué tipo de calculadora: <solo fotovoltaica | fotovoltaica con baterías | solo baterías>

Integra la calculadora en el código y el diseño de mi web, con su tecnología actual (nada de
iframes). La clave de Suntropy nunca puede llegar al navegador. Consígueme la clave con el login
por navegador que explica la skill; no me pidas contraseñas. Al terminar, pasa la comprobación
final de la skill y explícame qué has cambiado, cuántas peticiones correctas hace una estimación con y sin envío del contacto, cuánto saldo compartido consume y cuándo se descuenta 1 sol al confirmar el desbloqueo del editor y cómo poner la clave
en producción.
```

## Instalar la skill (Claude Code, Codex, Cursor y otros agentes con skills)

```bash
# En la carpeta de tu web
git clone --depth 1 https://github.com/enerlence/skills /tmp/enerlence-skills
mkdir -p .claude/skills && cp -r /tmp/enerlence-skills/solar-calculator .claude/skills/
# Codex / otros: cópiala en .agents/skills/ (o la carpeta de skills de tu agente)
```

Después basta con pedir: «Añade a mi web una calculadora solar con Suntropy».
