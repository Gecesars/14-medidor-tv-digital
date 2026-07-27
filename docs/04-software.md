# Software e firmware

## Componentes previstos

| ID | Componente | Estado |
|---|---|---|
| SW-14-01 | controle do tuner | planejado |
| SW-14-02 | métricas do demodulador | planejado |
| SW-14-03 | UI | planejado |
| SW-14-04 | drive-test | planejado |
| SW-14-05 | exportação KML/CSV | planejado |
| SW-14-06 | atualização | planejado |

## Organização proposta

- `firmware/`: HAL, drivers, serviços de domínio e testes embarcados;
- `software/backend/`: ingestão, regras, persistência e APIs;
- `software/frontend/`: interface de usuário;
- `software/tools/`: calibração, provisionamento, exportação e diagnóstico;
- configurações e protocolos terão schema e número de versão.

## Requisitos de qualidade

- build reproduzível e dependências fixadas;
- análise estática, formatação e testes executáveis em CI;
- testes unitários do domínio sem exigir hardware;
- simuladores/fakes para sensores e protocolos;
- watchdog, métricas de saúde e logs sem segredos;
- atualização com verificação, migração de configuração e recuperação;
- limites de fila, timeout, repetição e descarte explicitamente definidos.

## Dados fundamentais

- canal/frequência
- nível/MER/BER/lock
- posição/tempo
- configuração de recepção
- versão do padrão/demodulador

## Estado atual

Não há implementação nesta baseline. O primeiro commit de código deverá incluir
instruções de build/teste e um teste mínimo automatizado.
