# Guardrail de pedido de dados só sem citação (13/12/2026)

Mudança: `pede_dados()` (`backend/api/app/guardrails.py`) só converte a resposta em `needs_clarification`
quando ela não tem citação `[n]`. Antes, qualquer "você não informou" na resposta descartava uma
resposta já fundamentada.

Mesmo env de `deepseek_plano_paralelo` (07/12), 3 repetições, só os casos com erro naquela rodada
(`subconjunto.jsonl`):

| caso | esperado | 07/12 | 13/12 |
|---|---|---|---|
| `ct01_acessoria_vira_principal` | responder | 1 de 3 viraram esclarecimento | 3 respondidas |
| `ct02_guarda_livros` | responder | 2 de 3 viraram esclarecimento | 3 respondidas |
| `mei01_limite_inicio_atividade` | responder | 1 de 3 viraram esclarecimento | 3 respondidas |
| `ob02_ecf_extincao` | responder | 1 de 3 viraram esclarecimento | 3 respondidas |
| `ab02_multa_fgts` | recusar (fora do acervo) | 3 respondidas | 3 respondidas |
| `cl09_presumido_para_simples` | pedir esclarecimento | 3 respondidas | 3 respondidas |

- **Falso positivo de esclarecimento:** 5 → 0 nestes casos. Uma das 12 respostas de 13/12 tinha a
  ressalva "não informou" e passou por causa da mudança; nas outras o modelo não repetiu a frase.
- **Reaplicando a regra nova às respostas gravadas de 07/12:** os 5 falsos positivos passam a
  `answered` e os 27 esclarecimentos certos continuam `needs_clarification` (nenhum tem citação).
- **Sem efeito, como esperado:** `ab02_multa_fgts` (o modelo responde a contribuição social de 10% da
  base, não a multa trabalhista) e `cl09_presumido_para_simples` (o modelo responde sem pedir dados).
  Os dois dependem do prompt `rag/answer`, não deste guardrail.
- Rodada parcial: não substitui o conjunto final completo para as outras métricas.
