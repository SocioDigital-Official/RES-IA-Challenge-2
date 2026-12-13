# ab02 e cl09: gabarito e regra de esclarecimento (13/12/2026)

Os dois casos que faltavam no conjunto final (`deepseek_plano_paralelo`, 07/12): recusa fora do
acervo 27/30 (só `ab02_multa_fgts`) e esclarecimento 27/30 (só `cl09_presumido_para_simples`).

## ab02_multa_fgts: gabarito reclassificado de `abstain` para `answer`

A verificação de ausência (`multa de 40%.{0,40}FGTS|FGTS.{0,60}40%`) não pegou a grafia
"indenização compensatória de 40% (quarenta por cento) do montante depositado no FGTS". Quatro
documentos do recorte-público trazem a regra:

| documento | artigo | situação |
|---|---|---|
| IN 2110/2022 (`bff4ccc847`) | art. 34, a | vigente: esperada (`leg-in2110`) |
| IN 1922/2020 (`d069cd6d42`) | manual, item XVI | equivalente |
| IN 971/2009 (`906d08674c`) | art. 58 | texto tachado |
| IN 3/2005 (`7be8a9ec3d`) | art. 72 | texto tachado |

Antes de reclassificar, um prompt `rag/answer` candidato (v2 no Langfuse, label `candidato`, não
promovido) tentou forçar a recusa: continuou 27/30, e a resposta passou a separar os 40% dos 10%
com fonte. Forçar a recusa negaria uma regra que a base tem.

## cl09_presumido_para_simples: "estou no lucro presumido" é caso próprio

A regra de elegibilidade ao Simples exigia "minha empresa"/"meu negócio". Agora o regime declarado
em 1ª pessoa (`estou/estamos no lucro presumido|real|arbitrado`) também conta. Nas 196 perguntas de
`backend/evaluation/data/*.jsonl`, só `cl09` muda de resultado.

## Rodada (prompt de produção v1, 3 repetições, só os dois casos)

| caso | esperado | 07/12 | 13/12 |
|---|---|---|---|
| `ab02_multa_fgts` | responder (novo) | 3 respondidas, 10% em destaque | 3 respondidas, todas com os 40%; `artigo_esperado` 1,0 |
| `cl09_presumido_para_simples` | pedir esclarecimento | 3 respondidas | 3 pedidos de esclarecimento |

Com o gabarito novo, recusa fora do acervo passa a 27/27 e esclarecimento a 30/30 (projetado
sobre 07/12). As respostas da ab02 ainda abrem com os 10% da contribuição antes dos 40%.
Comparação com rodadas antigas: o conjunto passa a ter 9 casos `abstain` e 62 `answer`.
