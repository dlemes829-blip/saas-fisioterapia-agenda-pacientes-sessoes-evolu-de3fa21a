# GitHub ready

Projeto preparado pelo Agent Nexus para subir ao GitHub.

## Projeto

- Nome: SaaS fisioterapia agenda, pacientes, sessoes, evolucao
- ID: proj_saas-fisioterapia-agenda-pacientes-sessoes-evolu_46810450
- Visibilidade sugerida: public

## Segurança

- `.env`, `.env.*`, `node_modules`, builds e logs estao ignorados no Git.
- Use `.env.example` como referencia.
- Nao suba chaves reais em commits.

## Comandos manuais

```bash
git init
git add .
git commit -m "Initial Agent Nexus project"
gh repo create saas-fisioterapia-agenda-pacientes-sessoes-evolu --public --source . --remote origin --push
```
