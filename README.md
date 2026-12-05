# triagem-de-restricao

> Skill para agentes de IA (Claude Code, Codex, Antigravity e outros que leem `SKILL.md`) · grupo **Raciocínio e decisão**
> Autor: **Dionatha Rodrigues - Club Martech** · licença MIT

Pega uma lista de problemas ou hipóteses e separa restrição de melhoria com duas perguntas: isso limita o resultado ou só poderia estar melhor? e, resolvido, o resultado global muda de forma relevante? Devolve uma restrição candidata, o que fica parado e o porquê de cada corte.

**Quando usar.** Use para "qual desses é o mais importante", "tenho vinte problemas", "o que atacar primeiro", "isso é prioridade?", "vale resolver isso agora", ou logo após uma varredura de gargalos.

**Quando não usar.** NÃO use para escolher skill ou fluxo ("por onde eu começo" genérico, `roteador-de-skills`), levantar os problemas (`varredura-de-gargalos`), pontuar backlog (`prioritization-frameworks`) nem montar cronograma (`operacoes-marketing`).

Funciona para qualquer empresa, nicho, mercado e país: o que é do seu negócio vem da configuração abaixo,
não do texto da skill.

## Como usar

1. Traga a lista de hipóteses de gargalo, com o grau de evidência de cada uma.
2. A skill aplica duas perguntas: limita o resultado? Se resolvido, muda o global?
3. Receba uma só restrição candidata e o que fica parado de propósito.
4. Se a evidência não é medida, levante o dado indicado antes de mover o time.

## Exemplo

**Pedido ao agente:**

> Minha agência em Curitiba tem 6 problemas: briefing lento, relatórios manuais, equipe sem treino, propostas sem resposta, site antigo e nota fiscal atrasada. Qual atacar?

**O que você recebe:**

Candidata: propostas sem resposta (fila onde o trabalho se acumula, muda a receita). Restrições locais: relatórios manuais e briefing lento. Guardadas: site. Risco fora da competição: nota fiscal. Grau de evidência 'relatada'; dado que falta: taxa de resposta por proposta nos últimos 90 dias.

## O que vem no repositório

```
SKILL.md
references/
  interface.md
```

## Configuração

## Contexto do projeto

Esta skill é método puro: não depende de dado do seu negócio e não pede arquivo de contexto.

### Variáveis de ambiente

Esta skill **não lê variável de ambiente**.

## Requisitos

Nenhum programa extra: a skill é método em Markdown que o agente lê e aplica.

## Instalação

```bash
gh repo clone clubmartech/skill-triagem-de-restricao
cd skill-triagem-de-restricao
./instalar.sh                                  # Claude Code, para você (~/.claude/skills)
./instalar.sh claude --projeto ~/meu-projeto   # só num projeto (recomendado: já prepara o contexto)
```

Outros agentes: `./instalar.sh codex` (`~/.agents/skills`), `./instalar.sh antigravity`
(`~/.antigravity/skills`) ou `./instalar.sh todos`. Qualquer agente que leia `SKILL.md` com frontmatter
`name` + `description` funciona: copie a pasta da skill para onde ele procura skills.

Versão já instalada é guardada ao lado como `.<nome>.antes-<data>`; nada é apagado.

Depois, abra uma sessão nova do agente.

## Como conferir

1. Abra uma sessão nova e peça algo que case com "Quando usar".
2. O agente deve carregar a skill `triagem-de-restricao` (no Claude Code, `/skills` lista as instaladas).


## Skills relacionadas

Da mesma suíte (cada uma tem repositório próprio e todas estão em [`Skills`](https://github.com/clubmartech/Skills)). Sem elas, esta skill funciona e só não encaminha:

- [`exigencia-de-evidencia`](https://github.com/clubmartech/skill-exigencia-de-evidencia)
- [`operacoes-marketing`](https://github.com/clubmartech/skill-operacoes-marketing)
- [`pensamento-critico`](https://github.com/clubmartech/skill-pensamento-critico)
- [`reavaliacao-da-restricao`](https://github.com/clubmartech/skill-reavaliacao-da-restricao)
- [`roteador-de-skills`](https://github.com/clubmartech/skill-roteador-de-skills)
- [`simulacao-de-consequencia`](https://github.com/clubmartech/skill-simulacao-de-consequencia)
- [`varredura-de-gargalos`](https://github.com/clubmartech/skill-varredura-de-gargalos)

---

**Autor:** Dionatha Rodrigues - Club Martech · [clubmartech.com.br](https://clubmartech.com.br) · Licença [MIT](LICENSE): use, adapte e redistribua mantendo o aviso de copyright.
