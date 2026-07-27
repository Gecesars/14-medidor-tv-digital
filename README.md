# Projeto 14 — Medidor Portátil de Sinal de TV Digital

**Categoria:** Broadcast/instrumentação
**Estado:** concepção documentada; implementação ainda não iniciada
**Baseline documental:** 2026-07-26

## Objetivo

Medir nível e qualidade de recepção de TV digital e registrar drive-tests georreferenciados, começando pela tecnologia consolidada antes de evoluir para TV 3.0.

## Usuários

- instaladores
- broadcasters
- integradores
- equipes de cobertura

## MVP

ISDB-Tb com nível, lock, MER, taxas de erro, análise de canal, GNSS e exportação de drive-test.

## Estrutura

- `docs/`: especificação técnica e operacional.
- `project-management/`: andamento, backlog, riscos, decisões e atas.
- `hardware/`: fontes eletrônicas e BOM quando o desenvolvimento começar.
- `firmware/`: software embarcado e testes.
- `software/`: backend, frontend, aplicativos e ferramentas.
- `mechanical/`: gabinetes, suportes e desenhos.
- `simulation/`: modelos e estudos.
- `tests/`: planos, fixtures, dados e evidências.
- `manufacturing/`: fabricação, montagem e implantação.
- `tools/`: automação reproduzível.

## Regras de estado

Uma caixa marcada representa evidência existente, não intenção. O projeto não
deve ser apresentado como protótipo, validado ou comercial até que os gates
correspondentes em `project-management/ROADMAP.md` estejam concluídos.

Comece por [`docs/README.md`](docs/README.md) e
[`project-management/STATUS.md`](project-management/STATUS.md).
