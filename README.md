# DMS26 — Planeamento de projeto e avaliação de riscos com agentes de IA

Trabalho académico da disciplina **Complementos de Engenharia de Software**, Universidade Lusófona, Mestrado em Engenharia Informática e Sistemas de Informação.

**Autores:** Jonathan Osório e Sandro Carvalho.

**Ano letivo:** 2026–2027.

**Repositório GitHub:** [github.com/sandrocarvalho85/DMS26](https://github.com/sandrocarvalho85/DMS26)

## 1. Objetivo

O DMS26 (Documentation Management System) é um sistema fictício de gestão documental para uma PME. O cenário piloto envolve o carregamento de contratos, a classificação, a revisão, a aprovação, a assinatura eletrónica, o arquivo e a atualização das tarefas associadas. O âmbito abrange os 50 requisitos funcionais RF01–RF50 do enunciado, quatro perfis de utilizador, Google Drive, DocuSign, Jira e uma ferramenta de conformidade externa (RF29), a selecionar.

O objetivo deste trabalho é produzir o plano de projeto Waterfall, a WBS, o cronograma, a estimativa de custos e a avaliação de riscos, com apoio de agentes de inteligência artificial. **O software entregue corresponde aos agentes no Langflow, não à implementação do DMS26.** Os resultados do planeamento são propostas académicas sujeitas à validação humana.

## 2. Resultados da linha de base V2

| Indicador | Valor |
|---|---:|
| Requisitos funcionais | 50 |
| Fases Waterfall | 6 |
| Pacotes de trabalho | 24 |
| Tarefas da WBS | 59 |
| Profissionais fictícios | 8 |
| Prazo base | 30 semanas |
| Esforço base | 3.160 horas-pessoa |
| Reserva de esforço | 474 horas-pessoa (15%) |
| Reserva de calendário | 3 semanas adicionais |
| Custo base | 145.454,00 € |
| Custo total com reservas | 167.870,60 € |
| Riscos avaliados | 15, três por categoria |

Os custos são estimativas académicas em euros, sem IVA, margem comercial ou custos recorrentes após M6. As reservas não são esforço programado e dependem de aprovação. As 10 semanas e 440 horas do guia académico eram uma referência preliminar, não um prazo obrigatório do enunciado oficial. A versão V1, de 24 semanas e 2.076 horas, foi revista após análise de complexidade e capacidade. A V2 mantém todos os RF, reforçando especialmente coedição, segurança, integrações e testes.

| Fase | Semanas | Esforço | Marco |
|---|---|---:|---|
| Requisitos | S1–S4 | 280 h | M1 |
| Projeto e arquitetura | S5–S8 | 420 h | M2 |
| Desenvolvimento | S9–S21 | 1.650 h | M3 |
| Testes | S22–S26 | 500 h | M4 |
| Implantação | S27–S28 | 170 h | M5 |
| Manutenção inicial | S29–S30 | 140 h | M6 |

Cada fase inicia após a aprovação da fase anterior. O cronograma detalhado foi nivelado segundo os limites de 32 h por profissional por semana e 8 h por dia. As semanas S31–S33 constituem reserva de gestão, sem horas previamente alocadas.

## 3. Organização da entrega

A estrutura abaixo é a organização de referência do pacote de entrega. Os JSON destinados ao compartilhamento são os que terminam em `_Publicacao.json`.

```text
DMS26/
├── README.md
├── 01_Requisitos/
│   └── DMS26_Contexto_e_Requisitos.txt
├── 02_Langflow/
│   ├── 01_Planejador_de_Projeto_IAedu_Publicacao.json
│   └── 02_Analista_de_Riscos_IAedu_Publicacao.json
├── 03_Planejamento/
│   ├── 01_DMS26_WBS_V2.xlsx
│   ├── 02_DMS26_Cronograma_Gantt_V2.xlsx
│   └── 03_DMS26_Orcamento_V2.xlsx
├── 04_Analise_de_Riscos/
│   └── 04_DMS26_Registro_e_Matriz_de_Riscos_V2.xlsx
├── 05_Validacao/
│   └── 11_Registro_de_Validacao_dos_Agentes_IAedu.md
├── 06_Documentacao/
│   └── 05_DMS26_Relatorio_Projeto_V2.docx
└── 07_Apresentacao/
    └── 01_DMS26_Apresentacao_Final.pptx
```

A pasta `05_Validacao` também reúne os prompts, saídas e registos de revisão da dupla que sustentam a linha de base V2. A [apresentação executiva final](07_Apresentacao/01_DMS26_Apresentacao_Final.pptx) contém 15 slides, respeitando o limite do enunciado, e notas de apoio à exposição oral. Resume o âmbito, os dois agentes, o planeamento Waterfall, a WBS, o cronograma, os recursos, o orçamento, a matriz de riscos e a validação. O slide 14 inclui uma proposta de demonstração prática dos dois agentes, a ensaiar antes da defesa. As versões históricas não devem ser confundidas com o planeamento V2. O PDF do enunciado e o guia académico são documentos de referência; não é necessário publicá-los no GitHub para reproduzir os agentes.

## 4. Arquitetura dos fluxos

Ambos utilizam três componentes e duas conexões:

```text
Entrada do chat (Chat Input)
            │
            ▼
Agente IAedu (IAeduComponent)
            │
            ▼
Saída do chat (Chat Output)
```

| Fluxo | Responsabilidade |
|---|---|
| Planejador de Projeto IAedu | Elaborar o plano Waterfall, WBS, esforço, recursos, cronograma, dependências e orçamento. |
| Analista de Riscos IAedu | Identificar 15 riscos em cinco categorias, classificar probabilidade e impacto, propor mitigações, calcular prioridade e apresentar matriz 3×3. |

O componente personalizado `IAeduComponent` usa Python, `requests` e as interfaces de componentes do Langflow. O código está incorporado em cada JSON de publicação, pelo que não é necessário criar manualmente um novo componente. As instruções são diferentes em cada fluxo. O componente envia as instruções e a mensagem à API institucional por HTTP POST, com autenticação por `x-api-key`, e agrega os eventos `token` retornados pelo streaming numa resposta de texto. O código utiliza limites de espera de 15 segundos para a conexão e 180 segundos para leitura (não um limite total de execução de 180 segundos).

O primeiro protótipo utilizava Gemini. Erros de quota gratuita e timeouts levaram à adoção da API institucional IAedu, que respondeu mais rapidamente nos testes realizados. A existência de quota ou limites da API institucional não foi verificada. O modelo específico servido pela IAedu não está definido no componente; depende da configuração institucional do canal/agente.

## 5. Pré-requisitos

- IBM Langflow Desktop instalado. A versão registada nos JSON exportados e utilizada na validação é **1.12.6**. Outras versões não foram testadas.
- Acesso autorizado à plataforma IAedu e à sua API institucional, com endpoint, chave e identificador do canal próprios.
- Ligação à rede que permita comunicar com a API.
- Permissão para executar o componente Python personalizado no ambiente Langflow, com a dependência `requests` disponível. O ambiente Desktop utilizado já incluía essa dependência.
- Microsoft Excel ou software compatível, para consultar as planilhas, um editor de documentos compatível com DOCX e Microsoft PowerPoint ou software compatível, para consultar a apresentação PPTX.

## 6. Importação no Langflow Desktop

1. Abra o Langflow Desktop.
2. Na área **Projetos**, crie um projeto separado, por exemplo `DMS26_Validacao`.
3. Selecione esse projeto. Na barra lateral, junto ao título **Projetos**, utilize o ícone de carregamento/importação (seta para cima) para selecionar o JSON. Na interface usada durante a validação, a opção não estava no menu de três pontos do projeto. Se necessário, confirme o projeto de destino após a importação.
4. Importe individualmente os dois arquivos da pasta `02_Langflow` identificados como `_Publicacao.json`.
5. Confirme que ambos aparecem na lista de fluxos do projeto. Abra cada um e verifique visualmente as conexões Entrada do chat → Agente IAedu → Saída do chat.
6. No componente **Agente IAedu**, preencha os campos de acesso indicados na secção seguinte. Não altere as instruções do agente para os testes de reprodução.
7. Abra **Playground**, no canto superior direito do fluxo, cole uma mensagem de teste e pressione Enviar. O botão de execução do componente isolado não é necessário para enviar uma mensagem pelo Playground.

## 7. Configuração local da API

Os arquivos de publicação foram preparados com os campos de acesso vazios. Cada executante deve usar o seu acesso autorizado, obtido na plataforma institucional. Não use credenciais de outro membro sem autorização.

| Campo no componente | Configuração |
|---|---|
| API Endpoint | URL completa de streaming disponibilizada pela IAedu para o agente/canal autorizado. Não utilize apenas a URL da página de chat. |
| API Key | Chave pessoal da API institucional. Campo secreto. |
| Channel ID | Identificador do canal associado ao acesso. |
| Thread ID | Opcional. Deixe vazio para os testes independentes. O componente gera um UUID novo por execução quando este campo está vazio. |
| Instruções do agente | Já incluídas no JSON, específicas do Planejador ou Analista. |
| Entrada | Recebe o conteúdo do Chat Input; mantenha a ligação. |

Com `Thread ID` vazio, não presuma que uma nova consulta irá recuperar mensagens anteriores. Para os testes e reproduções do planeamento, utilize prompts autossuficientes com os requisitos, tarefas, esforços ou resultados de referência necessários. Caso o serviço utilize uma sessão persistente autorizada, a continuidade depende do comportamento da API.

**Segurança:** mantenha as credenciais apenas no ambiente local. Não inclua chaves, URLs de acesso particulares, identificadores de canais ou threads, capturas de ecrã revelando acesso, exportações reconfiguradas nem logs contendo credenciais no repositório. Ao exportar novos JSON, mantenha desmarcada a opção de incluir chaves de API e inspecione também `api_endpoint`, `api_key`, `channel_id` e `thread_id` antes de compartilhar. A configuração deve ser repetida nos dois fluxos.

## 8. Testes rápidos de reprodução

Execute cada teste no Playground do agente correspondente, após a configuração local.

### 8.1 Planejador de Projeto

Entrada utilizada na validação:

```text
Identifique seu papel no projeto DMS26 e apresente resumidamente as seis fases da metodologia Waterfall.
```

**Síntese da saída observada em 29/12/2026:** o agente identificou-se como apoio ao planeamento de um sistema fictício de gestão documental para uma PME. Enumerou requisitos, projeto e arquitetura, desenvolvimento, testes, implantação e manutenção inicial, com entregáveis e dependências. Indicou que as propostas requerem validação humana e que não implementa o sistema.

**Critério de aprovação:** os seis nomes e a ordem das fases estão corretos; o agente distingue o projeto hipotético da implementação efetiva dos agentes.

### 8.2 Analista de Riscos

Entrada utilizada na validação:

```text
Identifique seu papel no projeto DMS26. Apresente as cinco categorias de riscos, a escala de probabilidade e impacto, o método de cálculo da pontuação e os critérios de priorização definidos nas suas instruções. Não elabore ainda o registro completo de riscos.
```

**Síntese da saída observada em 29/12/2026:** o agente apresentou as categorias técnico, gestão de projeto, recursos, adoção pelos utilizadores e conformidade, a escala B=1/M=2/A=3, a nota P×I e a matriz 3×3. Confirmou nota 9 para ação imediata, 6 para alta prioridade, 1–4 para acompanhamento e o total de 15 riscos (três por categoria). Não elaborou o registo completo.

**Critério de aprovação:** categorias, cálculo, matriz e regras de prioridade corretos, sem gerar conteúdo não solicitado.

## 9. Reprodução das etapas e demonstração

Para reproduzir as propostas completas, abra o contexto `DMS26_Contexto_e_Requisitos.txt` e utilize os prompts e registos da pasta `05_Validacao`, em ordem de desenvolvimento:

1. No Planejador, forneça o cenário, os 50 RF e solicite o plano Waterfall e a WBS de três níveis.
2. Utilize os prompts de auditoria e reestimativa (05 e 06), com os dados completos, para justificar a revisão V2. Compare as saídas com a WBS e o registo de esforço validados.
3. Utilize os prompts de cronograma V2 (07) por blocos de fases. Confira a sequência, a carga por tarefa e profissional, horas e marcos. Não envie uma solicitação demasiado longa se o serviço estiver instável.
4. Utilize os prompts de custos (08) com as estimativas já validadas. Reconcile os totais de pessoal, infraestrutura e reservas.
5. No Analista de Riscos, forneça o contexto e plano V2 com o prompt de análise de riscos (09_B). Verifique os 15 riscos, os cinco grupos, a escala, as mitigações e a matriz.
6. Compare com as planilhas das pastas `03_Planejamento` e `04_Analise_de_Riscos` e registe divergências. Os resultados podem variar entre execuções, e os artefatos V2 representam a consolidação revista, não uma saída determinística da API.

### Exemplo proposto para a apresentação

No Planejador, pode ser usada uma consulta curta, baseada em RF36 e na WBS V2:

```text
No DMS26, RF36 exige armazenar automaticamente o documento assinado. A WBS V2 associa RF34–RF36 à tarefa 3.5.2 (integração DocuSign), cuja validação ocorre em 4.2.2 (testes de integrações). Explique essa rastreabilidade e proponha dois critérios verificáveis de aceitação de RF36. Não altere os códigos nem a linha de base. Responda em até 120 palavras.
```

Resultado a verificar: correspondência entre versão aprovada e ficheiro assinado arquivado, armazenamento automático após assinatura e rejeição de cenários com estado incompleto. O Analista pode complementar:

```text
No DMS26, a integração DocuSign cobre RF34–RF36 na tarefa 3.5.2, com testes em 4.2.2. O registo V2 contém R02, risco de falhas de APIs externas (P=A=3, I=A=3, nota 9). Explique como validar webhooks, reconciliar estados e confirmar o arquivo da versão assinada, sem criar um novo risco nem alterar a nota. Responda em até 120 palavras.
```

Resultado a verificar: nota 9 preservada e mitigação coerente com a integração. Estes dois prompts são sugestões para o ensaio da demonstração; não constituem prova de execução anterior.

## 10. Validação e limitações

Os JSON de publicação foram inspecionados quanto à estrutura, conexões, sintaxe do componente Python e ausência de credenciais nos campos de acesso. Em 29/12/2026, Sandro importou os dois fluxos no projeto Langflow `DMS26_Validacao` e executou os testes breves das secções 8.1 e 8.2 com sucesso. O registo `11_Registro_de_Validacao_dos_Agentes_IAedu.md` reúne as verificações e os resultados observados.

A avaliação dos riscos utiliza probabilidade e impacto qualitativos; foram classificados 2 riscos com nota 9 (R02 e R15), 10 com nota 6 e 3 de acompanhamento. A equipa académica reviu os resultados dos agentes, por exemplo o subdimensionamento da coedição e das integrações na V1, o nivelamento de recursos, o rateio dos custos e a alteração de impacto de R03. A validação refere-se ao planeamento e aos agentes; os testes de software DMS26 estão apenas previstos na WBS.

A reprodução foi verificada na mesma instalação de Sandro. O teste cruzado no computador do outro membro, com acesso autorizado próprio, permanece recomendado. As credenciais e a disponibilidade dos serviços são condicionantes externas.

## 11. Resolução de problemas

| Problema | Ação recomendada |
|---|---|
| 401/403 ou falha de autenticação | Confirme endpoint, API Key e Channel ID correspondentes ao acesso institucional. Não partilhe a chave nos pedidos de suporte. |
| Erro de timeout | Verifique ligação e disponibilidade do serviço; repita um prompt breve e, se necessário, subdivida entradas extensas. |
| HTTP 429 ou quota excedida | Consulte os limites do serviço e aguarde a renovação indicada; não presuma disponibilidade ilimitada. |
| `A API IAedu não retornou texto.` | Verifique o canal, endpoint e disponibilidade. A implementação agrega eventos `type=token`; se o formato de resposta do serviço mudar, o componente poderá precisar de adaptação. |
| Componente personalizado inválido | Confirme a versão do Langflow, a permissão de execução de componentes e a presença de `requests`. Importe novamente a cópia de publicação se necessário, preservando as instruções. |
| Resposta divergente da linha de base | Verifique se o prompt forneceu o contexto completo; compare com a V2, documente diferenças e não altere os valores automaticamente. |

## 12. Referências

- Enunciado oficial DMS26: páginas 5–6 (RF01–RF50) e página 9 (entregáveis).
- DMS26 Guia Académico: referência preliminar e roteiro de execução da dupla.
- Langflow Desktop: https://www.langflow.org/
- Plataforma institucional IAedu: https://chat.iaedu.pt/

