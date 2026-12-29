# DMS26 — Cronograma V2: fase 4 (Testes) — validação do bloco C1

Data: 28/12/2026. Fonte: resposta do agente IAedu nesta conversa. A tabela veio completa. Conferidas as 8 tarefas e as 500 h. Ajuste explícito: o agente marcou 4.4.2 como FS integral de todos os testes e regressão. Na S26, se os testes de desempenho (16 h), regressão final (16 h) e UAT (24 h) fossem estritamente sequenciais, não caberiam nas 40 h úteis da semana. A preparação do UAT pode antecipar 4 h, sem executar aceitação antes da conclusão dos testes. Em S26, testes de desempenho terminam na hora útil 16; P3/P4 corrigem por lotes durante os testes; P4 realiza a última regressão nas horas 16–20. P1 prepara UAT nas horas 0–4 e executa UAT e aprovação nas horas 20–40 (P7 participa nas horas 20–28). As dependências de 4.4.2 passam a SS/FF em relação à correção e FF em relação aos demais testes, mantendo a execução do UAT final condicionada à conclusão de todos os testes e regressão. O marco M4 continua no fim da S26, sem alterar horas, pessoas ou semanas. Se houver defeito bloqueante nos testes finais, usar reserva/replanejar; a agenda não possui folga para correções extensas na última semana. A F5 inicia apenas após M4.

## Cronograma consolidado

| WBS | Início | Fim | Predecessoras (FS/SS/FF) | Horas por profissional e semana | Total |
|---|---:|---:|---|---|---:|
| 4.1.1 | S22 | S22 | M3 FS | P2 S22: 16h; P7 S22: 32h | 48 |
| 4.2.1 | S23 | S24 | 4.1.1 FS | P2 S23: 16h; P4 S23: 8h; P7 S23: 24h; P7 S24: 16h | 64 |
| 4.2.2 | S23 | S25 | 4.1.1 FS | P5 S23: 24h; P5 S24: 24h; P5 S25: 8h; P6 S23: 12h; P7 S23: 8h; P7 S24: 8h | 84 |
| 4.2.3 | S24 | S25 | 4.1.1 FS; 4.2.1 SS | P5 S24: 8h; P5 S25: 8h; P7 S24: 8h; P7 S25: 16h | 40 |
| 4.3.1 | S23 | S25 | 4.1.1 FS | P6 S23: 20h; P6 S24: 32h; P6 S25: 12h; P7 S25: 8h | 72 |
| 4.3.2 | S25 | S26 | 4.2.1 FS; 4.2.3 SS; 4.2.3 FF | P4 S25: 8h; P7 S25: 8h; P7 S26: 16h; P8 S25: 8h; P8 S26: 16h | 56 |
| 4.4.1 | S24 | S26 | 4.2.1 SS; 4.2.1 FF; 4.2.2 SS; 4.2.2 FF; 4.2.3 SS; 4.2.3 FF; 4.3.1 SS; 4.3.1 FF; 4.3.2 FF | P3 S24: 8h; P3 S25: 16h; P3 S26: 16h; P4 S24: 16h; P4 S25: 16h; P4 S26: 16h; P5 S25: 16h | 104 |
| 4.4.2 | S26 | S26 | 4.4.1 FF; 4.2.1 FF; 4.2.2 FF; 4.2.3 FF; 4.3.1 FF; 4.3.2 FF; 4.4.1 SS | P1 S26: 24h; P7 S26: 8h | 32 |

## Intervalos úteis

0–8 = D1, 8–16 = D2, 16–24 = D3, 24–32 = D4, 32–40 = D5.

| Semana | Profissional | WBS | Início útil | Fim útil | Horas |
|---:|---|---|---:|---:|---:|
| 22 | P2 | 4.1.1 | 0 | 16 | 16 |
| 22 | P7 | 4.1.1 | 0 | 32 | 32 |
| 23 | P2 | 4.2.1 | 0 | 16 | 16 |
| 23 | P4 | 4.2.1 | 0 | 8 | 8 |
| 23 | P5 | 4.2.2 | 0 | 24 | 24 |
| 23 | P6 | 4.2.2 | 0 | 12 | 12 |
| 23 | P6 | 4.3.1 | 12 | 32 | 20 |
| 23 | P7 | 4.2.1 | 0 | 24 | 24 |
| 23 | P7 | 4.2.2 | 24 | 32 | 8 |
| 24 | P3 | 4.4.1 | 8 | 16 | 8 |
| 24 | P4 | 4.4.1 | 8 | 24 | 16 |
| 24 | P5 | 4.2.2 | 0 | 24 | 24 |
| 24 | P5 | 4.2.3 | 24 | 32 | 8 |
| 24 | P6 | 4.3.1 | 0 | 32 | 32 |
| 24 | P7 | 4.2.1 | 8 | 24 | 16 |
| 24 | P7 | 4.2.2 | 24 | 32 | 8 |
| 24 | P7 | 4.2.3 | 0 | 8 | 8 |
| 25 | P3 | 4.4.1 | 0 | 16 | 16 |
| 25 | P4 | 4.3.2 | 0 | 8 | 8 |
| 25 | P4 | 4.4.1 | 8 | 24 | 16 |
| 25 | P5 | 4.2.2 | 0 | 8 | 8 |
| 25 | P5 | 4.2.3 | 8 | 16 | 8 |
| 25 | P5 | 4.4.1 | 16 | 32 | 16 |
| 25 | P6 | 4.3.1 | 0 | 12 | 12 |
| 25 | P7 | 4.2.3 | 0 | 16 | 16 |
| 25 | P7 | 4.3.1 | 16 | 24 | 8 |
| 25 | P7 | 4.3.2 | 24 | 32 | 8 |
| 25 | P8 | 4.3.2 | 16 | 24 | 8 |
| 26 | P1 | 4.4.2 | 0 | 4 | 4 |
| 26 | P1 | 4.4.2 | 20 | 40 | 20 |
| 26 | P3 | 4.4.1 | 0 | 16 | 16 |
| 26 | P4 | 4.4.1 | 4 | 20 | 16 |
| 26 | P7 | 4.3.2 | 0 | 16 | 16 |
| 26 | P7 | 4.4.2 | 20 | 28 | 8 |
| 26 | P8 | 4.3.2 | 0 | 16 | 16 |

## Carga semanal (h)

| Semana | P1 | P2 | P3 | P4 | P5 | P6 | P7 | P8 | Total |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| S22 | 0 | 16 | 0 | 0 | 0 | 0 | 32 | 0 | 48 |
| S23 | 0 | 16 | 0 | 8 | 24 | 32 | 32 | 0 | 112 |
| S24 | 0 | 0 | 8 | 16 | 32 | 32 | 32 | 0 | 120 |
| S25 | 0 | 0 | 16 | 24 | 32 | 12 | 32 | 8 | 124 |
| S26 | 24 | 0 | 16 | 16 | 0 | 0 | 24 | 16 | 96 |

Total F4 = 500h, P7 = 152h (95% da capacidade da fase). Intervalos validados sem dupla alocação, 8h/dia e 32h/semana. Proposta condicionada a entregas parciais e aprovação humana.
