# DMS26 — Cronograma V2: fases 5 e 6 — validação do bloco C2

Data: 28/12/2026. Fonte: resposta IAedu na conversa; proposta condicionada à validação humana. As 12 tarefas, 310 h, pessoas e fases foram preservadas.

## Ajustes explícitos

- Em S28 a sequência integral de configuração (22 h), implantação e smoke tests, treino e aprovação não cabia nas 40 h úteis. Redistribuídas 18 h de P5 da configuração para S27 (preparação não produtiva após aprovação do plano); ativação final 4 h em S28. O ambiente produtivo só é alterado após aprovação do plano/rollback.
- Antecipadas 8 h de treino de P2 para S27, em homologação. O piloto inicia após ativação, fica disponível na hora útil 12 da S28 e os smoke tests fecham na hora 24. Manual fecha na hora 26, treino prático fecha na hora 34. P1 prepara validação antes, assina somente nas horas 34–40. M5 no fim de S28.
- Em S30, P8 conclui incidentes na hora 12 e plano de suporte na hora 28. P1 prepara a transferência nas horas 0–8 e efetua transferência/aceite nas horas 28–40; M6 no fim da S30.
- Ajustadas relações SS/FF/FS para refletir preparativos e fechos efetivos; atividades produtivas e aceitações continuam condicionadas. P8 soma 60 h de 64 h disponíveis em F6. Sem alterações de esforço ou de equipe.

## Cronograma consolidado

| WBS | Início | Fim | Predecessoras (FS/SS/FF) | Horas por profissional e semana | Total |
|---|---:|---:|---|---|---:|
| 5.1.1 | S27 | S27 | M4 FS | P1 S27: 16h | 16 |
| 5.1.2 | S27 | S27 | 5.1.1 SS; 5.1.1 FF | P3 S27: 12h; P8 S27: 30h | 42 |
| 5.1.3 | S27 | S28 | 5.1.1 FS; 5.1.2 SS; 5.1.2 FF | P5 S27: 18h; P5 S28: 4h | 22 |
| 5.2.1 | S28 | S28 | 5.1.3 FS | P7 S28: 12h; P8 S28: 16h | 28 |
| 5.2.2 | S27 | S28 | 5.1.1 SS; 5.2.1 FF | P2 S27: 20h; P2 S28: 6h | 26 |
| 5.2.3 | S27 | S28 | 5.2.2 SS; 5.2.2 FF; 5.2.1 FF | P2 S27: 8h; P2 S28: 12h | 20 |
| 5.3.1 | S28 | S28 | 5.2.1 SS; 5.2.1 FF; 5.2.2 FF; 5.2.3 FF | P1 S28: 16h | 16 |
| 6.1.1 | S29 | S29 | M5 FS | P5 S29: 8h; P8 S29: 16h | 24 |
| 6.1.2 | S29 | S30 | 6.1.1 FS | P4 S29: 12h; P4 S30: 12h; P8 S29: 16h; P8 S30: 12h | 52 |
| 6.1.3 | S29 | S29 | M5 FS; 5.1.2 FS | P3 S29: 16h; P6 S29: 8h | 24 |
| 6.2.1 | S30 | S30 | 6.1.2 FS; 6.1.1 FS | P2 S30: 4h; P8 S30: 16h | 20 |
| 6.2.2 | S30 | S30 | 6.1.3 FS; 6.1.2 FF; 6.2.1 FF; 6.1.1 FS | P1 S30: 20h | 20 |

## Intervalos úteis

0–8 = D1; 8–16 = D2; 16–24 = D3; 24–32 = D4; 32–40 = D5.

| Semana | Profissional | WBS | Início útil | Fim útil | Horas |
|---:|---|---|---:|---:|---:|
| 27 | P1 | 5.1.1 | 0 | 16 | 16 |
| 27 | P2 | 5.2.2 | 0 | 20 | 20 |
| 27 | P2 | 5.2.3 | 20 | 28 | 8 |
| 27 | P3 | 5.1.2 | 16 | 28 | 12 |
| 27 | P5 | 5.1.3 | 16 | 34 | 18 |
| 27 | P8 | 5.1.2 | 0 | 6 | 6 |
| 27 | P8 | 5.1.2 | 16 | 40 | 24 |
| 28 | P1 | 5.3.1 | 14 | 24 | 10 |
| 28 | P1 | 5.3.1 | 34 | 40 | 6 |
| 28 | P2 | 5.2.2 | 0 | 4 | 4 |
| 28 | P2 | 5.2.2 | 24 | 26 | 2 |
| 28 | P2 | 5.2.3 | 4 | 8 | 4 |
| 28 | P2 | 5.2.3 | 26 | 34 | 8 |
| 28 | P5 | 5.1.3 | 0 | 4 | 4 |
| 28 | P7 | 5.2.1 | 12 | 24 | 12 |
| 28 | P8 | 5.2.1 | 4 | 20 | 16 |
| 29 | P3 | 6.1.3 | 0 | 16 | 16 |
| 29 | P4 | 6.1.2 | 16 | 28 | 12 |
| 29 | P5 | 6.1.1 | 0 | 8 | 8 |
| 29 | P6 | 6.1.3 | 0 | 8 | 8 |
| 29 | P8 | 6.1.1 | 0 | 16 | 16 |
| 29 | P8 | 6.1.2 | 16 | 32 | 16 |
| 30 | P1 | 6.2.2 | 0 | 8 | 8 |
| 30 | P1 | 6.2.2 | 28 | 40 | 12 |
| 30 | P2 | 6.2.1 | 24 | 28 | 4 |
| 30 | P4 | 6.1.2 | 0 | 12 | 12 |
| 30 | P8 | 6.1.2 | 0 | 12 | 12 |
| 30 | P8 | 6.2.1 | 12 | 28 | 16 |

## Carga semanal (h)

| Semana | P1 | P2 | P3 | P4 | P5 | P6 | P7 | P8 | Total |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| S27 | 16 | 28 | 12 | 0 | 18 | 0 | 0 | 30 | 104 |
| S28 | 16 | 18 | 0 | 0 | 4 | 0 | 12 | 16 | 66 |
| S29 | 0 | 0 | 16 | 12 | 8 | 8 | 0 | 32 | 76 |
| S30 | 20 | 4 | 0 | 12 | 0 | 0 | 0 | 28 | 64 |

F5 = 170 h; F6 = 140 h. Total = 310 h. Sem sobrecarga semanal ou dupla alocação. Linha base global = 3.160 h / 30 semanas, excluindo reservas.
