# DMS26 — Orçamento V2: infraestrutura, licenças e serviços (bloco B validado)

Fonte: resposta do agente IAedu nesta conversa, conferida e reconciliada. Valores em euros sem IVA, margem comercial, pessoal, reserva ou custos pós-M6. Premissas hipotéticas, não cotações nem preços oficiais.

## Dimensionamento adotado
40 utilizadores nomeados, 4 perfis, 10 contas técnicas/teste, aproximadamente 10.000 documentos, até 200 GB de capacidade provisionada para documentos, versões, backups e logs, até 5 sessões simultâneas de coedição; 100 envelopes DocuSign (20 sandbox/teste, 80 piloto). DEV, TEST, STAGE e produção piloto. TEST também cumpre a função de homologação nas fases F3–F4; STAGE aqui designa ambiente pré-produtivo ativado em F5. F2 admite provisionamento técnico para desenho/validação de arquitetura, sem iniciar desenvolvimento antes de M2. As premissas devem ser confirmadas no desenho. Mês de cobrança = 4,345 semanas, arredondamento inteiro para cima quando aplicável. Taxas de compute e BD interpretadas como pacotes agregados, não por ambiente individual.

## Itens da estimativa base

| Item | Fases | Quantidade / unidade | Preço unitário (€) | Subtotal (€) |
|---|---|---|---:|---:|
| Compute DEV/TEST | F2–F4 | 6 meses, pacote 2 ambientes | 90,00 | 540,00 |
| Compute STAGE/piloto | F5–F6 | 1 mês, pacote 2 ambientes | 180,00 | 180,00 |
| BD DEV/TEST | F2–F4 | 6 meses | 70,00 | 420,00 |
| BD STAGE/piloto | F5–F6 | 1 mês | 120,00 | 120,00 |
| Armazenamento, backup e versionamento | F2–F6 | 6 meses, 200 GB | 35,00 | 210,00 |
| Monitorização, logs e alertas técnicos | F3–F6 | 6 meses | 45,00 | 270,00 |
| Rede, domínio, certificados | F5 | 1 pacote | 60,00 | 60,00 |
| Editor/coedição | F3–F6 | 6 meses, 40 utilizadores/5 sessões | 200,00 | 1.200,00 |
| Identidade e MFA | F2–F6 | 6 meses, 40 utilizadores/10 contas teste | 40,00 | 240,00 |
| DocuSign | F3–F6 | 100 envelopes | 3,00 | 300,00 |
| Google Drive | F3–F6 | Subscrição existente e quotas | 0,00 | 0,00 |
| Jira | F3–F6 | Subscrição existente e quotas | 0,00 | 0,00 |
| Ferramenta RF29 | F2–F6 | 6 meses; fornecedor a escolher | 250,00 | 1.500,00 |
| E-mail e alertas funcionais | F3–F6 | 6 meses | 15,00 | 90,00 |
| CI/CD, repositório, artefactos | F3–F4 | 5 meses | 40,00 | 200,00 |
| Teste e segurança | F3–F4 | 5 meses | 80,00 | 400,00 |
| **Total** | | | | **5.730,00** |

## Rateio por fase — validação independente

Todos os subtotais e o total 5.730,00 € da resposta estão corretos. O rateio do agente também soma o total, mas não forneceu memória de cálculo por item; não é possível reproduzi-lo. Para permitir auditoria, adotamos o rateio proporcional às semanas ativas de cada item mensal, arredondado a cêntimos com ajuste residual na última fase. Domínio/pacote único imputado em F5; DocuSign: hipótese de 10 envelopes em F3, 10 em F4, 40 em F5 e 40 em F6. O custo de domínio foi antecipado em F5 para a implantação; não altera o período de utilização. A distribuição é uma imputação contábil de planejamento, não um calendário exato de faturas.

| Item | F1 (4 sem) | F2 (4 sem) | F3 (13 sem) | F4 (5 sem) | F5 (2 sem) | F6 (2 sem) | Total (€) |
|---|---:|---:|---:|---:|---:|---:|---:|
| Nuvem DEV/TEST | 0,00 | 98,18 | 319,09 | 122,73 | 0,00 | 0,00 | 540,00 |
| Nuvem STAGE/piloto | 0,00 | 0,00 | 0,00 | 0,00 | 90,00 | 90,00 | 180,00 |
| BD DEV/TEST | 0,00 | 76,36 | 248,18 | 95,46 | 0,00 | 0,00 | 420,00 |
| BD STAGE/piloto | 0,00 | 0,00 | 0,00 | 0,00 | 60,00 | 60,00 | 120,00 |
| Armazenamento | 0,00 | 32,31 | 105,00 | 40,38 | 16,15 | 16,16 | 210,00 |
| Monitorização | 0,00 | 0,00 | 159,55 | 61,36 | 24,55 | 24,54 | 270,00 |
| Domínio | 0,00 | 0,00 | 0,00 | 0,00 | 60,00 | 0,00 | 60,00 |
| Coedição | 0,00 | 0,00 | 709,09 | 272,73 | 109,09 | 109,09 | 1200,00 |
| Identidade | 0,00 | 36,92 | 120,00 | 46,15 | 18,46 | 18,47 | 240,00 |
| DocuSign | 0,00 | 0,00 | 30,00 | 30,00 | 120,00 | 120,00 | 300,00 |
| Google Drive | 0,00 | 0,00 | 0,00 | 0,00 | 0,00 | 0,00 | 0,00 |
| Jira | 0,00 | 0,00 | 0,00 | 0,00 | 0,00 | 0,00 | 0,00 |
| RF29 | 0,00 | 230,77 | 750,00 | 288,46 | 115,38 | 115,39 | 1500,00 |
| E-mail | 0,00 | 0,00 | 53,18 | 20,45 | 8,18 | 8,19 | 90,00 |
| CI/CD | 0,00 | 0,00 | 144,44 | 55,56 | 0,00 | 0,00 | 200,00 |
| Teste/segurança | 0,00 | 0,00 | 288,89 | 111,11 | 0,00 | 0,00 | 400,00 |
| **Total** | 0,00 | 474,54 | 2927,42 | 1144,39 | 621,81 | 561,84 | **5.730,00** |

Rateio original do agente F1–F6: 0,00; 474,55; 3.074,70; 1.182,58; 499,09; 499,08 €. Substituído apenas o rateio, sem mudar itens, preços, volumes totais ou prazo. Manter as novas parcelas como referência V2.

## Acompanhamento e limites
- Google Drive e Jira: zero custo incremental condicionado a subscrições existentes, permissões e quotas suficientes.
- RF29, editor/coedição, DocuSign, volumes, custos de sandbox e condições reais de licença são provisões; fornecedores e preços devem ser confirmados no desenho.
- Referência de 600,00 € para 10 semanas era preliminar; o novo total reflete 30 semanas e maior cobertura.
- Exposição de calendário se S31–S33 forem acionadas: até 885,00 € (180 + 120 + 35 + 45 + 200 + 40 + 250 + 15), por eventual renovação mensal de serviços ativos em F5–F6, mais 3,00 € por envelope adicional se houver consumo. É um cenário de custo incremental condicionado à extensão dos serviços, não custo já contratado nem garantia de limite. Caso atraso ocorra antes de F5, rever os serviços efetivamente ativos. Não incluído no custo base.
- Excluídos pessoal, IVA, margem comercial, contingência, custos pós-M6 e Langflow/IAedu. Decidir a reserva de infraestrutura no bloco C sem duplicação.
