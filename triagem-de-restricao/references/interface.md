# Interface — triagem-de-restricao

**Quando entra:** Pega uma lista de problemas ou hipóteses e separa restrição de melhoria com duas perguntas: isso limita o resultado ou só poderia estar melhor? e, resolvido, o resultado global muda de forma relevante? Devolve uma restrição candidata, o que fica parado e o porquê de cada corte. Use para "qual desses é o mais importante", "tenho vinte problemas", "o que atacar primeiro", "isso é prioridade?", "vale resolver isso agora", ou logo após uma varredura de gargalos. NÃO use para escolher skill ou fluxo ("por onde eu começo" genérico, `roteador-de-skills`), levantar os problemas (`varredura-de-gargalos`), pontuar backlog (`prioritization-frameworks`) nem montar cronograma (`operacoes-marketing`).

**Recebe:** hipóteses de gargalo e efeitos no resultado

**Entrega:** restrição priorizada ou rejeição de hipótese sem sustentação

**Fronteira:** Aplica o método transferível. Contexto específico vem das referências; uma peça de canal usa a skill de produção do canal, quando houver. Não reabre decisões nem amplia a autorização.

## Componentes de contexto

Os caminhos abaixo são relativos à pasta desta skill (as skills da suíte ficam lado a lado na pasta de skills); se a skill citada não estiver instalada, siga sem ela. Abra somente o componente necessário ao pedido. A instrução atual do usuário e as permissões do ambiente prevalecem sobre estes contratos.

- **Contrato comum** — `../roteador-de-skills/references/interfaces/contrato.md`. Para preservar objetivo, autorização, fontes e passagem de trabalho.
- **Interlocutor** — `../roteador-de-skills/references/interfaces/interlocutor.md`. Ao conversar com o usuário ou distinguir interlocutor de autor da peça.
- **Negócio** — `../roteador-de-skills/references/interfaces/negocio.md`. Quando produto, público, promessa, números ou decisão da empresa importarem.
- **Crenças e princípios documentados** — `../roteador-de-skills/references/interfaces/crencas.md`. Quando uma afirmação representar opinião, convicção, posicionamento ou limite.
- **Evidência de mercado e decisão** — `../roteador-de-skills/references/interfaces/mercado.md`. Quando conteúdo, planejamento, análise ou sistema depender de mercado, comportamento, oferta ou delegação de tarefas; dispensar pesquisa em tarefa simples.

## Relações

- **Se uma afirmação importante ainda não estiver sustentada → exigencia-de-evidencia** (`propria:exigencia-de-evidencia`). Entregue: restrição priorizada ou rejeição de hipótese sem sustentação; decisões, fontes, restrições e pendências preservadas. Localização: `../exigencia-de-evidencia/SKILL.md`.
- **Se for necessário obter efeitos de segunda ordem, limites e medidas preventivas → simulacao-de-consequencia** (`propria:simulacao-de-consequencia`). Entregue: restrição priorizada ou rejeição de hipótese sem sustentação; decisões, fontes, restrições e pendências preservadas. Localização: `../simulacao-de-consequencia/SKILL.md`.

## Passagem e verificação

Passe objetivo, fatos com fonte, decisões já tomadas, artefatos, restrições e pendências. Reutilize o briefing; pergunte somente o que ainda muda materialmente a execução. Encaminhamento não é autorização para delegar a outro agente, publicar, enviar, gastar ou alterar outro sistema.

Separar diagnóstico, hipótese e recomendação; explicitar premissas, trade-offs, métricas e próximo experimento.

A skill seguinte preserva a distinção entre fato, hipótese, exemplo e proposta. Memória pessoal, voz assinada e fatos do negócio permanecem nas respectivas fontes.
