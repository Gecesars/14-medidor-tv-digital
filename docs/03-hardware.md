# Hardware

## Blocos previstos

| ID | Bloco | Estado |
|---|---|---|
| HW-14-01 | tuner/front-end 174–806 MHz | a selecionar/projetar |
| HW-14-02 | filtros e AGC | a selecionar/projetar |
| HW-14-03 | demodulador/SDR | a selecionar/projetar |
| HW-14-04 | SoC/MCU | a selecionar/projetar |
| HW-14-05 | display 5 pol. | a selecionar/projetar |
| HW-14-06 | GNSS e bateria | a selecionar/projetar |

## Entregáveis obrigatórios

- esquemático editável com revisão e notas de projeto;
- PCB com regras de classe, stack-up, DRC e revisão visual;
- bibliotecas locais para símbolos/footprints não padronizados;
- BOM com fabricante, MPN, quantidade, substitutos e estado de estoque;
- arquivos de fabricação gerados de commit identificado;
- desenho de montagem, chicotes, pinagem e pontos de teste;
- orçamento de potência e árvore de alimentação;
- análise de falhas de boot/reset e proteções;
- modelo 3D mecânico e verificação de envelopes quando houver gabinete.

## Regras de desenvolvimento

1. Selecionar componentes por requisitos elétricos, ambientais e de ciclo de
   vida, não apenas por disponibilidade imediata.
2. Registrar cálculos de dissipação, margens de tensão/corrente e tolerâncias.
3. Separar domínio sensível, potência e comunicação no esquema e layout.
4. Qualquer exceção de roteamento deve ser local, justificada e auditável.
5. Revisar footprint contra desenho do fabricante e, no protótipo, contra a peça
   física antes do pedido.

## Estado atual

Não há fonte eletrônica criada nesta baseline. A lista acima é arquitetura
pretendida e deverá ser transformada em requisitos elétricos antes do KiCad.
