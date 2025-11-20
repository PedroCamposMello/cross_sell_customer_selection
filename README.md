# Seleção estratégica de clientes para cross-sell de seguro veicular com integração em Google Sheets

## Contexto

Uma empresa atua no mercado oferecendo planos de saúde em um modelo de pagamento anual para seus segurados. Como parte de sua estratégia de expansão, pretende lançar um novo produto: o **seguro veicular**. Para sustentar esse lançamento, foram realizadas pesquisas com clientes do ano anterior a fim de identificar o interesse e a probabilidade de adesão ao produto.

O contato com os clientes que serão abordados pela campanha de marketing será feito por telefone. Para a primeira rodada da campanha, a empresa dispõe de uma capacidade limitada de até **2.000 ligações**.

O time de marketing da empresa possui o costume de trabalhar com o ambiente do Google, ou seja, Google, Sheets, Google Docs etc… Portanto, é importante que qualquer solução oferecida a este departamento venha dentro deste ambiente.

## Problema

Diante da limitação no número de contatos, torna-se necessário **definir criteriosamente quais clientes devem ser priorizados** para receber a oferta do seguro veicular. Sem essa seleção estratégica, há risco de desperdício de recursos e de redução na eficácia da ação comercial.

## Objetivo

O projeto tem como objetivo **desenvolver uma estratégia de seleção de clientes** que maximize a efetividade das 2.000 ligações disponíveis, aumentando a probabilidade de conversão em vendas e garantindo maior retorno financeiro para a empresa com o lançamento do novo produto.

## Fonte dos dados

https://www.kaggle.com/datasets/anmolkumar/health-insurance-cross-sell-prediction/data

Obs.: O contexto do problema foi ligeiramente modificado para adicionar algumas restrições que o tornam mais próximo de um cenário real. 

---

# Planejamento da solução

## Produto final

Como o time de marketing é habituado a usar o ambiente de trabalho do Google, a entrega da solução será feita por meio de uma função no Google Sheets associada a uma API que fará a comunicação com um modelo de classificação por ordenamento.

O usuário colocará os dados do potencial cliente na planilha e o modelo retornará o Score de Propensão a Compra deste cliente. Dessa forma o usuário poderá ordenar os prospectos do maior score para o menor, potencializando suas chances de realizar uma venda.

## Algoritmos ensaiados

**Algoritmos:** K Nearest Neighbors (KNN) , Regressão Logística, Extra Trees Classifier, XGBoost Classifier, Random Forest Classifier.
**Métricas de performance:** Precision@k, Reacall@k e F1-Score@k.

## Principais ferramentas utilizadas

Python 3.11, Pandas, Scikit-learn, Matplotlib, Seaborn, XGBoost, BayesSearchCV, Flask e Back4app Cloud (host da API).

# Desenvolvimento

## Estratégia da solução

O procedimento para o desenvolvimento da solução foi estruturado para se adequar ao método CRISP-DS para projetos de desenvolvimento de algoritmos de machine learning, o que permite o aprimoramento cíclico dos resultados até a obtenção de métricas satisfatórias. Os passos seguidos foram:

- **Passo 1: Pré-processamento** - Carregamento e verificação dos dados brutos, renomeação de variáveis, verificação de tipos de variáveis, busca e tratamento de valores faltantes, verificação de dados duplicados e demais tratamentos prévios.
- **Passo 2: Exploração e Transformação de Dados** - Análise exploratória de dados (EDA), mindmap de dados, criação de variáveis derivadas (feature engineering), aplicação de filtros relevantes.
- **Passo 3: Preparação dos Dados** - Separação dos dados em bases de treino, validação e teste e preparação dos dados para utilização em algoritmos de machine learning com aplicação de scalers, enconders e transformações de natureza dos dados.
- **Passo 4: Seleção de Variáveis** - Seleção de variáveis relevantes para os modelos utilizando a importância das variáveis para um modelo de árvore (Extra Trees).
- **Passo 5: Algoritmos de Machine Learning** - Ensaios com vários algoritmos para seleção do mais adequado, utilizando métricas de performance como base para a seleção.
- **Passo 6: Otimização de Hiperparâmetros** - Otimização para o modelo selecionado utilizando o método Baysiano de otimização.
- **Passo 7: Avaliação do Modelo** - Comparação da performance do modelo com métodos manuais de ordenamento da lista de potenciais clientes.
- **Passo 8: Simulação de Produção** - Simulação em jupyter notebook do processo de processamento dos dados de produção e geração dos scores de propensão à compra.
- **Passo 9: Deploy do Modelo** - Construção da API (webapp) e script do Google Sheets, para entrega final ao usuário.

Cada passo, até o 8º, foi realizado dentro de um jupyter notebook, podendo ser acessados na pasta notebooks.

![image.png](img/01.PNG)

# Resultados

## Mapa de variáveis com sugestões

![image.png](img/mindmap.png)

Durante a etapa de exploração dos dados foi feito mindmap das variáveis do modelo com algumas sugestões de novas variáveis cujo levantamento pode ser útil para uma melhora na performance.

**Variáveis**

- **Id** - Código de identificação do cliente.
- **Gender** - Sexo do cliente.
- **Age** - Idade do cliente.
- **Driving_License** - Indicador de se o cliente possui habilitação de motorista ou não (1: Possui; 0: Não possui).
- **Region_Code** - Código identificador da região onde o cliente vive.
- **Previously_Insured** - Indicador de se o cliente já possui um seguro veicular ou não (1: Possui; 0: Não possui).
- **Vehicle_Age** - Idade do veículo do cliente.
- **Vehicle_Damage** - Indicador de se o cliente já teve seu veículo danificado no passado.
- **Annual_Premium** - Valor que o cliente paga ao ano para manter o plano.
- **Policy_Sales_Channel** - Código identificador do canal de comunicação usado para contatar o cliente. Por exemplo (e-mail, telefone, pessoal, terceiros...).
- **Vintage** - Número de dias em que o cliente está associado à empresa (adesão ao premium).
- **Response** - ALVO - Resposta da pesquisa de interesse (1: Interessado; 0: Não interessado).

**Descrição das possíveis variáveis derivadas:**

- **Age_Profile**: Categorização da idade dos clientes em faixas etárias.
- **Fidelity**: Categorização do tempo de permanência do cliente no plano premium para caracterizar a fidelidade do cliente.
- **Income_Proxy**: Categorização do valor pago no plano pelos clientes para servir como uma aproximação da faixa de renda do cliente.

**Descrição das ideias de novas variáveis para serem levantadas:**

- **Time_Since_Driving_License**: Tempo desde que o cliente adquiriu a habilitação de motorista.
- **Occupation**: Profissão ou atividade econômica que o cliente exerce.
- **Income**: Renda ou faixa de renda do cliente.
- **Marital_Status**: Estado civil do cliente.
- **Risk_Profile**: Derivada de Age_Profile e Time_Since_Driving_License, pode ser um indicador para o índice de risco de envolvimento do cliente em acidentes de trânsito.
- **Urban/Rural**: Tendo as descrições dos códigos de região, pode-se categorizar se o cliente vive em áreas urbanas ou rurais.
- **Regional_Risk**: Tendo as descrições dos códigos de região, pode-se categorizar o índice de risco de acidentes de trânsito com base na região.
- **Digital/Analog**: Tendo as descrições dos códigos de canal de comunicação, pode-se categorizar se os clientes preferem canais digitais ou analógicos para comunicação.
- **Service_Usage_Frequency**: Frequência com que o cliente utiliza o plano de saúde.
- **Vehicle_model**: Modelo do veículo do cliente.
- **Vehicle_Manufacturer**: Fabricante do veículo do cliente.
- **Vehicle_Market_Value**: Valor médio de mercado do veículo do cliente.

## Comparativo dos modelos testados

![image.png](img/02.PNG)

Os resultados estão ordenados do maior Top K Precision (Precision@k) para o menor. Os clientes foram ordenados com base no score de propensão à compra gerado pelo modelo. 

Como é importante acertar o máximo possível os clientes interessados pela contratação do seguro veicular, visto que a primeira rodada da campanha de marketing contemplará apenas 2000 contatos, a métrica definidora foi a **precisão (Precision@k)**, no caso, a precisão para os 2000 primeiros contatos ordenados (**k=2000**). 

A métrica Precision@k consiste na contagem dos contatos interessados dentre os 2000 selecionados dividido pelo total de contatos selecionados, ou seja, 2000.

O modelo selecionado foi o **XGBoost**, por apresentar a melhor performance e também por gerar um arquivo de tamanho aceitável para um deploy em produção em uma nuvem.

## Desempenho técnico do modelo otimizado

![image.png](img/03.PNG)
![image.png](img/04.PNG)

Após o processo de otimização, o XGBoost obteve Precision@k de **0,54 na base de treino e 0,45 na base de teste.** A queda não muito abrupta na precisão é um indicativo de que não houve overfitting no treinamento do modelo.

## Desempenho do modelo otimizado para o negócio

![image.png](img/05.PNG)

A fim de medir o ganho de performance do modelo para o negócio, fez-se um comparativo com formas manuais de ordenamento, no caso, uma mera seleção aleatória dos contatos e uma seleção levando em consideração insights obtidos a partir da exploração e análise dos dados.

Frente a esses métodos, o modelo de machine-learnig é **3,78 vezes mais preciso** (Precision@k) do que o método de seleção aleatória e **1,51 vezes mais preciso** do que a seleção manual com base na análise dos dados.

![image.png](img/06.PNG)

A curva de ganho mostra quantos clientes interessados, em termos percentuais em relação ao total de interessados existentes (eixo vertical), foram capturados pelo modelo após a abordagem de uma determinada porcentagem da base total (eixo horizontal).

A linha vertical pontilhada representa o ponto na base de dados em que se atinge 2000 contatos e a linha diagonal tracejada representa a performance um modelo de seleção aleatória teórico.

A partir deste gráfico, pode-se comparar o desempenho do modelo em relação aos outros métodos.

![image.png](img/07.PNG)

A curva de Lift é outra maneira de comparar os métodos de ordenamento dos contatos. A linha horizontal tracejada representa o desemprenho de um modelo de seleção aleatório teórico. O eixo horizontal representa o percentual abordado da base total e o eixo vertical representa o Lift, ou seja, quantas vezes o método em questão é melhor que o aleatório.

## Insights

Os insights obtidos através da análise exploratória de dados (EDA) foram utilizados na construção do método de seleção manual que, apesar de não desempenhar melhor que o modelo, pode trazer informações importantes a respeito do perfil dos clientes interessados na contratação do seguro veicular.

O ordenamento dos contatos no método manual foi realizado segundo as seguintes regras em ordem de prioridade:

- **Não possui seguro:** Praticamente todos os interessados não possuem seguro veicular, conforme a matriz abaixo (response 0: não interessado, response 1: interessado, previously_insured 0: Não possui seguro, previously_insured 1: Possui seguro).
![image.png](img/08.PNG)
- **Já tiveram o veículo danificado:** Praticamente todos os interessados já tiveram o veículo danificado, conforme a matriz abaixo (response 0: não interessado, response 1: interessado, vehicle_damage 0: Nunca danificou o veículo, vehicle_damage 1: Já danificou o veículo).
![image.png](img/10.PNG)
- **Idade entre 40 e 45:** O perfil e idade dos interessados está concentrado nesta faixa conforme o gráfico abaixo (response 0: não interessado, response 1: interessado, age: idade).
![image.png](img/09.PNG)
- **Veículo com idade entre 1 e 2 anos:** Dentre os interessados, a predominância está nas pessoas com veículos com idade entre 1 e 2 anos, conforme a matriz abaixo (response 0: não interessado, response 1: interessado).
![image.png](img/11.PNG)
- **Homens**: Há uma leve predominância dos homens dentre os interessados no seguro veicular, conforme a matriz abaixo (response 0: não interessado, response 1: interessado, gender male: homem, gender female: mulher).
![image.png](img/12.PNG)

## Explicabilidade do modelo

![image.png](img/13.PNG)

O gráfico acima mostra o grau de importância de cada variável para o modelo. Algumas variáveis como o sexo do cliente foram descartas posteriormente por não apresentarem importância significativa para um modelo de árvore de decisão.

Nota-se claramente que, assim como no método de seleção manual, o fato do cliente possuir ou não um seguro veicular e se o veículo já foi ou não danificado no passado, são atributos chave para a probabilidade de se interessarem pelo seguro veicular que será ofertado. A idade do cliente e do veículo do cliente também são importantes e as nuances estão nas outras variáveis.

## Arquitetura do aplicativo Webapp juntamente com o Google Sheets

![image.png](img/15.PNG)

O aplicativo o seguinte processo:

1. O arquivo API_tester.ipynb é um notebook que carregará os dados e dos clientes dos quais deseja-se saber o socore de propensão a compra do seguro veicular. A planilha no Google Sheets segue o memo propósito e processo, portanto ambas as pontas podem ser usadas para coletar as informações de score de propensão.
2. Os dados dos clientes são enviados via API request para o handler.py solicitando o score.
3. O handler.py chama as funções do v_insurance.py para o processamento dos dados.
4. O v_insurance.py carrega os scalers e encoders e realiza o processamento dos dados. Ele também possui a função para realização da previsão.
5. O v_insurance.py fornece as funções que geram os dados processados junto com a função de previsão.
6. Carrega-se o modelo de previsão e gera-se a previsão.
7. Envia-se a previsão para o API_tester.ipynb ou para a planilha no Google Sheets

![image.png](img/14.png)

No Google Sheets o usuário dispõe de um botão de interface que solicita os scores uma vez que os dados dos clientes estejam devidamente tabulados.

O script faz a solicitação de score de propensão para cada um dos registros na planilha e os exibe na coluna Vechicle_Insurance_Probalility.

![image.png](img/16.png)

# Conclusão

A solução desenvolvida mostrou que é possível **potencializar os resultados da campanha de cross-sell** utilizando um modelo de machine-learning para priorizar os clientes com maior propensão à compra do seguro veicular.

Com o modelo escolhido (XGBoost), obteve-se até **3,8 vezes mais precisão** em relação à seleção aleatória e **1,5 vez mais precisão** em relação a regras manuais. Isso significa que, com as mesmas **2.000 ligações disponíveis**, a empresa poderá falar com muito mais clientes realmente interessados no produto.

Além da performance, a entrega foi pensada para o uso diário do time: os scores de propensão são disponibilizados diretamente no **Google Sheets**, ambiente já dominado pela equipe de marketing, garantindo **facilidade de uso, rapidez na adoção e impacto imediato no negócio**.

# Próximos passos

Como próximos passos pode-se testar novos arranjos de variáveis, adicionando-as e removendo-as a fim de verificar se é possível obter ganhos de performance.

No contexto do negócio, pode ser interessante obter algumas das sugestões de variáveis levantadas na exploração de dados.

---

# Instalação

## Passo 1

Criar um ambiente virtual em uma plataforma de sua escolha usando a **versão 3.11.13** do Python.

## Passo 2

Instalar os pacotes necessários através do seguinte comando:

```python
pip install -r requirements.txt
```

O comando deve ser executado a partir do diretório raiz do projeto, onde está localizado o arquivo requirements.txt.

## Passo 3

O projeto está instalado.

---

# Configuração do aplicativo

Inserir o endereço do domínio do aplicativo hospedado no servidor web no API_tester.ipynb:

![image.png](img/17.PNG)

Inserir o endereço do domínio do aplicativo hospedado no servidor web no script do Google Sheets na seção “Production Server”:

![image.png](img/18.PNG)