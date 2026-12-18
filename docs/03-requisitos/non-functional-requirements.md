# Requisitos Não Funcionais — TRACE

**ID:** DOC-RNF-001 | **Status:** Atributos a investigar; metas não definidas.

Como SaaS, o TRACE precisa avaliar segurança, privacidade, disponibilidade, desempenho e operação. Os níveis exigidos devem resultar do contexto e dos riscos, não de valores arbitrários.

| ID candidato | Atributo | Pergunta para especificação | Status |
|---|---|---|---|
| RNF-SEG | Segurança | Como tratar autenticação, autorização, auditoria e proteção? | Pendente |
| RNF-PRI | Privacidade | Quais dados pessoais, finalidades e retenção? | Pendente |
| RNF-DIS | Disponibilidade | Qual disponibilidade e como medir? | Pendente |
| RNF-PER | Desempenho | Quais operações, carga e tempos aceitáveis? | Pendente |
| RNF-ESC | Escalabilidade | Como responder ao crescimento de usuários/dados? | Pendente |
| RNF-USU | Usabilidade/acessibilidade | Quais perfis, dispositivos e padrões? | Pendente |
| RNF-COM | Compatibilidade | Quais navegadores e sistemas suportar? | Pendente |
| RNF-REC | Recuperabilidade | Quais objetivos de backup, RPO e RTO? | Pendente |
| RNF-MAN | Manutenibilidade | Quais padrões, observabilidade e documentação? | Pendente |
| RNF-INT | Interoperabilidade | Quais integrações e formatos? | Pendente |

## Mensurabilidade
Exemplo estrutural, não compromisso do TRACE: “Na operação X, em carga Y, o percentil 95 do tempo de resposta deve ser menor ou igual a Z segundos.” Definir Z após análise de jornada, carga e impacto.

## Segurança e privacidade
Investigar classificação de dados, níveis de acesso, segregação entre clientes se houver multi-tenancy, auditoria, retenção e descarte. Avaliar obrigações legais aplicáveis com responsáveis competentes.

Todo RNF aprovado indica contexto de medição, métrica, limite, método de verificação e responsável.
