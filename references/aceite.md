# Aceite e exemplos de página de oferta

Use apenas os casos aplicáveis ao produto. Registre evidências no formato do repositório.

## Histórias de referência

1. Como visitante, quero entender o produto para avaliar sua utilidade. Dado acesso anônimo, quando abro `/oferta`, então vejo público, problema, resultado e ação principal.
2. Como interessado, quero entender a jornada para avaliar seu encaixe no meu trabalho. Dada uma etapa detalhada, quando acesso seu link diretamente, então encontro finalidade, participantes, telas e retorno à visão geral.
3. Como interessado, quero reconhecer a disponibilidade do produto. Dada uma captura ou ilustração, quando a consulto, então reconheço o que ela representa e se a função está disponível, em demonstração ou planejada.
4. Como visitante, quero avançar para a próxima ação. Dado o CTA principal, quando o aciono, então chego ao destino existente adequado ao meu estado de acesso.
5. Como visitante usando teclado ou celular, quero consultar o conteúdo e ampliar telas. Dada uma galeria com diálogo, quando abro e fecho uma imagem, então o foco permanece previsível e retorna ao acionador.
6. Como pessoa compartilhando a oferta, quero uma prévia coerente. Dado um acesso HTTP sem execução de JavaScript, quando leio o HTML inicial, então encontro título, descrição e imagem pertinentes à URL.

## Evidências mínimas por comportamento

| Verificação | Evidência observável |
|---|---|
| Acesso público | Acesso anônimo à oferta e detalhes, sem bloqueio indevido de sessão |
| Destinos | CTAs e links internos chegam ao fluxo previsto |
| Rotas | Acesso direto, recarga, retorno e slug desconhecido com status HTTP registrado |
| Imagens | Assets carregam; falha de imagem mantém explicação; classificação real/conceitual visível |
| Privacidade | Capturas e HTML públicos contêm somente dados preparados para divulgação |
| Responsividade | Inspeção em 320/360 px e desktop, zoom 200%, sem cortes ou sobreposição |
| Teclado | Ordem de foco, acionamento, fechamento e retorno do diálogo quando existente |
| Metadados | HTML inicial de cada rota, URLs sem tokens, imagem pública acessível |
| Ambiente | Indexação e avisos coerentes com a configuração e autorização vigentes |
| Regressão | Rotas de acesso e telas operacionais afetadas mantêm comportamento esperado |

Esses viewports são referências de teste. Adeque-os aos dispositivos suportados. Registre leitores de tela e serviços externos como NÃO VERIFICADO quando não forem usados.

## Exemplo fictício de adaptação

Um sistema de reservas oferece agenda e cadastro de salas, com relatórios planejados. A oferta pode apresentar uma jornada de consulta de disponibilidade e reserva, capturas reais com nomes sintéticos e CTA para o cadastro existente. Relatórios podem aparecer como planejados quando forem relevantes à visão aprovada. Não se cria um botão de relatório funcional a partir de uma ilustração.

Se todo o conteúdo couber em uma página legível, mantenha a explicação em `/oferta`. Se a agenda precisar de demonstração detalhada, acrescente uma subpágina específica. A quantidade de módulos de outro sistema não determina a estrutura deste produto.

## Armadilhas observadas em entregas desse tipo

- Copiar os públicos e etapas de outro domínio produz uma oferta incoerente.
- Screenshots antigos e textos de disponibilidade ficam desatualizados após novas entregas.
- Metadados alterados apenas pela SPA podem faltar no HTML lido por crawlers.
- Uma tela de erro visual pode continuar respondendo HTTP 200.
- Assets preparados para usuários autenticados podem revelar dados quando publicados na vitrine.
- Testes de estrutura podem passar enquanto zoom, contraste e navegação real ainda precisam de verificação.
