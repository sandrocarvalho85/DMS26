# DMS26 — Registro da revisão da linha de base

Data: 28/12/2026. Agente: 01 - Planejador de Projeto - IAedu (Langflow Desktop).

Este registro sintetiza a segunda auditoria técnica apresentada pelo agente nesta conversa; não é uma transcrição literal. A primeira auditoria não tinha recebido a WBS e os requisitos completos; a segunda recebeu uma solicitação autossuficiente com RF01–RF50, 59 tarefas e suas alocações originais. A resposta integral está registrada na conversa. A linha de base anterior (24 semanas, 2.076 h) e seu Gantt devem ser preservados como evidência da primeira iteração; não são a versão final.

## Resultado da auditoria

O agente confirmou a cobertura nominal dos 50 RF. Recomendou detalhar/reforçar atividades existentes (especialmente 2.2.3, 3.3.4, 4.3.2, 2.4.1, 3.4.1–3.4.3, 3.5.1–3.5.4, 4.2.2 e 3.6.1–3.6.3), sem impor novos requisitos funcionais. Premissa de editor existente embutido: edição exclusiva com bloqueio forte e sessão de coedição simultânea com controle de versão/publicação, a validar tecnicamente.

| Fase | Semanas anteriores | Horas anteriores | Semanas propostas | Horas base propostas |
|---|---:|---:|---:|---:|
| Requisitos | 3 | 188 | 4 | 280 |
| Projeto e arquitetura | 3 | 276 | 4 | 420 |
| Desenvolvimento | 10 | 1052 | 13 | 1650 |
| Testes | 4 | 312 | 5 | 500 |
| Implantação | 2 | 144 | 2 | 170 |
| Manutenção inicial | 2 | 104 | 2 | 140 |
| Total | 24 | 2076 | 30 | 3160 |

Revisão aritmética: +6 semanas base (25%); +1.084 h base (52,2%). Reserva proposta: 15% de 3.160 h = 474 h; exposição máxima estimada de esforço de 3.634 h, sem integrar a reserva na WBS ou alocar horas fictícias. Reserva de calendário proposta: 3 semanas adicionais, total de 33 semanas incluindo reserva, não equivalentes automaticamente às 474 h. Se o esforço ou a concentração por perfil exceder a capacidade da reserva, replanejar. Não duplicar contingência na etapa de orçamento; valorar a reserva de modo explícito, uma única vez para o mesmo risco.

## Hipótese de trabalho para próxima etapa

A dupla deve confirmar a adoção de 30 semanas base e 3.160 h antes de formalizar a linha de base. A reestimativa das 59 tarefas, os papéis, a capacidade por pessoa (32 h/semana e 8 h/dia no máximo) e as dependências ainda não foram validados para essa nova hipótese. Possíveis reforços: P3 arquitetura/backend/DBA, P4 full-stack/frontend, P5 integrações/dados, P6 segurança/conformidade e P7 QA. A equipe de oito é multidisciplinar e sob demanda, não oito pessoas integralmente alocadas. Mudanças de pessoas devem ser justificadas.

A reserva de calendário será posicionada no Gantt após a reestimativa e análise dos gargalos (pode ser distribuída como buffers de fase; não inserir uma sétima fase Waterfall). Manter M1–M6 e dependência estrita entre as seis fases.

Premissas pendentes: componente de edição/coedição, fornecedor RF29, stack, volumes, critérios quantitativos de desempenho, acesso às sandboxes e critérios formais de aceitação.

Próxima etapa: revisão detalhada de esforço e responsabilidades de cada tarefa, depois cronograma nivelado e Gantt versão 2, orçamento e riscos. Não apresentar a proposta como aprovada ou comprovadamente exequível antes da validação.
