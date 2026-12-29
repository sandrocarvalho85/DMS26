# DMS26 — Cronograma V2: fases 1 e 2 — validação do bloco A

Data: 28/12/2026. Fonte: resposta do agente IAedu, colada nesta conversa. A tabela original das 17 tarefas foi recebida integralmente; a observação final foi truncada. Este registro consolida o cronograma com as correções explícitas de precedência e alocação intra-semanal, sem alterar as alocações semanais do agente, pessoas ou horas. Não é uma transcrição literal.

## Ajustes de validação

- Em S5, a tarefa 2.2.1 tem 28 h de P3; se 2.3.1, 2.4.1 e 2.4.2 (16 h cada) só começassem após conclusão integral, restariam apenas 12 h úteis na semana. Ajuste: SS + FF, com entrega parcial das decisões de arquitetura após 16 h de P3; protótipos, segurança e contratos podem começar com a ERS aprovada e essas decisões preliminares. A especificação final aguarda arquitetura completa. Nenhuma hora foi alterada.
- 1.2.3 pode iniciar em paralelo à análise de segurança (1.2.2), mas termina após os critérios de conformidade inicial (SS + FF). P6 completa os critérios antes de concluir sua contribuição na integração.
- 2.2.2 começa depois de 28 h de arquitetura em S5 (D4, hora útil 4). P3 usa as 4 h seguintes; as demais horas ficam em S6. A arquitetura de coedição inicia após o modelo documental completo, em S6 D4.
- P7 pode rever os rascunhos da ERS e do DAS enquanto são consolidados; a aprovação por P1 ocorre após todos os entregáveis e revisões. M1 fim S4; M2 fim S8. O encerramento formal de M2 ocorre ao final da semana após a aprovação operacional.
- Limites conferidos pelos intervalos úteis abaixo: ausência de dupla alocação, 8 h/dia e 32 h/semana. Condicionado à entrega parcial de arquitetura prevista. Reserva de 3 semanas ainda não posicionada.

## Cronograma consolidado (17 tarefas)

| WBS | Início | Fim | Predecessoras (FS/SS/FF) | Horas por profissional e semana | Total |
|---|---:|---:|---|---|---:|
| 1.1.1 | S1 | S1 | — | P1 S1: 24h | 24 |
| 1.1.2 | S1 | S2 | 1.1.1 FS | P1 S1: 8h; P1 S2: 8h; P2 S1: 4h | 20 |
| 1.2.1 | S1 | S2 | 1.1.2 SS; 1.1.2 FF | P2 S1: 8h; P2 S2: 32h; P7 S2: 8h | 48 |
| 1.2.2 | S2 | S3 | 1.1.2 FS | P6 S2: 32h; P6 S3: 4h; P7 S3: 8h | 44 |
| 1.2.3 | S2 | S3 | 1.1.2 FS; 1.2.2 SS; 1.2.2 FF | P5 S2: 32h; P5 S3: 8h; P6 S3: 16h | 56 |
| 1.2.4 | S3 | S3 | 1.1.2 FS | P2 S3: 24h; P7 S3: 8h | 32 |
| 1.3.1 | S3 | S4 | 1.2.1 FS; 1.2.2 FS; 1.2.3 FS; 1.2.4 FS | P2 S3: 8h; P2 S4: 24h; P7 S4: 8h | 40 |
| 1.3.2 | S4 | S4 | 1.3.1 FS | P1 S4: 16h | 16 |
| 2.1.1 | S5 | S8 | 1.3.2 FS | P1 S5: 8h; P1 S6: 4h; P1 S7: 4h; P1 S8: 4h | 20 |
| 2.2.1 | S5 | S5 | 1.3.2 FS | P3 S5: 28h; P8 S5: 24h | 52 |
| 2.2.2 | S5 | S6 | 2.2.1 FS | P3 S5: 4h; P3 S6: 24h; P4 S6: 12h | 40 |
| 2.2.3 | S6 | S7 | 2.2.2 FS | P3 S6: 8h; P3 S7: 28h; P4 S6: 8h; P4 S7: 12h; P6 S7: 8h | 64 |
| 2.3.1 | S5 | S6 | 2.2.1 SS; 2.2.1 FF | P2 S5: 16h; P2 S6: 32h; P7 S6: 8h | 56 |
| 2.3.2 | S7 | S7 | 2.3.1 FS | P2 S7: 32h | 32 |
| 2.4.1 | S5 | S7 | 2.2.1 SS; 2.2.1 FF | P6 S5: 16h; P6 S6: 28h; P6 S7: 8h; P7 S7: 8h; P8 S6: 8h | 68 |
| 2.4.2 | S5 | S6 | 1.2.3 FS; 2.2.1 SS; 2.2.1 FF | P5 S5: 16h; P5 S6: 28h | 44 |
| 2.5.1 | S8 | S8 | 2.2.2 FS; 2.2.3 FS; 2.3.1 FS; 2.3.2 FS; 2.4.1 FS; 2.4.2 FS; 2.1.1 FF | P1 S8: 12h; P3 S8: 24h; P7 S8: 8h | 44 |

## Intervalos úteis para conferência diária

Hora inicial e final referem-se a uma semana de 40 horas úteis (0–8 = D1, 8–16 = D2, 16–24 = D3, 24–32 = D4, 32–40 = D5). Não são horários de relógio.

| Semana | Profissional | WBS | Início útil | Fim útil | Horas |
|---:|---|---|---:|---:|---:|
| 1 | P1 | 1.1.1 | 0 | 24 | 24 |
| 1 | P1 | 1.1.2 | 24 | 32 | 8 |
| 1 | P2 | 1.1.2 | 24 | 28 | 4 |
| 1 | P2 | 1.2.1 | 32 | 40 | 8 |
| 2 | P1 | 1.1.2 | 0 | 8 | 8 |
| 2 | P2 | 1.2.1 | 0 | 32 | 32 |
| 2 | P5 | 1.2.3 | 8 | 40 | 32 |
| 2 | P6 | 1.2.2 | 8 | 40 | 32 |
| 2 | P7 | 1.2.1 | 24 | 32 | 8 |
| 3 | P2 | 1.2.4 | 0 | 24 | 24 |
| 3 | P2 | 1.3.1 | 24 | 32 | 8 |
| 3 | P5 | 1.2.3 | 0 | 8 | 8 |
| 3 | P6 | 1.2.2 | 0 | 4 | 4 |
| 3 | P6 | 1.2.3 | 8 | 24 | 16 |
| 3 | P7 | 1.2.2 | 0 | 8 | 8 |
| 3 | P7 | 1.2.4 | 8 | 16 | 8 |
| 4 | P1 | 1.3.2 | 24 | 40 | 16 |
| 4 | P2 | 1.3.1 | 0 | 24 | 24 |
| 4 | P7 | 1.3.1 | 16 | 24 | 8 |
| 5 | P1 | 2.1.1 | 0 | 8 | 8 |
| 5 | P2 | 2.3.1 | 16 | 32 | 16 |
| 5 | P3 | 2.2.1 | 0 | 28 | 28 |
| 5 | P3 | 2.2.2 | 28 | 32 | 4 |
| 5 | P5 | 2.4.2 | 16 | 32 | 16 |
| 5 | P6 | 2.4.1 | 16 | 32 | 16 |
| 5 | P8 | 2.2.1 | 0 | 24 | 24 |
| 6 | P1 | 2.1.1 | 0 | 4 | 4 |
| 6 | P2 | 2.3.1 | 0 | 32 | 32 |
| 6 | P3 | 2.2.2 | 0 | 24 | 24 |
| 6 | P3 | 2.2.3 | 24 | 32 | 8 |
| 6 | P4 | 2.2.2 | 0 | 12 | 12 |
| 6 | P4 | 2.2.3 | 24 | 32 | 8 |
| 6 | P5 | 2.4.2 | 0 | 28 | 28 |
| 6 | P6 | 2.4.1 | 0 | 28 | 28 |
| 6 | P7 | 2.3.1 | 24 | 32 | 8 |
| 6 | P8 | 2.4.1 | 0 | 8 | 8 |
| 7 | P1 | 2.1.1 | 0 | 4 | 4 |
| 7 | P2 | 2.3.2 | 0 | 32 | 32 |
| 7 | P3 | 2.2.3 | 0 | 28 | 28 |
| 7 | P4 | 2.2.3 | 0 | 12 | 12 |
| 7 | P6 | 2.2.3 | 8 | 16 | 8 |
| 7 | P6 | 2.4.1 | 20 | 28 | 8 |
| 7 | P7 | 2.4.1 | 20 | 28 | 8 |
| 8 | P1 | 2.1.1 | 0 | 4 | 4 |
| 8 | P1 | 2.5.1 | 24 | 36 | 12 |
| 8 | P3 | 2.5.1 | 0 | 24 | 24 |
| 8 | P7 | 2.5.1 | 16 | 24 | 8 |

## Carga semanal (horas)

| Semana | P1 | P2 | P3 | P4 | P5 | P6 | P7 | P8 | Total |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| S1 | 32 | 12 | 0 | 0 | 0 | 0 | 0 | 0 | 44 |
| S2 | 8 | 32 | 0 | 0 | 32 | 32 | 8 | 0 | 112 |
| S3 | 0 | 32 | 0 | 0 | 8 | 20 | 16 | 0 | 76 |
| S4 | 16 | 24 | 0 | 0 | 0 | 0 | 8 | 0 | 48 |
| S5 | 8 | 16 | 32 | 0 | 16 | 16 | 0 | 24 | 112 |
| S6 | 4 | 32 | 32 | 20 | 28 | 28 | 8 | 8 | 160 |
| S7 | 4 | 32 | 28 | 12 | 0 | 16 | 8 | 0 | 100 |
| S8 | 16 | 0 | 24 | 0 | 0 | 0 | 8 | 0 | 48 |

Total F1 = 280 h; F2 = 420 h; bloco A = 700 h.
