# DMS26 V2 — Registro e avaliação dos riscos (validado)

Fonte: resposta do agente Analista de Riscos IAedu, recebida no arquivo Texto colado(3).txt. Proposta acadêmica para aprovação pela dupla. Probabilidade e impacto são estimativas ordinais, não probabilidades medidas. Nota P×I: B=1/M=2/A=3; 9 ação imediata, 6 alta prioridade, 1–4 acompanhamento. Não implica gasto ou acionamento automático das reservas. Os 50 RF obrigatórios, as 59 tarefas e os marcos Waterfall permanecem inalterados.

## Revisão humana

- A resposta original tem exatamente 15 riscos (três por categoria), pontuações aritmeticamente corretas e cada ID aparece uma vez na matriz. Distribuição original: 2 riscos nota 9, 9 nota 6, 2 nota 4, 2 nota 2.
- R03: impacto M→A (nota 4→6), porque não cumprir critérios obrigatórios de desempenho pode impedir homologação M4 e atrasar implantação. Probabilidade mantida.
- R13: explicitado o risco de acesso indevido a dados de contratos, com permissões, links restritos, retenção e restauração, mantendo categoria, responsável e nota 6.
- R02, R06 e R09: contingências não podem eliminar RF nem permitir aceite com bloqueadores/cobertura obrigatória incompleta.
- R04: aprovação do marco anterior é condição para iniciar a próxima fase; atraso gera replanejamento, não início com pendência bloqueante. R05: incluir alterações não aprovadas dentro ou fora dos RF.
- R08: responsável passou de P5 para P1 (gestão da capacidade), com P5 como responsável operacional das integrações; R11 separado de falha de API (dificuldade do signatário); R15 alinhado aos marcos M1/M2.
- Demais notas mantidas. Ordem de desempate proposta conforme criticidade, marcos e conformidade, mantendo notas 9 antes de 6, com R03 inserido entre prioridades altas. Esta revisão não reestima o cronograma nem o orçamento.

## Registro consolidado

| ID | Categoria | Risco/evento e efeito | Fase/WBS/RF | Resp. | P | I | Nota | Fundamentação | Mitigação | Gatilho/contingência |
|---|---|---|---|---|---:|---:|---:|---|---|---|

| R01 | Técnico | Se a arquitetura não conciliar corretamente bloqueio forte e coedição simultânea, poderão ocorrer conflitos de edição, perda de revisão ou rejeição em testes. | F2–F4; 2.2.3, 3.3.4, 4.3.2; RF16, RF18 | P3 | 2 | 3 | 6 | P=M pela complexidade explícita; I=A por afetar RF críticos e M3/M4. | Prototipar o fluxo RF16/RF18 em F2 com critérios de aceitação de concorrência, bloqueio, publicação e restauração. | Gatilho: falha em teste concorrente. Contingência: isolar modo afetado, corrigir prioridade alta e solicitar aprovação para consumir reserva se houver impacto em marco. |
| R02 | Técnico | Se contratos OAuth/webhooks ou sandboxes de Google Drive, DocuSign e Jira divergirem do desenho, as integrações podem falhar em F3/F4 e impedir o percurso de contratos. | F2–F5; 2.4.2, 3.5.1–3.5.3, 4.2.2, 5.1.3; RF31–RF39 | P5 | 3 | 3 | 9 | P=A por dependência externa ainda a confirmar; I=A por afetar build, testes e piloto. | Validar contratos API, permissões, quotas e webhooks em sandbox antes do desenvolvimento completo; manter testes automatizados por integração. | Gatilho: erro recorrente de autenticação, webhook ou quota. Contingência: isolar falha, validar alternativa compatível e replanejar mediante aprovação; não excluir RF31–RF39. |
| R03 | Técnico | Se pesquisa, versionamento, dashboards ou edição simultânea tiverem desempenho insuficiente com o volume previsto, a homologação pode falhar nos testes de carga. | F3–F4; 3.2.3, 3.2.4, 3.6.3, 4.3.2; RF06, RF08, RF09, RF18, RF46 | P7 | 2 | 3 | 6 | P=M pelas hipóteses de dimensionamento; I=A se os critérios obrigatórios de desempenho impedirem M4 e atrasarem o piloto. | Definir massas de teste representativas e medir pesquisa, dashboards e concorrência antes de S26. | Gatilho: tempos ou falhas acima do critério de aceitação. Contingência: otimizar consultas/índices, repetir testes e replanejar se necessário; não aprovar M4 com critério obrigatório não atendido. |
| R04 | Gestão de projeto | Se as aprovações formais de M1 ou M2 forem tardias ou inconclusivas, a fase seguinte não poderá iniciar e a cadeia Waterfall poderá atrasar ou sofrer retrabalho. | F1–F2; 1.3.2, 2.5.1; RF01–RF50 | P1 | 2 | 3 | 6 | P=M pela dependência de validação formal; I=A porque afeta cadeia sequencial. | Definir checklist de aceite por marco, pendências bloqueantes e data de decisão antes da reunião formal. | Gatilho: marco com pendências críticas. Contingência: registrar decisão, congelar itens aprovados e submeter replaneamento controlado. |
| R05 | Gestão de projeto | Se pedidos de mudança ampliarem ou reinterpretarem o escopo dos 50 RF sem aprovação, poderá haver dispersão, aumento de esforço e retrabalho. | F1–F5; 1.1.1, 3.1.1; — | P1 | 1 | 2 | 2 | P=B porque há controle de mudanças previsto; I=M por consumir capacidade sem alterar formalmente a linha de base. | Aplicar registro de mudança com impacto em RF, WBS, marco e reserva antes de aceitar qualquer alteração. | Gatilho: solicitação fora da matriz de rastreabilidade. Contingência: classificar como mudança, deferir para aprovação ou rejeitar mantendo baseline. |
| R06 | Gestão de projeto | Se defeitos e regressão acumularem perto de S26, o UAT poderá ser adiado até a correção dos bloqueadores, atrasando M4. | F4; 4.1.1, 4.4.1, 4.4.2; RF01–RF50 | P7 | 2 | 3 | 6 | P=M pela concentração de testes finais; I=A por condicionar M4 e implantação. | Definir severidade, SLA de correção, janela de regressão e critério “sem bloqueador” antes da execução final. | Gatilho: defeitos bloqueadores abertos no ciclo final. Contingência: priorizar correções, congelar mudanças não críticas e replanejar o marco; impedir aceite enquanto houver bloqueador. |
| R07 | Recursos | Se P3 ficar indisponível ou acumular retrabalho em F2/F3, arquitetura, backend, DBA, versionamento e segurança técnica podem atrasar. | F2–F3; 2.2.1–2.2.3, 3.2.1–3.2.4, 3.4.2; RF01–RF10, RF16, RF18, RF24 | P1 | 2 | 3 | 6 | P=M pelos gargalos declarados; I=A por P3 estar em entregas estruturais. | Antecipar revisões técnicas de P3, documentar decisões arquiteturais e limitar retrabalho por aceite formal. | Gatilho: tarefas P3 críticas não concluídas no ciclo planeado. Contingência: redistribuir tarefas compatíveis e submeter uso de reserva de esforço à aprovação. |
| R08 | Recursos | Se P5 acumular dependências de integrações, dados e relatórios em F3/F4, falhas cruzadas podem atrasar homologação das APIs externas. | F3–F4; 3.5.1–3.5.4, 3.6.1–3.6.3, 4.2.2; RF29, RF31–RF39, RF40–RF50 | P1 | 2 | 3 | 6 | P=M pelo volume de WBS em P5; I=A por afetar integrações centrais. | P1 acompanha capacidade de P5 e organiza, com P5, contratos de integração, mocks controlados, revisão cruzada e testes por API antes da integração completa. | Gatilho: fila de integrações com defeitos abertos dependentes de P5. Contingência: sequenciar por percurso crítico de contratos e escalar decisão de prioridade. |
| R09 | Recursos | Se a capacidade de QA em F4 for consumida por reexecuções e defeitos tardios, cobertura de regressão, segurança e UAT pode ficar incompleta. | F4; 4.1.1–4.4.2; RF01–RF50 | P7 | 2 | 3 | 6 | P=M porque P7 está próximo do limite em F4; I=A por M4 exigir homologação dos 50 RF. | Preparar casos de teste e dados antes da janela final; rastrear cobertura por RF e severidade. | Gatilho: cobertura incompleta ou retestes pendentes antes do UAT. Contingência: ordenar retestes por criticidade, reportar lacunas e solicitar reserva/replanejamento para verificar todos os 50 RF antes de M4. |
| R10 | Adoção pelos usuários | Se administradores, gestores e colaboradores não participarem efetivamente de UAT e treino, problemas de usabilidade no percurso de contratos podem surgir só no piloto. | F4–F5; 4.4.2, 5.2.3, 5.3.1; RF01–RF20, RF34–RF39 | P2 | 2 | 3 | 6 | P=M pelo uso efetivo do piloto ser incerteza; I=A por afetar aceite M4/M5. | Confirmar representantes por perfil, roteiro de UAT e presença mínima antes da sessão de aceite. | Gatilho: ausência de perfis-chave ou UAT inconclusivo. Contingência: repetir UAT focado no percurso de contratos e submeter impacto ao controlo de marco. |
| R11 | Adoção pelos usuários | Se partes externas tiverem dificuldade no fluxo de assinatura eletrônica, poderão deixar convites sem resposta e atrasar contratos piloto, mesmo com integração técnica funcional. | F4–F5; 4.2.2, 5.2.3; RF34, RF35, RF36 | P5 | 2 | 2 | 4 | P=M pela dependência de utilizadores externos; I=M por afetar piloto, mas concentrado em RF34–RF36. | Testar roteiro de assinatura com conta externa de teste e instruções simples antes do piloto. | Gatilho: envelope pendente por dificuldade do signatário. Contingência: prestar suporte, reenviar convite quando adequado e acompanhar conclusão. |
| R12 | Adoção pelos usuários | Se utilizadores aplicarem etiquetas, metadados ou pastas de forma inconsistente, pesquisa, relatórios e eficiência do fluxo podem perder valor no piloto. | F5–F6; 5.2.2, 5.2.3, 6.2.1; RF02, RF06, RF07, RF41, RF45 | P2 | 2 | 1 | 2 | P=M por depender de comportamento; I=B por ser corrigível com formação e padrões. | Incluir guia rápido de nomenclatura, exemplos de etiquetas e verificação nos dados piloto. | Gatilho: documentos sem metadados mínimos ou tags divergentes. Contingência: corrigir lote piloto, reforçar formação e atualizar base de conhecimento. |
| R13 | Conformidade | Se controles de permissão, links restritos, retenção ou restauração forem configurados ou validados de modo insuficiente, terceiros não autorizados poderão acessar dados pessoais de contratos, ou cópias poderão permanecer indevidamente retidas, gerando não conformidade. | F1–F6; 1.2.2, 2.4.1, 3.3.1, 3.4.3, 4.3.1, 6.1.3; RF11, RF25–RF27, RF32 | P6 | 2 | 3 | 6 | P=M pelas incertezas de permissões e retenção em cópias; I=A por possível exposição de dados e impacto regulatório/aceitação. | Testar permissões por perfil, links restritos, retenção/eliminação e restauração de cópias com dados fictícios; exigir evidência de testes positivos e negativos. | Gatilho: acesso indevido confirmado em teste ou conflito de retenção/restauração. Contingência: restringir acesso, tratar incidente conforme procedimentos definidos, corrigir e repetir testes antes do aceite. |
| R14 | Conformidade | Se trilha de auditoria, histórico de versão e evidência de aprovador não forem completos, relatórios de auditoria podem ser rejeitados. | F3–F4; 3.4.2, 3.6.2, 4.3.1; RF08, RF15, RF19, RF24, RF49 | P6 | 2 | 3 | 6 | P=M pela integração entre workflow, versões e relatórios; I=A por afetar RF24/RF49 e conformidade. | Definir eventos auditáveis obrigatórios: utilizador, ação, versão, data/hora, aprovação/rejeição e origem da integração. | Gatilho: evento crítico sem log ou relatório inconsistente. Contingência: corrigir esquema/eventos de auditoria e repetir testes de conformidade. |
| R15 | Conformidade | Se o fornecedor RF29 não for selecionado ou não atender aos critérios de integração/conformidade a tempo, a demonstração de conformidade externa pode ficar incompleta. | F1–F5; 1.2.3, 2.4.2, 3.5.4, 4.2.2, 5.1.3; RF29 | P6 | 3 | 3 | 9 | P=A porque fornecedor ainda está a escolher; I=A por RF29 estar no escopo e ligado a auditoria. | Encaminhar seleção do fornecedor RF29 até M1; validar critérios, autenticação, API/webhook, sandbox e evidências antes de aprovar M2. | Gatilho: ausência de fornecedor/contrato API validado até aprovação técnica. Contingência: submeter decisão de fornecedor ou alternativa compatível ao controlo de mudanças, com eventual uso de reserva apenas aprovado. |

## Matriz revisada

| Probabilidade / Impacto | B (1) | M (2) | A (3) |
|---|---|---|---|
| A (3) | — | — | R02, R15 |
| M (2) | R12 | R11 | R01, R03, R04, R06, R07, R08, R09, R10, R13, R14 |
| B (1) | — | R05 | — |

## Ordem de prioridade proposta

| Ordem | ID | Nota | Risco |
|---:|---|---:|---|
| 1 | R15 | 9 | Fornecedor RF29 indisponível |
| 2 | R02 | 9 | Falha de APIs externas |
| 3 | R13 | 6 | Tratamento indevido de dados |
| 4 | R14 | 6 | Auditoria incompleta |
| 5 | R06 | 6 | Defeitos tardios antes do UAT |
| 6 | R09 | 6 | Capacidade de QA insuficiente |
| 7 | R01 | 6 | Conflito na coedição |
| 8 | R03 | 6 | Desempenho insuficiente |
| 9 | R04 | 6 | Atraso na aprovação de marcos |
| 10 | R07 | 6 | Indisponibilidade de P3 |
| 11 | R08 | 6 | Sobrecarga de P5 |
| 12 | R10 | 6 | Participação insuficiente no piloto |
| 13 | R11 | 4 | Dificuldade de assinatura externa |
| 14 | R05 | 2 | Alteração de escopo |
| 15 | R12 | 2 | Metadados inconsistentes |

Total revisado: 2 ação imediata, 10 alta prioridade, 3 acompanhamento. Ações específicas já previstas na WBS são trabalho base; contingências adicionais devem ser submetidas à aprovação de gestão. Revisar a exposição financeira antes de acionar qualquer reserva.
