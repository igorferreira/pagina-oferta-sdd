# Página de Oferta com SDD

Skill em português para criar uma vitrine pública de qualquer sistema em `/oferta`, com proposta de valor, públicos, jornada, telas comentadas e ações reais.

O fluxo cobre descoberta, especificação, decisões técnicas, implementação integrada e verificação. A skill adapta o trabalho à stack e às regras do projeto. Subpáginas e galerias entram quando ajudam a explicar o produto.

## Instalar no Codex

Com GitHub CLI instalado, clone este repositório em uma pasta nova do catálogo de skills do usuário.

```bash
gh repo clone https://github.com/igorferreira/pagina-oferta-sdd "${CODEX_HOME:-$HOME/.codex}/skills/pagina-oferta-sdd"
```

Se a pasta já existir, preserve sua instalação e confira o conteúdo antes de atualizá-la. Abra uma nova sessão do Codex para carregar o catálogo atualizado.

## Usar em um projeto

```text
Use $pagina-oferta-sdd para criar a página /oferta deste sistema.
Leia o README, as regras de negócio e as telas existentes.
Apresente os públicos, a jornada, capturas comentadas e CTAs funcionais.
Siga o SDD e registre o que foi verificado.
```

Para atualizar uma oferta existente, peça a revisão das funcionalidades, capturas e afirmações comerciais. Para execução por equipe, acrescente “DevSquad” ao pedido em um ambiente com delegação disponível.

Em outros agentes que suportem skills em Markdown, instale a pasta conforme o mecanismo desse agente ou forneça o `SKILL.md` e sua referência como instruções. A descoberta automática depende do ambiente. A instalação foi preparada para Codex; outros ambientes precisam de validação própria.

## Conteúdo

- [SKILL.md](SKILL.md) contém o procedimento reutilizável.
- [Critérios de aceite](references/aceite.md) contém histórias, verificações e um exemplo fictício.
- [TASKS.md](TASKS.md) registra a entrega e suas evidências.

O pacote reúne orientações generalizadas de uma experiência de página de oferta. Não requer acesso ao projeto de origem. Capturas, marca e dados de cada sistema devem ser fornecidos ou produzidos no respectivo projeto.

Licença MIT. Consulte [LICENSE](LICENSE).
