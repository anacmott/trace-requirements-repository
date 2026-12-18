# TRACE — Documentação de Engenharia de Requisitos

> Repositório de portfólio para demonstrar o ciclo de Engenharia de Requisitos de um produto SaaS, da iniciação à gestão de mudanças.

## Objetivo deste repositório

Este repositório organiza os artefatos de descoberta, análise, especificação, validação, rastreabilidade e versionamento do TRACE. A documentação é tratada como produto vivo: decisões são registradas, requisitos possuem identificadores e alterações precisam manter histórico.

## Situação atual

**Status do projeto documental:** estrutura inicial criada; descoberta do produto ainda precisa ser concluída.

Com base no material disponível até o momento, está confirmado apenas que TRACE é o nome do produto SaaS em desenvolvimento. O domínio de negócio, problema central, público-alvo, perfis de usuário, jornadas, módulos e integrações ainda não estão confirmados nos registros acessíveis.

Por isso, este repositório separa:
- **Confirmado:** informação explicitamente estabelecida.
- **Proposta:** hipótese de trabalho que precisa ser avaliada.
- **Pendente de validação:** informação que depende de entrevista, observação, análise documental ou decisão do responsável pelo produto.

Não considere exemplos, hipóteses ou requisitos propostos como funcionalidades já aprovadas.

## Princípios de trabalho

1. Entender o problema antes de especificar a solução.
2. Identificar stakeholders e registrar fontes de informação.
3. Documentar requisitos com identificadores únicos, critérios verificáveis e prioridade justificada.
4. Manter rastreabilidade entre objetivo, requisito, história, teste e entrega.
5. Controlar versões e mudanças por histórico de commits e registro de alterações.
6. Não registrar entrevistas, aprovações ou validações que não tenham ocorrido.

## Estrutura

| Diretório | Conteúdo |
|---|---|
| `docs/01-iniciacao` | Visão do produto, termo de abertura e viabilidade preliminar |
| `docs/02-descoberta` | Plano de elicitação, stakeholders, perguntas e registro de necessidades |
| `docs/03-requisitos` | Requisitos de negócio, funcionais, não funcionais, regras, casos de uso e histórias |
| `docs/04-processos` | Inventário de processos e modelagem AS-IS / TO-BE |
| `docs/05-escopo-priorizacao` | Escopo, MVP e backlog priorizado |
| `docs/06-validacao-rastreabilidade` | Critérios de aceite, matriz de rastreabilidade e revisão |
| `docs/07-riscos-decisoes` | Riscos, premissas, dependências e decisões de arquitetura/produto |
| `docs/08-governanca` | Controle documental, glossário, atas e changelog |
| `templates` | Modelos reutilizáveis de documentação |

## Como navegar

Comece por [Visão do Produto](docs/01-iniciacao/product-vision.md), depois consulte [Plano de Elicitação](docs/02-descoberta/elicitation-plan.md) e [Registro de Pendências](docs/02-descoberta/needs-register.md). A especificação detalhada só deve ser considerada baseline após validação.

## Convenção de status

- **Rascunho:** conteúdo iniciado, ainda não revisado.
- **Proposto:** recomendação analítica aguardando decisão.
- **Em validação:** submetido ao responsável/stakeholder.
- **Aprovado:** decisão explícita registrada, com responsável e data.
- **Obsoleto:** substituído por versão posterior, preservado para histórico.

## Versionamento

- Use commits pequenos e descritivos.
- Atualize `CHANGELOG.md` quando houver mudança relevante na documentação.
- Requisitos alterados devem preservar ID e histórico; requisitos removidos não devem ter seus IDs reutilizados.
- Decisões relevantes devem ser registradas como ADRs em `docs/07-riscos-decisoes/adr`.

## Limites desta versão

Este repositório não afirma que entrevistas, workshops, testes ou homologações tenham sido realizados. Os artefatos iniciais estruturam o trabalho e apontam as evidências ainda necessárias. A documentação será evoluída conforme o produto TRACE for descrito e as decisões forem confirmadas.
