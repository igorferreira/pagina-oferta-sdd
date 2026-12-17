---
name: pagina-oferta-sdd
description: Criar ou atualizar a página pública /oferta de um sistema usando SDD, com proposta de valor, públicos, jornada, telas comentadas, CTAs e compartilhamento. Use quando o usuário pedir uma vitrine explicativa do produto ou repetir essa experiência em outro projeto.
---

# Página de oferta de um sistema

Entregue uma vitrine pública que permita entender o sistema, avaliar suas telas e seguir para uma ação existente. Adapte conteúdo, identidade e implementação ao projeto. Use português por padrão quando essa for a língua do produto.

## 1. Descobrir e especificar

Leia as instruções do repositório, README, visão de produto, histórias, regras de negócio, decisões de arquitetura e identidade visual pertinentes. Confira rotas, funcionalidades e assets atuais. Investigue conflitos entre documentação e implementação antes de escrever promessas.

Registre no formato SDD já adotado pelo projeto um briefing com público, problema, resultado esperado, jornada, CTA principal, funcionalidades disponíveis, recursos futuros e restrições comerciais. Pergunte apenas o que bloquear uma decisão relevante. Trate hipóteses como hipóteses e mantenha termos comerciais pendentes explícitos.

Associe cada afirmação importante à sua fonte e ao estado observado. Use uma matriz curta de afirmação, fonte, disponibilidade e seção da página. A visão aprovada do produto orienta o conteúdo; a execução observada determina o que pode ser anunciado como disponível.

Antes de implementar, defina histórias com aceite observável. Cubra acesso anônimo, entendimento da proposta, exploração da jornada, telas comentadas, CTA funcional e navegação acessível. Inclua casos de imagem ausente e rota inválida quando houver galeria ou subpáginas. Há exemplos em [references/aceite.md](references/aceite.md).

Registre tarefas, executor e evidências em `TASKS.md` ou no controle canônico existente. Documente decisões relevantes no local de ADRs do projeto. Uma escolha já coberta por ADR pode ser referenciada. Respeite a estratégia de branches local.

Se o usuário solicitar DevSquad ou delegação, o PO especifica, o arquiteto resolve integração e decisões, e o Tech Lead distribui responsabilidades. Paralelize somente tarefas independentes, com posse explícita de arquivos. QA verifica os critérios e o revisor avalia a entrega. Se delegação estiver indisponível, execute essas responsabilidades na mesma sessão e informe essa limitação.

## 2. Compor a oferta

Organize o conteúdo conforme a jornada de decisão do visitante.

- Abertura com nome do produto, problema resolvido, resultado concreto e CTA principal.
- Públicos atendidos, benefícios e disponibilidade de cada canal.
- Jornada resumida com etapas compreensíveis e responsabilidades relevantes.
- Telas comentadas explicando o que o usuário faz e qual benefício obtém.
- Condições ou limitações necessárias à decisão e próximo passo real.

Crie `/oferta/:slug` quando uma etapa precisar de aprofundamento. Quantidade de públicos, etapas e páginas depende do sistema. Uma página única pode conter toda a explicação de um produto pequeno.

Nos detalhes, use título, explicação, participantes, regras pertinentes, telas e retorno à visão geral. Navegação entre etapas é útil quando houver sequência. Acrescente FAQ, preços ou depoimentos somente com conteúdo necessário e verificável. Não invente métricas, clientes, descontos, garantias ou disponibilidade.

CTAs devem levar a destinos existentes, como acesso, cadastro, demonstração ou contato autorizado. Se houver sessão, adapte a ação ao estado do usuário sem exigir login para ler a oferta. Preserve o comportamento vigente da rota raiz e dos acessos operacionais, salvo mudança solicitada.

## 3. Preparar telas e visual

Reutilize componentes, tokens e assets do projeto. Dê à apresentação espaço adequado para desktop e celular, mesmo que o aplicativo operacional use outro container.

Capture telas reais da aplicação com dados sintéticos e contexto reproduzível. Registre rota, ambiente, estado necessário e revisão correspondente. Remova informações privadas da origem da captura, incluindo dados pessoais, valores internos e credenciais.

Cada imagem deve ter título, legenda explicativa, texto alternativo e origem identificável. Use rótulos claros como “Tela real — demonstração” e “Protótipo conceitual”. Renderizações ilustrativas nunca servem como prova de funcionalidade implementada.

Publique somente os assets preparados para divulgação. Não disponibilize diretórios de uploads privados. Use dimensões e formatos adequados e carregamento adiado para imagens fora da primeira dobra. Mantenha texto útil quando uma imagem falhar.

Se a leitura exigir ampliação, reutilize o diálogo acessível existente. Verifique nome acessível, foco inicial, contenção do foco, fechamento por Escape e retorno ao acionador. Garanta leitura sem depender exclusivamente de cor, foco visível, navegação por teclado, reflow e movimento reduzido.

## 4. Integrar rotas e compartilhamento

Use a stack e as convenções presentes. Consulte documentação atual das APIs necessárias, preferindo Context7 quando disponível. Evite introduzir framework, CMS ou serviço para servir conteúdo que a aplicação já comporta.

Mantenha conteúdo e metadados coerentes entre navegação cliente e acesso direto. Reutilize uma definição de etapas quando a arquitetura permitir. Resolva slugs por um conjunto conhecido e trate desconhecidos com mensagem útil, título correto e caminho de retorno.

Implemente metadados de título, descrição e compartilhamento no HTML inicial entregue ao crawler. Escolha a estratégia compatível com o projeto, como geração estática, renderização no servidor ou injeção no handler existente. Atualização apenas no cliente não comprova prévia externa.

Use URLs públicas absolutas e imagens próprias para compartilhamento, com texto alternativo. Uma imagem de 1200 × 630 é um ponto de partida. URLs canônicas e de compartilhamento devem excluir tokens e parâmetros privados. Valide escaping de conteúdo inserido em HTML.

Defina indexação conforme ambiente e política do projeto. Preview e demonstração devem seguir sua política de `noindex`. Essa diretiva não controla acesso. Lançamento público e remoção de restrições dependem da autorização aplicável. Registre o status HTTP real de rotas inexistentes; erro visual servido com 200 continua sendo uma limitação de fallback SPA.

## 5. Verificar e entregar

Execute os gates locais exigidos e testes proporcionais à mudança. Use [references/aceite.md](references/aceite.md) para revisar comportamento e evidências. Valide a página pelos pontos de entrada normais, inclusive URL direta e recarga.

Relate cada verificação como PASS, FAIL, BLOQUEADO ou NÃO VERIFICADO, com comando ou procedimento, ambiente, URL quando aplicável, status HTTP e revisão. Avaliação automatizada de estrutura não substitui inspeção visual, leitor de tela ou prévia externa. Só afirme o que foi observado.

Entregue caminhos alterados, URL local ou Preview se disponível, evidências e pendências concretas. Publicação segue a autorização do usuário e as regras vigentes. Criar uma oferta não autoriza contratar serviços, ativar cobranças, enviar mensagens nem alterar produção.

Ao atualizar o sistema, revise a oferta para que funcionalidades entregues deixem de aparecer como futuras e capturas continuem representativas.
