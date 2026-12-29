# DMS26 — Cronograma V2: fase 3, parte 1 (B1)

Data: 28/12/2026. Fonte: resposta do agente IAedu nesta conversa. A tabela abaixo consolida as 13 tarefas, preservando todas as alocações e semanas propostas. Foram reforçadas as dependências explícitas de 3.2.2 (FF de 3.2.1; prototipagem inicial contra contrato de upload, integração final posterior) e 3.2.4 (FS de 3.2.3; ambos podem executar na S14 em sequência). Todas as horas foram conferidas com a WBS V2, sem sobrecarga individual de 32h/semana ou de 8h/dia. Viabilidade do bloco B1 isoladamente; a fase completa exige validar B2 junto com B1.

Premissas: na S9, 3.1.2 disponibiliza ambiente mínimo após as primeiras 4 horas úteis a P4; P4 pode começar com contratos definidos e mocks para edição direta, mesmo antes do núcleo documental concluído. A integração final de 3.2.2 depende do upload disponível e concluído. 3.3.3 prepara fluxos em paralelo, com validação final por P2 após permissões; 3.3.4 prepara coedição antes das versões e permissões completas, fecha após ambas. P7 valida entregas parciais de coedição em S17–S18; a validação integrada final ocorrerá em 3.7.2. 3.4.3 aguarda auditoria e conclusão de segurança para terminar. P3 termina 3.4.3 em S21 nas primeiras 8 h; 3.7.2 deve incorporar esse resultado antes de aprovar M3. Reservar P3 e P4 para build/testes, sem tratar a reserva de capacidade como contingência.

| WBS | Início | Fim | Predecessoras (FS/SS/FF) | Horas por profissional e semana | Total |
|---|---:|---:|---|---|---:|
| 3.1.1 | S9 | S21 | M2 FS | P1 S9: 8h; P1 S10: 8h; P1 S11: 4h; P1 S12: 4h; P1 S13: 4h; P1 S14: 4h; P1 S15: 6h; P1 S16: 6h; P1 S17: 6h; P1 S18: 6h; P1 S19: 6h; P1 S20: 6h; P1 S21: 4h | 72 |
| 3.1.2 | S9 | S10 | 3.1.1 SS | P8 S9: 32h; P8 S10: 32h | 64 |
| 3.2.1 | S10 | S11 | 3.1.2 SS; 3.1.2 FF | P3 S10: 32h; P3 S11: 32h | 64 |
| 3.2.2 | S9 | S12 | 3.1.2 SS; 3.1.2 FF; 3.2.1 FF | P3 S12: 16h; P4 S9: 32h; P4 S10: 32h; P4 S11: 8h | 88 |
| 3.2.3 | S12 | S14 | 3.2.1 FS | P3 S12: 16h; P3 S13: 32h; P3 S14: 12h | 60 |
| 3.2.4 | S14 | S16 | 3.2.1 FS; 3.2.2 FS; 3.2.3 FS | P3 S14: 20h; P3 S15: 24h; P3 S16: 16h | 60 |
| 3.3.1 | S15 | S17 | 3.2.1 FS; 3.4.1 FS | P3 S15: 8h; P3 S16: 16h; P3 S17: 32h; P6 S17: 8h | 64 |
| 3.3.2 | S12 | S14 | 3.2.1 FS; 3.4.1 SS; 3.4.1 FF | P4 S12: 24h; P4 S13: 24h; P7 S14: 8h | 56 |
| 3.3.3 | S14 | S17 | 3.3.2 FF; 3.3.1 FF | P2 S17: 8h; P4 S14: 24h; P4 S15: 24h; P4 S16: 24h | 80 |
| 3.3.4 | S13 | S19 | 3.2.2 FS; 3.2.4 FF; 3.3.1 FF | P3 S18: 24h; P3 S19: 8h; P4 S13: 8h; P4 S14: 8h; P4 S15: 8h; P4 S16: 8h; P4 S17: 32h; P4 S18: 32h; P7 S17: 8h; P7 S18: 8h; P8 S18: 16h | 160 |
| 3.4.1 | S11 | S12 | 3.1.2 FS | P6 S11: 32h; P6 S12: 32h; P8 S11: 16h | 80 |
| 3.4.2 | S17 | S20 | 3.4.1 FS | P3 S19: 24h; P3 S20: 24h; P6 S17: 12h | 60 |
| 3.4.3 | S18 | S21 | 3.2.4 FS; 3.3.1 FS; 3.4.1 FS; 3.4.2 FF | P3 S20: 8h; P3 S21: 8h; P4 S20: 8h; P6 S18: 24h; P6 S19: 24h; P6 S20: 24h | 96 |

Total: 1.004h.

## Intervalos úteis (proposta de validação)

0–8 = D1, 8–16 = D2, 16–24 = D3, 24–32 = D4, 32–40 = D5.

| Semana | Profissional | WBS | Início útil | Fim útil | Horas |
|---:|---|---|---:|---:|---:|
| 9 | P1 | 3.1.1 | 0 | 8 | 8 |
| 9 | P4 | 3.2.2 | 4 | 36 | 32 |
| 9 | P8 | 3.1.2 | 0 | 32 | 32 |
| 10 | P1 | 3.1.1 | 0 | 8 | 8 |
| 10 | P3 | 3.2.1 | 0 | 32 | 32 |
| 10 | P4 | 3.2.2 | 0 | 32 | 32 |
| 10 | P8 | 3.1.2 | 0 | 32 | 32 |
| 11 | P1 | 3.1.1 | 0 | 4 | 4 |
| 11 | P3 | 3.2.1 | 0 | 32 | 32 |
| 11 | P4 | 3.2.2 | 0 | 8 | 8 |
| 11 | P6 | 3.4.1 | 0 | 32 | 32 |
| 11 | P8 | 3.4.1 | 0 | 16 | 16 |
| 12 | P1 | 3.1.1 | 0 | 4 | 4 |
| 12 | P3 | 3.2.2 | 0 | 16 | 16 |
| 12 | P3 | 3.2.3 | 16 | 32 | 16 |
| 12 | P4 | 3.3.2 | 0 | 24 | 24 |
| 12 | P6 | 3.4.1 | 0 | 32 | 32 |
| 13 | P1 | 3.1.1 | 0 | 4 | 4 |
| 13 | P3 | 3.2.3 | 0 | 32 | 32 |
| 13 | P4 | 3.3.2 | 0 | 24 | 24 |
| 13 | P4 | 3.3.4 | 24 | 32 | 8 |
| 14 | P1 | 3.1.1 | 0 | 4 | 4 |
| 14 | P3 | 3.2.3 | 0 | 12 | 12 |
| 14 | P3 | 3.2.4 | 12 | 32 | 20 |
| 14 | P4 | 3.3.3 | 8 | 32 | 24 |
| 14 | P4 | 3.3.4 | 0 | 8 | 8 |
| 14 | P7 | 3.3.2 | 0 | 8 | 8 |
| 15 | P1 | 3.1.1 | 0 | 6 | 6 |
| 15 | P3 | 3.2.4 | 0 | 24 | 24 |
| 15 | P3 | 3.3.1 | 24 | 32 | 8 |
| 15 | P4 | 3.3.3 | 0 | 24 | 24 |
| 15 | P4 | 3.3.4 | 24 | 32 | 8 |
| 16 | P1 | 3.1.1 | 0 | 6 | 6 |
| 16 | P3 | 3.2.4 | 0 | 16 | 16 |
| 16 | P3 | 3.3.1 | 16 | 32 | 16 |
| 16 | P4 | 3.3.3 | 0 | 24 | 24 |
| 16 | P4 | 3.3.4 | 24 | 32 | 8 |
| 17 | P1 | 3.1.1 | 0 | 6 | 6 |
| 17 | P2 | 3.3.3 | 32 | 40 | 8 |
| 17 | P3 | 3.3.1 | 0 | 32 | 32 |
| 17 | P4 | 3.3.4 | 0 | 32 | 32 |
| 17 | P6 | 3.3.1 | 0 | 8 | 8 |
| 17 | P6 | 3.4.2 | 8 | 20 | 12 |
| 17 | P7 | 3.3.4 | 24 | 32 | 8 |
| 18 | P1 | 3.1.1 | 0 | 6 | 6 |
| 18 | P3 | 3.3.4 | 0 | 24 | 24 |
| 18 | P4 | 3.3.4 | 0 | 32 | 32 |
| 18 | P6 | 3.4.3 | 0 | 24 | 24 |
| 18 | P7 | 3.3.4 | 24 | 32 | 8 |
| 18 | P8 | 3.3.4 | 0 | 16 | 16 |
| 19 | P1 | 3.1.1 | 0 | 6 | 6 |
| 19 | P3 | 3.3.4 | 0 | 8 | 8 |
| 19 | P3 | 3.4.2 | 8 | 32 | 24 |
| 19 | P6 | 3.4.3 | 0 | 24 | 24 |
| 20 | P1 | 3.1.1 | 0 | 6 | 6 |
| 20 | P3 | 3.4.2 | 0 | 24 | 24 |
| 20 | P3 | 3.4.3 | 24 | 32 | 8 |
| 20 | P4 | 3.4.3 | 0 | 8 | 8 |
| 20 | P6 | 3.4.3 | 0 | 24 | 24 |
| 21 | P1 | 3.1.1 | 0 | 4 | 4 |
| 21 | P3 | 3.4.3 | 0 | 8 | 8 |

## Capacidade restante para B2 (h)

| Semana | P1 | P2 | P3 | P4 | P5 | P6 | P7 | P8 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| S9 | 24 | 32 | 32 | 0 | 32 | 32 | 32 | 0 |
| S10 | 24 | 32 | 0 | 0 | 32 | 32 | 32 | 0 |
| S11 | 28 | 32 | 0 | 24 | 32 | 0 | 32 | 16 |
| S12 | 28 | 32 | 0 | 8 | 32 | 0 | 32 | 32 |
| S13 | 28 | 32 | 0 | 0 | 32 | 32 | 32 | 32 |
| S14 | 28 | 32 | 0 | 0 | 32 | 32 | 24 | 32 |
| S15 | 26 | 32 | 0 | 0 | 32 | 32 | 32 | 32 |
| S16 | 26 | 32 | 0 | 0 | 32 | 32 | 32 | 32 |
| S17 | 26 | 24 | 0 | 0 | 32 | 12 | 24 | 32 |
| S18 | 26 | 32 | 8 | 0 | 32 | 8 | 24 | 16 |
| S19 | 26 | 32 | 0 | 32 | 32 | 8 | 32 | 32 |
| S20 | 26 | 32 | 0 | 24 | 32 | 8 | 32 | 32 |
| S21 | 28 | 32 | 24 | 32 | 32 | 32 | 32 | 32 |
