# Telecom X – Análise de evasão de clientes

## Introdução

A empresa Telecom X sofre com um alto índice de cancelamentos (churn). O desafio proposto no quadro do Trello da Alura consiste em coletar, tratar e analisar os dados de clientes utilizando Python. O objetivo é produzir um relatório com uma análise exploratória de dados (EDA) e identificar fatores relacionados à evasão, preparando‑se para modelos preditivos. Conforme a descrição do desafio, o primeiro passo é extrair os dados a partir de uma API, convertê‑los para um DataFrame e, na sequência, tratá‑los para torná‑los consistentes.

O conjunto de dados usado neste relatório foi obtido do repositório indicado pelo desafio. Cada registro corresponde a um cliente e contém atributos demográficos (gênero, senioridade, dependentes), informações sobre serviços de telefonia/internet e dados de contrato e cobrança. Após a normalização, o DataFrame final possui 7 267 linhas e 21 colunas, organizadas conforme a tabela abaixo:

| Grupo                  | Principais variáveis                                                                                   |
|------------------------|------------------------------------------------------------------------------------------------------|
| Cliente                | gender, SeniorCitizen, Partner, Dependents, tenure                                                   |
| Serviço de telefonia   | PhoneService, MultipleLines                                                                           |
| Serviço de internet    | InternetService, OnlineSecurity, OnlineBackup, DeviceProtection, TechSupport, StreamingTV, StreamingMovies |
| Contrato e cobranças   | Contract, PaperlessBilling, PaymentMethod, Charges_Monthly, Charges_Total                             |
| Alvo (Churn)           | Churn (Yes/No)                                                                                       |

## Limpeza e transformação dos dados

### Verificando inconsistências

O quadro sugere identificar problemas antes de iniciar a análise, como valores ausentes, duplicados ou erros de formatação. Ao inspecionar o DataFrame notou‑se que não há valores nulos nem registros duplicados. Entretanto, surgiram algumas inconsistências:

- A coluna **Churn** tinha um valor vazio, que foi substituído por “No”.
- A coluna **Charges_Total** foi importada como texto e continha alguns registros com espaço em branco. Esses valores foram convertidos para numérico e espaços vazios foram tratados como 0.
- Algumas categorias continham rótulos como “No phone service” ou “No internet service”; esses rótulos foram padronizados para “No” para facilitar a análise.

Após essas correções, foi criada a coluna **daily_charge** dividindo o valor mensal (**Charges_Monthly**) por 30. Conforme o desafio, a coluna “Contas Diárias” fornece uma visão mais granular do comportamento dos clientes.

### Padronização (opcional)

Seguindo a sugestão de padronização do quadro, converti todas as variáveis binárias (“Yes”/“No”) em números (1/0). Essa transformação simplifica análises matemáticas e será útil para modelos preditivos no futuro.

## Análise descritiva

O desafio recomenda iniciar com uma análise descritiva básica, calculando média, mediana e desvio‑padrão. A tabela a seguir resume as principais medidas das variáveis numéricas (depois da limpeza):

| Variável            | Média   | Mediana | Desvio‑padrão | Máximo  |
|---------------------|---------|---------|---------------|---------|
| Tenure (meses)      | ~32,35  | 32      | 24,56         | 72      |
| Charges_Monthly (R$) | ~64,72 | 70,35   | 30,18         | 118,75  |
| Charges_Total (R$)  | ~2 277  | 1 397   | 2 173         | 8 684,80|
| daily_charge (R$)   | ~2,16   | 2,35    | 1,01          | 3,96    |

Os clientes da Telecom X permanecem em média cerca de 32 meses, pagando cerca de R$ 64 por mês (com gastos totais médios de R$ 2 277). Somente 16 % dos clientes são considerados “Senior Citizen”, indicando que a base é majoritariamente composta de adultos não idosos.

## Distribuição da evasão

A variável **Churn** indica se o cliente cancelou o serviço. Na amostra, 1 869 clientes (25,7 %) cancelaram, enquanto 5 398 permaneceram. A distribuição está representada no gráfico abaixo:

<img width="875" height="525" alt="image" src="https://github.com/user-attachments/assets/c00df6b7-951b-47e8-aa98-3207ad43a527" />


## Evasão por variáveis categóricas


Para entender como a evasão varia entre diferentes perfis, foram feitas contagens de churn por gênero, tipo de contrato e método de pagamento. Os gráficos a seguir mostram esses resultados.

### Gênero
<img width="875" height="583" alt="image" src="https://github.com/user-attachments/assets/d603174c-a542-42ae-a9b8-65d97b4e6d48" />


A evasão é ligeiramente maior entre mulheres, mas a diferença é pequena, sugerindo que o gênero não é um fator determinante.

### Tipo de contrato
<img width="875" height="583" alt="image" src="https://github.com/user-attachments/assets/64ad9a1d-9ab4-4374-ac0e-a3c3fd175f7e" />


Clientes com contrato “Month‑to‑month” apresentam taxas de churn muito mais altas do que aqueles com contrato anual ou bienal. Contratos de longo prazo parecem estar associados à retenção, possivelmente por causa de descontos ou multas rescisórias.

### Método de pagamento
<img width="875" height="583" alt="image" src="https://github.com/user-attachments/assets/c36e4edd-ce47-457d-ae5e-d69c9673e4f3" />


Pagamentos via cheque eletrônico estão relacionados a uma maior taxa de churn, enquanto clientes que usam débito automático ou cartão de crédito têm maior probabilidade de permanecer. Esse padrão pode refletir dificuldades de pagamento ou perfis socioeconômicos distintos.

## Evasão por variáveis numéricas

Além de variáveis categóricas, é útil observar como o churn se distribui em variáveis numéricas. As figuras abaixo mostram histogramas das principais variáveis, separados por churn.

### Tenure (tempo de contrato)
<img width="875" height="583" alt="image" src="https://github.com/user-attachments/assets/7a412370-35b1-4aa5-88ee-c96fba0a0061" />


Clientes que cancelam geralmente têm menos de 20 meses de permanência. A probabilidade de churn diminui significativamente após cerca de 30 meses, indicando que clientes mais antigos tendem a ser fiéis.

### Cobrança mensal (Charges_Monthly)
<img width="875" height="583" alt="image" src="https://github.com/user-attachments/assets/5255a598-abfe-4d13-9ed3-4c511b62f09f" />


Clientes que pagam valores mensais mais elevados (acima de R$ 70) apresentam taxas de churn mais altas. Planos mais baratos parecem reter melhor os clientes.

### Cobrança total (Charges_Total)
<img width="875" height="583" alt="image" src="https://github.com/user-attachments/assets/067e67f9-eeb0-4d70-8116-e7bb9cac5ce9" />


A distribuição dos gastos totais mostra que a maioria dos clientes acumula menos de R$ 4 000 em cobranças. Clientes com churn tendem a apresentar valores totais mais baixos, reforçando a ideia de que cancelam cedo.

### Valor diário (daily_charge)
<img width="875" height="583" alt="image" src="https://github.com/user-attachments/assets/4b32bc31-f2ef-4fc9-a223-fbb85745f790" />


O valor diário segue padrão semelhante ao da cobrança mensal, pois é uma derivação direta. Planos mais caros levam a maiores taxas de churn.

## Correlação entre variáveis


Como atividade opcional, a matriz de correlação das variáveis numéricas foi gerada. O gráfico mostra correlações fortes entre a cobrança mensal e a cobrança total (como esperado) e entre o valor diário e a cobrança mensal. A correlação entre tenure e Charges_Total também é significativa, pois clientes com maior tempo de casa acumulam mais gastos.
<img width="875" height="656" alt="image" src="https://github.com/user-attachments/assets/e2761db4-2362-40c9-969d-ec420ec7900e" />



## Conclusões e recomendações

- **Taxa de churn**: cerca de um quarto dos clientes cancela o serviço. Combater essa evasão pode gerar impacto financeiro importante para a Telecom X.
- **Contrato mensal**: é o principal indicador de churn. Políticas de incentivo para migração para contratos anuais ou bienais podem reduzir a evasão.
- **Método de pagamento**: clientes que utilizam cheque eletrônico têm maior probabilidade de cancelar. Facilitar a transição para pagamento automático ou oferecer benefícios adicionais para esses métodos pode melhorar a retenção.
- **Tempo de contrato**: a maioria dos cancelamentos ocorre nos primeiros 20 meses. Estratégias de “onboarding” e benefícios nos primeiros anos podem aumentar a fidelização.
- **Planos caros**: valores mensais elevados estão associados a maior churn. Revisar a estrutura de preços ou oferecer planos escalonados pode manter clientes sensíveis a preço.

Em resumo, a análise evidenciou que fatores contratuais e financeiros têm maior impacto na evasão que aspectos demográficos. Esses insights podem orientar ações de negócios imediatas e servir como base para modelos de machine learning que prevejam o risco de churn.

