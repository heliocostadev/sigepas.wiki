> Página gerada a partir de [`docs/README.md`](https://github.com/heliocostadev/sigepas/blob/main/docs/README.md). Para corrigir, altere o arquivo no repositório.

# Documentação do SIGEPAS em arquitetura de servidor

A documentação está organizada por assunto, na divisão usada pelo Lucas Klemke no repositório
[crm-advocacia](https://github.com/LucasKlemke/crm-advocacia). Essa divisão dá a cada exigência do professor um lugar
óbvio. Esta pasta é publicada na Wiki do GitHub a cada merge na `main` (quando a Wiki estiver ligada).

| Pasta | O que tem |
|---|---|
| [`produto/`](produto) | O problema, os três fluxos, os papéis, o glossário do setor |
| [`arquitetura/`](arquitetura) | Visão geral, diagramas C4 e a organização em módulos |
| [`adr/`](adr) | Cada decisão de arquitetura, com o porquê e a alternativa descartada |
| [`database/`](database) | Modelo de dados, esquema do Prisma, migrações, chave natural do pedido |
| [`app/`](app) | Como rodar o projeto na máquina, variáveis de ambiente, estrutura de pastas |
| [`testes/`](estrategia-de-testes) | Estratégia de testes, TDD em dois ciclos, cobertura, teste de mutação |
| [`qualidade/`](qualidade) | Portões do CI, SonarCloud, observabilidade |
| [`seguranca/`](seguranca) | Modelo de ameaça, LGPD, revisão de segurança |
| [`deploy/`](deploy) | Hospedagem na AWS, Terraform, deploy automático e como voltar uma versão |
| [`git/`](git) | Branches, commits, PRs e a escrita dos textos publicados |
| [`RASTREABILIDADE.md`](RASTREABILIDADE) | Registro que só cresce: cada decisão, teste e deploy com a prova ao lado |

## Onde cada exigência do professor está

| Exigência (playbook, linha Web Apps) | Onde |
|---|---|
| Três fluxos de negócio completos | [`produto/README.md`](produto) e [`../specs/`](https://github.com/heliocostadev/sigepas/tree/main/specs) |
| Requisitos e histórias de usuário | `spec.md` de cada fluxo em [`../specs/`](https://github.com/heliocostadev/sigepas/tree/main/specs) |
| C4 | [`arquitetura/README.md`](arquitetura) |
| Decisões técnicas | [`adr/`](adr) |
| TDD com 75% no back-end e 25% no front-end | [`testes/estrategia-de-testes.md`](estrategia-de-testes) |
| CI/CD e análise estática | [`qualidade/README.md`](qualidade) e [`../.github/workflows/`](https://github.com/heliocostadev/sigepas/tree/main/.github/workflows) |
| Observabilidade | [`qualidade/README.md`](qualidade) |
| Deploy público e instruções de deploy | [`deploy/README.md`](deploy) |
| LGPD, WCAG 2.1, licenças e OWASP | [`seguranca/README.md`](seguranca), [`../.claude/skills/README.md`](https://github.com/heliocostadev/sigepas/blob/main/.claude/skills/README.md) |

## De onde vêm as regras

O sistema em uso no setor (o SIGEPAS em Apps Script) foi documentado tela por tela. A documentação traz as regras de
negócio numeradas (`RN-001` em diante, com o código da aba, como `RN-IMP-04`). Ela traz também os casos-limite e o
que **não** deve ser reproduzido aqui. Essa documentação fica na pasta do TCC, fora deste repositório. O que cada
fluxo usa dela é trazido para o `spec.md` do fluxo, com a origem de cada requisito.
