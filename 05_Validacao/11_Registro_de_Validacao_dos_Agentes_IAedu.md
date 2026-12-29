# DMS26 — Registro de validação dos agentes IAedu

**Data:** 29/12/2026  
**Ambiente:** IBM Langflow Desktop; versão registrada nos arquivos exportados: 1.12.6.  
**Projeto de validação:** DMS26_Validacao, separado do projeto original DMS26.  
**Execução:** Sandro Carvalho; revisão das evidências nesta conversa.  

## 1. Objetivo

Verificar a portabilidade das versões de publicação dos dois fluxos, preservação da configuração funcional e remoção de credenciais antes do compartilhamento do software dos agentes.

## 2. Arquivos avaliados

- 01_Planejador_de_Projeto_IAedu_Publicacao.json
- 02_Analista_de_Riscos_IAedu_Publicacao.json

Inspeção estática dos JSON originais: três componentes e duas conexões por fluxo; código Python customizado idêntico em ambos, sintaxe válida; instruções distintas preservadas; API Key e Thread ID vazios; nenhum padrão de credencial conhecido encontrado na varredura. API Endpoint e Channel ID foram limpos nas versões de publicação por precaução. Comparação estrutural confirmou que somente esses dois campos foram alterados. Os originais foram preservados.

Os arquivos de publicação foram importados no projeto separado, segundo a captura de tela fornecida por Sandro. As credenciais de execução são preenchidas localmente e não devem ser incluídas nos arquivos de entrega. Não republicar exportações realizadas após preencher dados de autenticação sem nova auditoria.

## 3. Testes realizados

| ID | Teste | Critério de aprovação | Resultado |
|---|---|---|---|
| T01 | Validação estática do Planejador | JSON válido, três componentes, duas conexões, código e instruções preservados, campos sensíveis vazios na versão de publicação | Aprovado |
| T02 | Validação estática do Analista de Riscos | Mesmos critérios de T01, com instruções específicas de riscos | Aprovado |
| T03 | Importação de ambos | Dois fluxos visíveis em DMS26_Validacao | Aprovado — captura de tela |
| T04 | Execução do Planejador | Identificar papel, cenário fictício e seis fases Waterfall, sem confundir desenvolvimento real com planejamento acadêmico | Aprovado — resposta relatada |
| T05 | Execução do Analista de Riscos | Identificar papel, cinco categorias, escala 1–3, P×I, prioridade e regra de 15 riscos | Aprovado — resposta relatada |

### T04 — Planejador

Prompt:
> Identifique seu papel no projeto DMS26 e apresente resumidamente as seis fases da metodologia Waterfall.

Evidência (síntese da resposta enviada por Sandro): o agente apresentou o cenário de uma PME, seu papel de apoio à elaboração do plano acadêmico, o limite de não implementar o sistema e a exigência de validação humana. Enumerou requisitos, projeto e arquitetura, desenvolvimento, testes, implantação e manutenção inicial, com entregáveis e dependências entre fases. A resposta é coerente com as instruções exportadas.

### T05 — Analista de Riscos

Prompt:
> Identifique seu papel no projeto DMS26. Apresente as cinco categorias de riscos, a escala de probabilidade e impacto, o método de cálculo da pontuação e os critérios de priorização definidos nas suas instruções. Não elabore ainda o registro completo de riscos.

Evidência (síntese da resposta enviada por Sandro): o agente apresentou seu papel na execução hipotética Waterfall, separação da validação humana, cinco categorias (técnico, gestão de projeto, recursos, adoção pelos usuários, conformidade), B=1/M=2/A=3, pontuação P×I, nota 9 ação imediata, 6 alta prioridade e 1/2/3/4 acompanhamento. Exibiu a matriz 3×3 correta e confirmou 15 riscos distintos, três por categoria. Não elaborou o registro completo. A resposta denomina as notas de acompanhamento como “normal”, sem alterar o critério de tratamento.

## 4. Conclusão e limites

A importação e a execução de ambos os agentes foram comprovadas no ambiente de validação de Sandro pelas evidências fornecidas. A estrutura dos JSON foi conferida programaticamente; os testes de execução foram feitos pelo usuário, não pelo assistente. Trata-se de teste de portabilidade na mesma instalação e teste funcional breve, não teste completo em máquina independente ou avaliação estatística das respostas de IA. Recomenda-se teste cruzado pelo colega com credenciais próprias, se possível. A execução depende de acesso autorizado à API IAedu e de sua disponibilidade.

Não há alterações na linha de base V2 do planejamento (30 semanas, 59 tarefas, 3.160 h, 8 profissionais, 15 riscos). Próximo passo: consolidar o plano Waterfall e a WBS V2, realizar auditoria integradora, preparar README e repositório, e apresentação de até 15 slides.
