# Requisitos

## Objetivo do sistema

Medir nível e qualidade de recepção de TV digital e registrar drive-tests georreferenciados, começando pela tecnologia consolidada antes de evoluir para TV 3.0.

## Requisitos funcionais iniciais

| ID | Requisito | Verificação prevista |
|---|---|---|
| F-14-01 | front-end VHF/UHF | teste, inspeção ou demonstração documentada |
| F-14-02 | demodulação ISDB-Tb | teste, inspeção ou demonstração documentada |
| F-14-03 | métricas de qualidade | teste, inspeção ou demonstração documentada |
| F-14-04 | display | teste, inspeção ou demonstração documentada |
| F-14-05 | GNSS | teste, inspeção ou demonstração documentada |
| F-14-06 | KML/CSV | teste, inspeção ou demonstração documentada |

## Requisitos de aceite do MVP

| ID | Critério | Evidência requerida |
|---|---|---|
| A-14-01 | nível e MER comparados | evidência anexada ao relatório de validação |
| A-14-02 | sem lock distinto de sinal baixo | evidência anexada ao relatório de validação |
| A-14-03 | canal adjacente/multipercurso ensaiados | evidência anexada ao relatório de validação |
| A-14-04 | GNSS sincronizado | evidência anexada ao relatório de validação |
| A-14-05 | autonomia/legibilidade verificadas | evidência anexada ao relatório de validação |

## Requisitos não funcionais comuns

- estado de falha deve ser explícito e registrável;
- configurações e formatos de dados devem possuir versão;
- atualização não pode apagar calibração ou identidade sem confirmação;
- logs precisam distinguir tempo de aquisição e de recepção quando aplicável;
- montagem, teste e recuperação devem ser reproduzíveis por outra pessoa;
- nenhuma meta de desempenho será convertida em alegação comercial sem ensaio.

## Dentro do escopo

- front-end VHF/UHF
- demodulação ISDB-Tb
- métricas de qualidade
- display
- GNSS
- KML/CSV

## Fora do escopo da primeira versão

- TV 3.0 antes de norma e cadeia validável
- substituir analisador de espectro
- métricas não suportadas pelo demodulador

## Dependências

- gerador/demodulador
- instrumento de referência
- parceiro broadcaster
- base cartográfica

Mudanças de requisito serão registradas no changelog e, quando alterarem uma
decisão estrutural, em `project-management/DECISIONS.md`.
