# DMS26 — Cronograma V2: fase 3, parte 2 (B2) — validação integrada

Data: 28/12/2026. Fonte: resposta do agente IAedu na conversa e registro validado B1. As 9 tarefas e 646 horas de B2 foram recebidas integralmente. Ajustes de validação: sem mudar profissionais, esforço, escopo ou término S21.

- 3.7.1: deslocadas 12h de P2 de S18 para S21. A documentação preliminar começa em S15, mas a versão definitiva incorpora os últimos módulos e integrações após conclusão de 3.4.3 e 3.6.3 nas primeiras 8h úteis de S21 (dependências FF). P2 termina a documentação definitiva na hora útil 20. A consolidação do build (3.7.2) inicia com testes unitários de módulos disponíveis em S20; SS+FF em relação à documentação, não FS integral.
- 3.7.2: P3 e P4 iniciam trabalho final em S21 após a hora útil 8, com os últimos módulos completos. Build integrado disponível para revisão de QA na hora 24 (D4); as 8h finais de P3/P4 (24–32) destinam-se a suporte à execução, correções/validação e consolidação final após revisão simultânea de P7. P1 prepara a aprovação (8h em S21) e dá aceite final nas 4h úteis finais (36–40), após build e documentação completos. M3 no fim de S21. A viabilidade depende de o build integrado estar utilizável em h24 e não surgirem defeitos bloqueantes; eventual atraso requer uso de reserva ou replanejamento.
- 3.6.2: FF adicional de auditoria 3.4.2, com P6 encerrando validação de conformidade após a conclusão dos registros. RF29 pode começar com contratos/controles aprovados e segurança base implementada; validação completa integrada no M3. Sobreposições são premissas técnicas, não afirmações de que o enunciado explicitamente as autorizou.
- 3.5.1 inicia após disponibilidade de sandbox/ambiente mínimo (S9 h4). A preparação de adaptadores para DocuSign/Jira pode anteceder o fechamento dos conectores, usando contratos aprovados e componentes parciais. O fechamento de cada integração e todos os requisitos são verificados no build final e na fase de testes.

## Cronograma consolidado B2

| WBS | Início | Fim | Predecessoras (FS/SS/FF) | Horas por profissional e semana | Total |
|---|---:|---:|---|---|---:|
| 3.5.1 | S9 | S11 | 3.1.2 SS | P5 S9: 24h; P5 S10: 32h; P5 S11: 16h; P8 S11: 8h | 80 |
| 3.5.2 | S11 | S13 | 3.1.2 FS; 3.5.1 SS | P4 S11: 8h; P5 S11: 16h; P5 S12: 32h; P5 S13: 16h | 72 |
| 3.5.3 | S12 | S15 | 3.1.2 FS; 3.5.1 SS; 3.5.2 SS | P4 S12: 8h; P5 S13: 16h; P5 S14: 32h; P5 S15: 8h | 64 |
| 3.5.4 | S13 | S17 | 3.5.1 SS; 3.4.1 FS | P5 S15: 24h; P5 S16: 32h; P5 S17: 8h; P6 S13: 8h; P6 S14: 8h; P6 S15: 8h | 88 |
| 3.6.1 | S17 | S18 | 3.2.4 FS; 3.3.1 FF; 3.3.4 SS | P3 S18: 8h; P5 S17: 24h; P5 S18: 32h | 64 |
| 3.6.2 | S19 | S20 | 3.6.1 FS; 3.4.2 SS; 3.4.2 FF | P5 S19: 32h; P5 S20: 24h; P6 S20: 8h | 64 |
| 3.6.3 | S19 | S21 | 3.6.2 SS; 3.6.2 FF | P4 S19: 24h; P4 S20: 24h; P4 S21: 8h; P5 S20: 8h; P5 S21: 4h; P7 S20: 8h | 76 |
| 3.7.1 | S15 | S21 | 3.2.1 SS; 3.2.2 SS; 3.5.1 SS; 3.2.2 FF; 3.1.2 FF; 3.2.1 FF; 3.4.1 FF; 3.2.3 FF; 3.3.2 FF; 3.3.4 FF; 3.2.4 FF; 3.3.3 FF; 3.3.1 FF; 3.4.2 FF; 3.4.3 FF; 3.5.1 FF; 3.5.2 FF; 3.5.3 FF; 3.5.4 FF; 3.6.1 FF; 3.6.2 FF; 3.6.3 FF | P2 S15: 10h; P2 S16: 16h; P2 S17: 12h; P2 S21: 12h | 50 |
| 3.7.2 | S20 | S21 | 3.7.1 SS; 3.1.1 FF; 3.2.2 FF; 3.1.2 FF; 3.2.1 FF; 3.4.1 FF; 3.2.3 FF; 3.3.2 FF; 3.3.4 FF; 3.2.4 FF; 3.3.3 FF; 3.3.1 FF; 3.4.2 FF; 3.4.3 FF; 3.5.1 FF; 3.5.2 FF; 3.5.3 FF; 3.5.4 FF; 3.6.1 FF; 3.6.2 FF; 3.6.3 FF; 3.7.1 FF | P1 S21: 12h; P3 S21: 24h; P4 S21: 24h; P7 S20: 20h; P7 S21: 8h | 88 |

## Intervalos úteis B2

0–8 = D1, 8–16 = D2, 16–24 = D3, 24–32 = D4, 32–40 = D5.

| Semana | Profissional | WBS | Início útil | Fim útil | Horas |
|---:|---|---|---:|---:|---:|
| 9 | P5 | 3.5.1 | 4 | 28 | 24 |
| 10 | P5 | 3.5.1 | 0 | 32 | 32 |
| 11 | P4 | 3.5.2 | 8 | 16 | 8 |
| 11 | P5 | 3.5.1 | 0 | 16 | 16 |
| 11 | P5 | 3.5.2 | 16 | 32 | 16 |
| 11 | P8 | 3.5.1 | 16 | 24 | 8 |
| 12 | P4 | 3.5.3 | 24 | 32 | 8 |
| 12 | P5 | 3.5.2 | 0 | 32 | 32 |
| 13 | P5 | 3.5.2 | 0 | 16 | 16 |
| 13 | P5 | 3.5.3 | 16 | 32 | 16 |
| 13 | P6 | 3.5.4 | 0 | 8 | 8 |
| 14 | P5 | 3.5.3 | 0 | 32 | 32 |
| 14 | P6 | 3.5.4 | 0 | 8 | 8 |
| 15 | P2 | 3.7.1 | 0 | 10 | 10 |
| 15 | P5 | 3.5.3 | 0 | 8 | 8 |
| 15 | P5 | 3.5.4 | 8 | 32 | 24 |
| 15 | P6 | 3.5.4 | 0 | 8 | 8 |
| 16 | P2 | 3.7.1 | 0 | 16 | 16 |
| 16 | P5 | 3.5.4 | 0 | 32 | 32 |
| 17 | P2 | 3.7.1 | 0 | 12 | 12 |
| 17 | P5 | 3.5.4 | 0 | 8 | 8 |
| 17 | P5 | 3.6.1 | 8 | 32 | 24 |
| 18 | P3 | 3.6.1 | 24 | 32 | 8 |
| 18 | P5 | 3.6.1 | 0 | 32 | 32 |
| 19 | P4 | 3.6.3 | 0 | 24 | 24 |
| 19 | P5 | 3.6.2 | 0 | 32 | 32 |
| 20 | P4 | 3.6.3 | 8 | 32 | 24 |
| 20 | P5 | 3.6.2 | 0 | 24 | 24 |
| 20 | P5 | 3.6.3 | 24 | 32 | 8 |
| 20 | P6 | 3.6.2 | 24 | 32 | 8 |
| 20 | P7 | 3.6.3 | 0 | 8 | 8 |
| 20 | P7 | 3.7.2 | 8 | 28 | 20 |
| 21 | P1 | 3.7.2 | 4 | 12 | 8 |
| 21 | P1 | 3.7.2 | 36 | 40 | 4 |
| 21 | P2 | 3.7.1 | 8 | 20 | 12 |
| 21 | P3 | 3.7.2 | 8 | 32 | 24 |
| 21 | P4 | 3.6.3 | 0 | 8 | 8 |
| 21 | P4 | 3.7.2 | 8 | 32 | 24 |
| 21 | P5 | 3.6.3 | 0 | 4 | 4 |
| 21 | P7 | 3.7.2 | 24 | 32 | 8 |

## Carga semanal consolidada B1+B2 (h)

| Semana | P1 | P2 | P3 | P4 | P5 | P6 | P7 | P8 | Total |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| S9 | 8 | 0 | 0 | 32 | 24 | 0 | 0 | 32 | 96 |
| S10 | 8 | 0 | 32 | 32 | 32 | 0 | 0 | 32 | 136 |
| S11 | 4 | 0 | 32 | 16 | 32 | 32 | 0 | 24 | 140 |
| S12 | 4 | 0 | 32 | 32 | 32 | 32 | 0 | 0 | 132 |
| S13 | 4 | 0 | 32 | 32 | 32 | 8 | 0 | 0 | 108 |
| S14 | 4 | 0 | 32 | 32 | 32 | 8 | 8 | 0 | 116 |
| S15 | 6 | 10 | 32 | 32 | 32 | 8 | 0 | 0 | 120 |
| S16 | 6 | 16 | 32 | 32 | 32 | 0 | 0 | 0 | 118 |
| S17 | 6 | 20 | 32 | 32 | 32 | 20 | 8 | 0 | 150 |
| S18 | 6 | 0 | 32 | 32 | 32 | 24 | 8 | 16 | 150 |
| S19 | 6 | 0 | 32 | 24 | 32 | 24 | 0 | 0 | 118 |
| S20 | 6 | 0 | 32 | 32 | 32 | 32 | 28 | 0 | 162 |
| S21 | 16 | 12 | 32 | 32 | 4 | 0 | 8 | 0 | 104 |

Total B1 = 1.004h; B2 = 646h; F3 = 1.650h. 22 tarefas, nenhum profissional acima de 32h/semana ou 8h/dia; intervalos sem dupla alocação na mesma pessoa. As precedências explícitas B2 foram conferidas. Cronograma base sujeito a premissas descritas e validação humana.
