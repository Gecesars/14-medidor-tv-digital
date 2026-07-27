# Verificação e validação

## Matriz inicial

| Teste | Critério | Estado | Evidência |
|---|---|---|---|
| VT-14-01 | nível e MER comparados | pendente | relatório + dados brutos |
| VT-14-02 | sem lock distinto de sinal baixo | pendente | relatório + dados brutos |
| VT-14-03 | canal adjacente/multipercurso ensaiados | pendente | relatório + dados brutos |
| VT-14-04 | GNSS sincronizado | pendente | relatório + dados brutos |
| VT-14-05 | autonomia/legibilidade verificadas | pendente | relatório + dados brutos |

## Níveis de teste

1. revisão de requisito e cálculo;
2. teste unitário/simulação;
3. inspeção e teste elétrico sem função perigosa;
4. integração em bancada com simuladores;
5. ensaio progressivo no envelope especificado;
6. piloto acompanhado;
7. regressão após alteração de hardware, firmware ou calibração.

## Regras de evidência

- relatório referencia revisão/commit e número de série;
- dados brutos são preservados em formato aberto;
- instrumentos e incertezas relevantes são identificados;
- falha não é apagada por repetição bem-sucedida;
- critério alterado depois do teste exige justificativa e nova revisão;
- a coluna Estado só muda quando a evidência estiver acessível.
