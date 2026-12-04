> Página gerada a partir de [`docs/README.md`](https://github.com/heliocostadev/sigepas/blob/main/docs/README.md). Para corrigir, altere o arquivo no repositório.

# Documentação do SIGEPAS em arquitetura de servidor

A documentação está organizada por assunto, na divisão usada pelo Lucas Klemke no repositório
[crm-advocacia](https://github.com/LucasKlemke/crm-advocacia). Essa divisão dá a cada exigência do professor um lugar
óbvio. O workflow `publicar-wiki.yml` publica esta pasta na [Wiki do GitHub](https://github.com/heliocostadev/sigepas/wiki)
a cada push na `main` que altere `docs/`. Esta página vira a Home da Wiki.

O sistema está no ar em https://sigepas.duckdns.org, na versão
[v1.0.0](https://github.com/heliocostadev/sigepas/releases/tag/v1.0.0), de 27/11/2026.

| Pasta | O que tem |
|---|---|
| [`rfc/`](rfc) | O RFC do projeto, versão 2.0, que descreve o sistema publicado na v1.0.0 |
| [`produto/`](produto) | O problema, os três fluxos, os papéis, o glossário do setor |
| [`arquitetura/`](arquitetura) | Visão geral, diagramas C4 e a organização em módulos |
| [`adr/`](adr) | Cada decisão de arquitetura, com o porquê e a alternativa descartada |
| [`database/`](database) | Modelo de dados, esquema do Prisma, migrações, chave natural do pedido |
| [`app/`](app) | Como rodar o projeto na máquina, variáveis de ambiente, estrutura de pastas |
| [`testes/`](estrategia-de-testes) | Estratégia de testes, TDD em dois ciclos, cobertura |
| [`qualidade/`](qualidade) | Portões do CI, SonarQube Cloud, observabilidade |
| [`seguranca/`](seguranca) | Modelo de ameaça, LGPD, revisão de segurança |
| [`deploy/`](deploy) | Hospedagem na AWS, Terraform, deploy automático e como voltar uma versão |
| [`git/`](git) | Branches, commits, PRs e a escrita dos textos publicados |
| [`RASTREABILIDADE.md`](RASTREABILIDADE) | Registro que só cresce: cada decisão, teste e deploy com a prova ao lado |

## Onde cada exigência do professor está

| Exigência (playbook, linha Web Apps) | Onde |
|---|---|
| RFC com o fluxo principal | [`rfc/README.md`](rfc) |
| Três fluxos de negócio | [`produto/README.md`](produto). Spec aprovada do fluxo 1 em [`../specs/001-importacao-fila/`](https://github.com/heliocostadev/sigepas/blob/main/specs/001-importacao-fila/spec.md). Specs dos fluxos 2 e 3 pendentes |
| Requisitos e histórias de usuário | Fluxo 1: [`../specs/001-importacao-fila/spec.md`](https://github.com/heliocostadev/sigepas/blob/main/specs/001-importacao-fila/spec.md). Fluxos 2 e 3: pendentes |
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
que **não** deve ser reproduzido aqui. Essa documentação fica na pasta do TCC, fora deste repositório.

O fluxo 1 trouxe dessa documentação os requisitos do `spec.md`, com a origem de cada um. Os fluxos 2 e 3 foram
portados do código da versão 18 do SIGEPAS em Apps Script (R-0021 do [`RASTREABILIDADE.md`](RASTREABILIDADE)). No
back-end, as rotas usadas pelas telas citam num comentário a função do SIGEPAS em Apps Script que reproduzem. A
maioria das funções de `backend/src/regras/regras-do-setor.ts` também cita a função de origem. Algumas funções
auxiliares não citam, como `dataParaISO` e `isoParaBR`. As specs desses dois fluxos estão pendentes.
