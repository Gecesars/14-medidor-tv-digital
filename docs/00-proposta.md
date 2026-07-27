### Projeto 14 — Medidor Portátil de Sinal TV 3.0 / ISDB-Tb

**Descrição:** Instrumento nacional acessível de medição de campo para instaladores e broadcasters na migração para TV 3.0 — os equivalentes importados custam dezenas de milhares de dólares.

**Funcionamento detalhado:** o front-end seleciona e condiciona o canal, o
demodulador entrega métricas físicas e o software associa cada leitura a
frequência, configuração de recepção, posição e horário. No modo drive-test,
medidas inválidas ou sem lock permanecem distintas de nível baixo. O instrumento
exporta uma trilha georreferenciada utilizável em análise de cobertura.

**MVP verificável:** começar por ISDB-Tb, com nível, lock, MER, taxas de erro,
espectro/canal e registro GNSS. A plataforma de TV 3.0 será um projeto de
extensão após congelamento das normas aplicáveis e disponibilidade de uma cadeia
de demodulação validável.

**Critérios de aceite principais:**
- nível e MER comparados em matriz de canais, modulações e intensidades;
- comportamento documentado com multipercurso, canal adjacente e ausência de
  lock;
- posição, tempo e métrica sincronizados no arquivo de drive-test;
- autonomia e legibilidade sob uso externo verificadas;
- versão do padrão e do demodulador registrada em cada relatório.

**Dependências e riscos:** evolução da TV 3.0, licenciamento de propriedade
intelectual, disponibilidade de chipset/FPGA, complexidade de validar métricas e
alto custo do gerador e analisador de referência.

**Especificação técnica:**
- Faixa: VHF alto + UHF (174–806 MHz)
- Medidas fase 1 (ISDB-Tb): nível RF, MER, CBER/VBER, constelação, resposta em frequência do canal
- Fase 2 (TV 3.0/ATSC 3.0-like): SNR por PLP, análise OFDM conforme norma brasileira consolidada
- Base: SDR (tuner + ADC) com demodulação em FPGA/SoC ou SoC demodulador dedicado
- Display touch 5"; bateria; GPS para georreferenciar medidas; exportação KML/CSV para mapas de cobertura

**Etapas de desenvolvimento:**
1. Decisão de arquitetura: chip demodulador comercial (rápido) vs. SDR próprio (flexível para TV 3.0) — prototipar os dois caminhos em bancada
2. RF front-end: filtros, AGC, calibração de nível com gerador de sinais digital
3. Firmware de medição e UI; modo drive-test com log por GPS
4. Validação contra instrumento de referência em transmissor real
5. Parceria com broadcaster para campo de teste da fase TV 3.0

**Documentação a produzir:** especificação de exatidão, manual de drive-test, formato de exportação para o ATX Cover (sinergia com sua plataforma de cobertura), procedimento de calibração anual.

**Mercado:** instaladores, emissoras, integradores; acessório natural das suas ferramentas de cobertura.

---
