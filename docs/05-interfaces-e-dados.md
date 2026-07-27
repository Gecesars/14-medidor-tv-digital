# Interfaces e modelo de dados

## Interfaces

| ID | Interface | Contrato a documentar |
|---|---|---|
| IF-14-01 | entrada RF | direção, níveis, conector/protocolo e falhas a definir |
| IF-14-02 | GNSS | direção, níveis, conector/protocolo e falhas a definir |
| IF-14-03 | USB/Wi-Fi | direção, níveis, conector/protocolo e falhas a definir |
| IF-14-04 | KML/CSV | direção, níveis, conector/protocolo e falhas a definir |
| IF-14-05 | integração com cobertura | direção, níveis, conector/protocolo e falhas a definir |

Para cada interface elétrica serão registrados pinos, níveis absolutos,
referência de terra, isolação, proteção, direção, estado em reset e chicote. Para
cada protocolo serão registrados framing, versão, autenticação, timeout,
repetição, idempotência e compatibilidade.

## Entidades e grandezas

| ID | Dado | Metadados obrigatórios |
|---|---|---|
| D-14-01 | canal/frequência | unidade, faixa, qualidade e retenção a definir |
| D-14-02 | nível/MER/BER/lock | unidade, faixa, qualidade e retenção a definir |
| D-14-03 | posição/tempo | unidade, faixa, qualidade e retenção a definir |
| D-14-04 | configuração de recepção | unidade, faixa, qualidade e retenção a definir |
| D-14-05 | versão do padrão/demodulador | unidade, faixa, qualidade e retenção a definir |

## Regras de dados

- valor inválido não é zero;
- unidade e escala pertencem ao contrato;
- dado atrasado ou reconstruído deve ser identificável;
- identidade de dispositivo e calibração não podem ser inferidas pelo endereço;
- alterações de schema exigem migração e teste de compatibilidade;
- retenção e acesso devem respeitar a finalidade declarada.
