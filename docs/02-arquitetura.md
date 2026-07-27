# Arquitetura do sistema

## Contexto

Medir nível e qualidade de recepção de TV digital e registrar drive-tests georreferenciados, começando pela tecnologia consolidada antes de evoluir para TV 3.0.

## Fluxo funcional

```text
fontes/sensores → proteção e aquisição → processamento local
        → armazenamento/buffer → comunicação → aplicação/operador
        ← configuração autorizada, versionada e auditável
```

O sentido de retorno representa configuração; comandos que possam produzir
efeito físico só serão habilitados quando estiverem explicitamente no escopo e
possuírem intertravamentos.

## Blocos de hardware

- tuner/front-end 174–806 MHz
- filtros e AGC
- demodulador/SDR
- SoC/MCU
- display 5 pol.
- GNSS e bateria

## Blocos de software

- controle do tuner
- métricas do demodulador
- UI
- drive-test
- exportação KML/CSV
- atualização

## Interfaces de fronteira

- entrada RF
- GNSS
- USB/Wi-Fi
- KML/CSV
- integração com cobertura

## Princípios

- aquisição e função segura continuam operando sem backend;
- transporte não altera unidade, qualidade ou significado do dado;
- drivers, domínio e apresentação permanecem desacoplados;
- hardware específico fica atrás de uma HAL ou adaptador testável;
- estados de boot, reset, brownout, sensor inválido e link ausente são definidos;
- relógio, identidade, configuração e calibração têm origem conhecida.

## Distribuição prevista

- gerador de TV digital
- instrumento de referência
- transmissor real
- rota de drive-test repetível

Diagramas elétricos, de implantação, sequência e estados serão adicionados às
fontes editáveis antes do gate de protótipo.
