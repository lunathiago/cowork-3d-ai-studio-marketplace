# Cowork 3D AI Studio Marketplace

Wrapper do skill **3D AI Studio API** original ([t4ai-workshops/3d-ai-studio-api-skill](https://github.com/t4ai-workshops/3d-ai-studio-api-skill)) na estrutura de marketplace que o Cowork (Claude desktop app) sabe carregar.

## Estrutura

- `.claude-plugin/marketplace.json` — metadados da marketplace
- `plugins/3d-ai-studio-api/` — plugin envelopando a skill
  - `.claude-plugin/plugin.json` — metadados do plugin
  - `skills/3d-ai-studio-api/` — skill original (`SKILL.md`, `scripts/`, `references/`)

## Configuração

Coloque sua bearer token em `plugins/3d-ai-studio-api/skills/3d-ai-studio-api/.env`:

    3D_AI_STUDIO_API_KEY=sua_chave_aqui
