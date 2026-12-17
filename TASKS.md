# Entrega da skill

## Escopo

Criar uma skill reutilizável para páginas de oferta, instalá-la no catálogo global do Codex e publicar o pacote no GitHub com instruções de uso e licença MIT.

## Decisões

- Procedimento independente de framework e domínio de negócio.
- Conteúdo generalizado com exemplo fictício, sem dependência de arquivos privados.
- Catálogo global do Codex como instalação inicial.
- Repositório público dedicado e licença MIT para permitir reutilização.

## Tarefas

| Tarefa | Executor | Estado | Evidência |
|---|---|---|---|
| Extrair requisitos e lições da experiência | DevSquad PO | PASS | Histórias e casos incorporados em references/aceite.md |
| Escrever skill e metadados de descoberta | Codex | PASS | SKILL.md e agents/openai.yaml |
| Validar estrutura e revisar comportamento | Codex e revisor | PASS | quick_validate.py retornou “Skill is valid!”; referências e metadados conferidos; revisão independente aprovou teste de mesa do sistema de reservas |
| Publicar e conferir acesso público | Codex | NÃO VERIFICADO | Publicação pendente |

## Limites da validação

Validação estrutural e teste de mesa realizados em 2026-12-17. A criação completa de uma página em outro sistema e a descoberta automática em outros agentes permanecem NÃO VERIFICADO.
