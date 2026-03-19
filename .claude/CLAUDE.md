# CLAUDE.md - Instagram Automations

Projeto independente que utiliza o ecossistema Synkra AIOS para desenvolvimento.

---

## Como trabalhar neste projeto

**IMPORTANTE:** Trabalhe a partir do aios-template root (`cd ~/Desktop/aios-template && claude`).

Isso garante acesso completo ao ecossistema AIOS:
- Agents (`@dev`, `@qa`, `@architect`, `@pm`, `@po`, `@sm`, etc.)
- Squads (`copy-chief`, `mmos-squad`, `ds-factory`, etc.)
- Minds e clones (via `/mmos-squad:*`)
- Skills e tasks
- SYNAPSE context engine

Ao dizer "trabalha no Instagram_Automations", eu (Claude) entendo que:
1. Os arquivos ficam em `projects/Instagram_Automations/`
2. As regras do aios-template NÃO se aplicam a este projeto
3. O projeto tem autonomia própria (definida abaixo)

---

## Project Identity

- **Nome:** Instagram Automations
- **Tipo:** Automação / Bot
- **Plataforma:** Instagram
- **Repo:** Git independente dentro de `projects/Instagram_Automations/`

---

## Language

```json
{ "language": "portuguese" }
```

---

## Project Structure

```
Instagram_Automations/
├── .claude/          # Claude Code config
├── src/              # Source code
├── scripts/          # Automation scripts
├── config/           # Configuration files
├── docs/             # Project documentation
└── tests/            # Tests
```

---

## Conventions

### Git
- Conventional Commits: `feat:`, `fix:`, `docs:`, `chore:`
- Push direto permitido (NÃO precisa de @devops)

### Code
- TypeScript preferido, Python aceitável para scripts
- Sem credenciais hardcoded — usar .env
- Imports: use relativos ou absolutos conforme preferir

---

## Security

- NUNCA commitar credenciais do Instagram, tokens ou sessões
- Todos os secrets em `.env` (gitignored)
- Respeitar rate limiting para evitar bans

---

## O que NÃO se aplica (regras do framework)

- Story-Driven Development (opcional)
- Constitution do AIOS
- Agent Authority matrix (@devops exclusivo para push)
- IDS principles (REUSE > ADAPT > CREATE)
- Absolute imports only

**O AIOS é ferramenta deste projeto, não dono dele.**

---

*Instagram Automations — AIOS Ecosystem Project*
