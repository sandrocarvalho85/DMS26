# DMS26 — Reestimativa V2 da WBS e equipe: registro validado

Data: 28/12/2026. Fonte: resposta do agente 01 - Planejador de Projeto - IAedu, colada nesta conversa. A tabela das 59 tarefas veio completa; a resposta foi interrompida durante a tabela de capacidade de P7. Este registro consolida a tabela fornecida (com os nomes das tarefas e RF recuperados da WBS original) e calcula independentemente as tabelas de fechamento, não inventando a continuação da resposta do agente. Proposta sujeita à validação humana e ao nivelamento semanal.

## Tarefas

| WBS | Atividade | RF | Horas anteriores | Alocação nova | Novo esforço (h) | Justificativa do agente |
|---|---|---|---:|---|---:|---|
| 1.1.1 | Elaborar termo de abertura, plano de comunicação e controle de mudanças | — | 16 | P1: 24 h | 24 | Reforço de governação e controlo de mudanças. |
| 1.1.2 | Alinhar cenário piloto (gestão de contratos) e perfis de usuários com stakeholders | — | 16 | P1: 16 h; P2: 4 h | 20 | Maior alinhamento do piloto com perfis e escopo completo. |
| 1.2.1 | Levantar requisitos de gestão documental, colaboração e fluxo de trabalho | RF01–RF20 | 32 | P2: 40 h; P7: 8 h | 48 | Inclusão antecipada de critérios de aceitação. |
| 1.2.2 | Levantar requisitos de segurança, auditoria, retenção, marcas d'água e RGPD | RF21–RF28, RF30 | 28 | P6: 36 h; P7: 8 h | 44 | Reforço em segurança, auditoria, retenção e RGPD. |
| 1.2.3 | Especificar requisitos de integrações (Google Drive, DocuSign, Jira e conformidade) e apoiar seleção do fornecedor de RF29 | RF29, RF31–RF39 | 36 | P5: 40 h; P6: 16 h | 56 | Maior incerteza em RF29, sandboxes e contratos externos. |
| 1.2.4 | Levantar requisitos de análise de dados, painéis, exportações e relatórios | RF40–RF50 | 20 | P2: 24 h; P7: 8 h | 32 | Critérios de aceitação para relatórios, dashboards e exportações. |
| 1.3.1 | Consolidar ERS, critérios de aceitação e matriz de rastreabilidade | RF01–RF50 | 24 | P2: 32 h; P7: 8 h | 40 | Rastreabilidade RF01–RF50 e plano de testes desde requisitos. |
| 1.3.2 | Validar e aprovar formalmente o escopo e a linha de base (Marco M1) | RF01–RF50 | 16 | P1: 16 h | 16 | — |
| 2.1.1 | Acompanhar cronograma, dependências e revisões técnicas da fase | — | 20 | P1: 20 h | 20 | — |
| 2.2.1 | Definir stack tecnológica, arquitetura em nuvem e desenho dos ambientes | — | 40 | P3: 28 h; P8: 24 h | 52 | Maior detalhe de ambientes, nuvem e CI/CD futuro. |
| 2.2.2 | Modelar banco de dados documental, metadados, versionamento e políticas de retenção | RF01–RF10, RF27 | 28 | P3: 28 h; P4: 12 h | 40 | Reforço em modelo documental, versionamento e retenção. |
| 2.2.3 | Definir arquitetura de bloqueio e sincronismo para edição em tempo real | RF16, RF18 | 20 | P3: 36 h; P4: 20 h; P6: 8 h | 64 | Arquitetura crítica para bloqueio forte e coedição simultânea. |
| 2.3.1 | Projetar protótipos de interfaces de gestão documental, colaboração e aprovações | RF01–RF20 | 48 | P2: 48 h; P7: 8 h | 56 | Protótipos alinhados a aceitação funcional. |
| 2.3.2 | Projetar leiautes de painéis analíticos, relatórios e elementos gráficos | RF40–RF50 | 24 | P2: 32 h | 32 | Maior detalhe de dashboards e relatórios. |
| 2.4.1 | Especificar arquitetura de criptografia, MFA, restrição IP, links restritos, auditoria, marcas d'água e RGPD | RF11, RF21–RF28, RF30 | 40 | P6: 52 h; P7: 8 h; P8: 8 h | 68 | Reforço de arquitetura de segurança, RGPD e testabilidade. |
| 2.4.2 | Especificar contratos de API, OAuth e webhooks (Google Drive, DocuSign, Jira e ferramenta de conformidade) | RF29, RF31–RF39 | 36 | P5: 44 h | 44 | Maior esforço em OAuth, webhooks e contratos de API. |
| 2.5.1 | Consolidar Documento de Arquitetura de Software (DAS) e aprovar Marco M2 | RF01–RF50 | 20 | P1: 12 h; P3: 24 h; P7: 8 h | 44 | Consolidação técnica e critérios de aprovação do M2. |
| 3.1.1 | Gerenciar frentes paralelas de desenvolvimento e controle de mudanças | — | 60 | P1: 72 h | 72 | Maior coordenação das frentes críticas. |
| 3.1.2 | Configurar repositórios, pipelines CI/CD e ambientes de desenvolvimento/homologação | — | 48 | P8: 64 h | 64 | Reforço de pipelines e ambientes de homologação. |
| 3.2.1 | Implementar carregamento, pastas, exclusão e arquivamento de versões antigas | RF01, RF02, RF04, RF05 | 48 | P3: 64 h | 64 | Maior robustez em ciclo documental básico. |
| 3.2.2 | Implementar edição direta no sistema e modelos personalizados de documentos | RF03, RF10 | 44 | P3: 16 h; P4: 72 h | 88 | Edição direta e modelos exigem integração técnica superior. |
| 3.2.3 | Implementar metadados (etiquetas/palavras-chave) e pesquisa por título, etiqueta ou conteúdo | RF06, RF07 | 40 | P3: 60 h | 60 | Pesquisa por conteúdo e metadados ampliam esforço. |
| 3.2.4 | Implementar controle de versões e restauração de versões anteriores | RF08, RF09 | 36 | P3: 60 h | 60 | Versionamento/restauro exigem consistência transacional. |
| 3.3.1 | Implementar papéis, permissões e compartilhamento interno de documentos | RF11, RF12 | 40 | P3: 56 h; P6: 8 h | 64 | Reforço em permissões e partilha segura. |
| 3.3.2 | Implementar comentários, anotações e notificações de atualizações | RF13, RF14 | 36 | P4: 48 h; P7: 8 h | 56 | Comentários, anotações e notificações com validação funcional. |
| 3.3.3 | Implementar fluxos de aprovação, estados de revisão, prazos e resumos de tarefas | RF15, RF17, RF19, RF20 | 60 | P2: 8 h; P4: 72 h | 80 | Fluxos, estados, prazos e resumos exigem maior parametrização. |
| 3.3.4 | Implementar bloqueio durante edição e edição colaborativa em tempo real | RF16, RF18 | 84 | P3: 32 h; P4: 96 h; P7: 16 h; P8: 16 h | 160 | Reforço principal para coedição real, bloqueio e conflitos. |
| 3.4.1 | Implementar criptografia em trânsito/repouso, MFA e restrições por endereço IP | RF21, RF22, RF23 | 48 | P6: 64 h; P8: 16 h | 80 | Criptografia, MFA e IP com integração operacional. |
| 3.4.2 | Implementar registros de auditoria e monitoramento de logins malsucedidos | RF24, RF28 | 36 | P3: 48 h; P6: 12 h | 60 | Auditoria e login falhado exigem rastreabilidade técnica. |
| 3.4.3 | Implementar controles RGPD, links restritos, retenção e marcas d'água em downloads | RF25, RF26, RF27, RF30 | 56 | P3: 16 h; P4: 8 h; P6: 72 h | 96 | Reforço RGPD, links restritos, retenção e marcas d’água. |
| 3.5.1 | Integrar Google Drive: sincronização, backups automatizados e importação/exportação | RF31, RF32, RF33 | 44 | P5: 72 h; P8: 8 h | 80 | Google Drive: sincronização, backup e import/export. |
| 3.5.2 | Integrar DocuSign: solicitação, acompanhamento e armazenamento de assinados | RF34, RF35, RF36 | 40 | P4: 8 h; P5: 64 h | 72 | DocuSign: estados, callbacks e armazenamento final. |
| 3.5.3 | Integrar Jira: vínculo com tarefas, atualização de estados e listas de tarefas | RF37, RF38, RF39 | 36 | P4: 8 h; P5: 56 h | 64 | Jira: vínculos, atualização de estados e listas. |
| 3.5.4 | Integrar ferramenta externa de conformidade (ex.: Vanta ou OneTrust) | RF29 | 56 | P5: 64 h; P6: 24 h | 88 | RF29 incerto; maior esforço de conformidade e integração. |
| 3.6.1 | Implementar rastreamento de visualizações/downloads, colaboração, mais acessados e armazenamento | RF40, RF42, RF43, RF44 | 44 | P3: 8 h; P5: 56 h | 64 | Métricas de uso exigem instrumentação adicional. |
| 3.6.2 | Implementar relatórios de tendências, eficiência de fluxos e conformidade para auditorias | RF41, RF45, RF49 | 44 | P5: 56 h; P6: 8 h | 64 | Relatórios de eficiência e conformidade exigem validação. |
| 3.6.3 | Implementar dashboards, exportação CSV/PDF, monitoramento de APIs e resumos por e-mail | RF46, RF47, RF48, RF50 | 52 | P4: 56 h; P5: 12 h; P7: 8 h | 76 | Dashboards, CSV/PDF, APIs e e-mails automatizados. |
| 3.7.1 | Produzir documentação técnica de módulos, APIs e configuração das integrações | RF01–RF50 | 40 | P2: 50 h | 50 | Documentação ampliada para APIs, módulos e integrações. |
| 3.7.2 | Executar testes unitários, consolidar build em homologação e aprovar Marco M3 | RF01–RF50 | 60 | P1: 12 h; P3: 24 h; P4: 24 h; P7: 28 h | 88 | Testes unitários e consolidação de build reforçados. |
| 4.1.1 | Elaborar plano e casos de teste e gerir registro de defeitos | RF01–RF50 | 24 | P2: 16 h; P7: 32 h | 48 | Plano de testes mais completo e alinhado à ERS. |
| 4.2.1 | Executar testes funcionais de gestão documental, colaboração e fluxo de trabalho | RF01–RF20 | 32 | P2: 16 h; P4: 8 h; P7: 40 h | 64 | Testes funcionais ampliados para RF01–RF20. |
| 4.2.2 | Executar testes das integrações (Google Drive, DocuSign, Jira e conformidade) em sandbox | RF29, RF31–RF39 | 52 | P5: 56 h; P6: 12 h; P7: 16 h | 84 | Sandboxes e integrações externas exigem maior validação. |
| 4.2.3 | Executar testes de métricas, dashboards, exportações, APIs e e-mails automatizados | RF40–RF50 | 20 | P5: 16 h; P7: 24 h | 40 | Relatórios, APIs e e-mails requerem testes de dados. |
| 4.3.1 | Executar testes de segurança, permissões, auditoria, retenção, marcas d'água e RGPD | RF11, RF21–RF30 | 44 | P6: 64 h; P7: 8 h | 72 | Segurança, RGPD, auditoria e retenção reforçados. |
| 4.3.2 | Executar testes de desempenho, carga e concorrência (pesquisa, dashboards e edição simultânea) | RF06, RF16, RF18, RF46 | 32 | P4: 8 h; P7: 24 h; P8: 24 h | 56 | Concorrência, carga e edição simultânea reforçadas. |
| 4.4.1 | Corrigir defeitos identificados e executar testes de regressão | RF01–RF50 | 84 | P3: 40 h; P4: 48 h; P5: 16 h | 104 | Maior reserva técnica para correções e regressão. |
| 4.4.2 | Conduzir testes de aceitação (UAT) no percurso de contratos e aprovar Marco M4 | RF01–RF50 | 24 | P1: 24 h; P7: 8 h | 32 | UAT com apoio de validação formal. |
| 5.1.1 | Planejar janela de implantação, comunicação e procedimento de reversão (rollback) | — | 12 | P1: 16 h | 16 | Reforço de rollback e comunicação de implantação. |
| 5.1.2 | Provisionar infraestrutura de produção, banco de dados, monitoramento e backups | RF21, RF23, RF32, RF48 | 36 | P3: 12 h; P8: 30 h | 42 | Produção, monitorização, BD e backups reforçados. |
| 5.1.3 | Configurar credenciais produtivas e webhooks das integrações externas | RF29, RF31–RF39 | 16 | P5: 22 h | 22 | Credenciais e webhooks produtivos exigem validação adicional. |
| 5.2.1 | Implantar versão piloto em produção e validar disponibilidade (smoke tests) | RF01–RF50 | 24 | P7: 12 h; P8: 16 h | 28 | Smoke tests reforçados. |
| 5.2.2 | Elaborar manual do usuário, guia rápido e procedimentos de retenção/acesso | RF11, RF25, RF27 | 24 | P2: 26 h | 26 | Manual ajustado a acesso, retenção e perfis. |
| 5.2.3 | Treinar administradores, gestores e colaboradores nos módulos e integrações | RF01–RF20, RF34–RF39 | 20 | P2: 20 h | 20 | — |
| 5.3.1 | Confirmar estabilidade do piloto, integrações ativas e aprovar Marco M5 | — | 12 | P1: 16 h | 16 | Maior validação do piloto e integrações ativas. |
| 6.1.1 | Monitorar logs de auditoria, logins malsucedidos e saúde das APIs externas | RF24, RF28, RF48 | 16 | P5: 8 h; P8: 16 h | 24 | Monitorização inclui saúde de APIs externas. |
| 6.1.2 | Registrar e tratar incidentes pós-implantação com correções emergenciais | — | 40 | P4: 24 h; P8: 28 h | 52 | Correções emergenciais pós-implantação reforçadas. |
| 6.1.3 | Testar restauração de backups externos e verificar políticas de retenção | RF09, RF27, RF32 | 16 | P3: 16 h; P6: 8 h | 24 | Verificação de retenção e restauração com conformidade. |
| 6.2.1 | Consolidar registro de incidentes, plano de suporte contínuo e base de conhecimento | — | 16 | P2: 4 h; P8: 16 h | 20 | Base de conhecimento e suporte contínuo reforçados. |
| 6.2.2 | Conduzir transferência formal ao suporte contínuo, lições aprendidas e aprovar Marco M6 | — | 16 | P1: 20 h | 20 | Encerramento, lições aprendidas e M6 reforçados. |

## Fechamento recalculado

| Fase | Semanas base | Tarefas | Horas base |
|---|---:|---:|---:|
| Requisitos | 4 | 8 | 280 |
| Projeto e arquitetura | 4 | 9 | 420 |
| Desenvolvimento | 13 | 22 | 1650 |
| Testes | 5 | 8 | 500 |
| Implantação | 2 | 7 | 170 |
| Manutenção inicial | 2 | 5 | 140 |
| Total | 30 | 59 | 3160 |

| Profissional | F1 | F2 | F3 | F4 | F5 | F6 | Total |
|---|---:|---:|---:|---:|---:|---:|---:|
| P1 | 56 | 32 | 84 | 24 | 32 | 20 | 248 |
| P2 | 100 | 80 | 58 | 32 | 46 | 4 | 320 |
| P3 | 0 | 116 | 384 | 40 | 12 | 16 | 568 |
| P4 | 0 | 32 | 392 | 64 | 0 | 24 | 512 |
| P5 | 40 | 44 | 380 | 88 | 22 | 8 | 582 |
| P6 | 52 | 60 | 188 | 76 | 0 | 8 | 384 |
| P7 | 32 | 24 | 60 | 152 | 12 | 0 | 280 |
| P8 | 0 | 32 | 104 | 24 | 46 | 60 | 266 |
| Total | 280 | 420 | 1650 | 500 | 170 | 140 | 3160 |
| Limite individual por fase | 128 | 128 | 416 | 160 | 64 | 64 | — |

Todos os esforços somam 3.160 h e nenhuma alocação individual ultrapassa a capacidade agregada da respectiva fase. Picos de utilização: P7 na F4 (152/160 = 95%); P4 na F3 (392/416 = 94,2%); P8 na F6 (60/64 = 93,75%); P3 na F3 (384/416 = 92,3%); P5 na F3 (380/416 = 91,3%); P3 na F2 (116/128 = 90,6%). Isso não demonstra viabilidade semanal ou diária; é necessário validar precedências e nivelar recursos. O reforço de correções/regressão 4.4.1 (104 h) é trabalho base previsto, não contingência adicional. Mantêm-se 8 profissionais e 59 tarefas. A alocação de papéis complementares por pessoa/tarefa deverá ser explicitada antes do orçamento.

Reserva de esforço: 474 h (15% de 3160). Esforço base + reserva = 3634 h. Reserva de calendário: 3 semanas adicionais, a posicionar após nivelamento, portanto 33 semanas incluindo reserva, não garantidas se houver conflitos de capacidade. Preservar a linha de base V1 como evidência.
