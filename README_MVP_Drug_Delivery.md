# MVP --- Análise de Dados e Boas Práticas

## Associação entre a concentração de polímero, o aparato experimental e o perfil de dissolução de formulações farmacêuticas

Este projeto apresenta uma análise exploratória e estatística de um
conjunto de dados relacionado a formulações farmacêuticas e seus perfis
de dissolução. O objetivo é investigar possíveis associações entre a
concentração de polímero, o aparato utilizado no ensaio de dissolução e
os percentuais de dissolução observados ao longo do tempo.

A análise foi desenvolvida em Python, em formato de notebook, com foco
em organização, pré-processamento, visualização e interpretação dos
dados. **Não é um projeto preditivo e não utiliza modelos de machine
learning.**

## Objetivos

-   Investigar a relação entre a concentração de polímero
    (`polymer_percent`) e os percentuais de dissolução em diferentes
    tempos.
-   Comparar o percentual de dissolução em 60 minutos (`C_60`) entre os
    aparatos USP I e USP II.
-   Explorar a qualidade, a distribuição e as características das
    variáveis disponíveis.
-   Documentar decisões de pré-processamento e suas justificativas.
-   Organizar uma análise reproduzível no Google Colab.

## Hipóteses investigadas

**H1 --- Concentração de polímero:** formulações com maior porcentagem
de polímero tendem a apresentar menores percentuais de dissolução,
especialmente ao final do ensaio.

**H2 --- Aparato experimental:** o tipo de aparelho utilizado no ensaio
(`apparatus_type` --- USP I ou USP II) está associado a diferenças no
percentual de fármaco dissolvido em 60 minutos (`C_60`).

Para H1, `C_60` é tratado como desfecho principal, enquanto `C_120` e
`C_480` são avaliados como desfechos complementares. Também são
realizadas visualizações por tipo de liberação (`IR`, `SR` e `DR`).

## Dados utilizados

O arquivo utilizado é `drug_delivery_dataset_full.csv`, disponibilizado
no repositório GitHub:

-   [Visualizar o arquivo
    CSV](https://github.com/rlopes0390/MVP_An-lise-de-Dados-e-Boas-Pr-ticas/blob/main/drug_delivery_dataset_full.csv)
-   [Acessar a versão RAW do
    CSV](https://raw.githubusercontent.com/rlopes0390/MVP_An-lise-de-Dados-e-Boas-Pr-ticas/main/drug_delivery_dataset_full.csv)

O conjunto possui **2.000 registros e 20 variáveis**. Entre as
principais colunas estão:

  -----------------------------------------------------------------------
  Variável                            Descrição
  ----------------------------------- -----------------------------------
  `formulation_id`                    Identificador da formulação/ensaio

  `api`                               Princípio ativo informado

  `polymer`                           Polímero ou excipiente polimérico
                                      informado

  `api_percent`                       Percentual de API

  `polymer_percent`                   Percentual de polímero

  `filler_percent`                    Percentual de diluente/carga

  `apparatus_type`                    Aparato do ensaio: USP I ou USP II

  `protocol`                          Protocolo/condição de ensaio

  `release_type`                      Tipo de liberação: IR, SR ou DR

  `C_0` a `C_480`                     Valores de dissolução registrados
                                      nos tempos indicados pelas colunas
  -----------------------------------------------------------------------

**Nota sobre a proveniência:** o GitHub é o local de disponibilização do
arquivo utilizado neste projeto. A fonte primária dos dados, autoria
original, licença, período de coleta e condições experimentais completas
não estão identificados nos metadados disponíveis. Portanto, o
repositório não deve ser interpretado como a fonte científica original
do dataset. Essas informações devem ser confirmadas com o responsável
pela disponibilização antes de uma reutilização ou publicação.

## Etapas da análise

1.  **Carregamento e preparação do ambiente:** importação das
    bibliotecas e leitura do CSV diretamente pela URL RAW do GitHub.
2.  **Análise da estrutura e qualidade:** verificação das dimensões,
    tipos de dados, valores ausentes, duplicidades e valores fora de
    limites plausíveis.
3.  **Análise exploratória:** estatísticas descritivas, frequências e
    visualizações das variáveis relevantes.
4.  **Avaliação de H1:** gráficos de dispersão e correlação de Pearson
    entre `polymer_percent` e `C_60`, `C_120` e `C_480`.
5.  **Avaliação de H2:** comparação de `C_60` entre USP I e USP II pelo
    teste t de Student para amostras independentes. O teste de Levene é
    utilizado para avaliar a homogeneidade das variâncias antes da
    comparação.
6.  **Pré-processamento:** avaliação da normalização dos percentuais de
    composição, investigação de valores extremos pelo intervalo
    interquartil (IQR) e criação de indicadores derivados do perfil de
    dissolução.
7.  **Conclusões:** interpretação dos resultados, discussão das
    limitações e resposta às hipóteses.

## Métodos estatísticos

-   **Correlação de Pearson:** avalia a direção e a intensidade da
    associação linear entre a concentração de polímero e os percentuais
    de dissolução.
-   **Teste de Levene:** avalia a homogeneidade das variâncias entre os
    grupos USP I e USP II.
-   **Teste t de Student para amostras independentes:** compara as
    médias de `C_60` entre USP I e USP II, quando a condição de
    homogeneidade das variâncias é considerada razoável.

A comparação entre os aparatos é global e **não é ajustada por tipo de
liberação (`release_type`)**. Por isso, a distribuição dos tipos de
liberação entre os grupos deve ser considerada na interpretação.

## Decisões de pré-processamento

O notebook documenta três frentes principais:

-   **Composição da formulação:** comparação entre manter os percentuais
    originais e normalizá-los proporcionalmente para totalizar 100%. Os
    valores originais são preservados na base principal; a normalização
    é tratada como análise de sensibilidade.
-   **Valores extremos:** identificação de possíveis valores extremos
    pelo método IQR e comparação com uma alternativa de winsorização. Os
    registros não são excluídos automaticamente.
-   **Indicadores derivados:** cálculo da área sob a curva de dissolução
    (`AUC_0_480`) e da taxa média de dissolução entre 0 e 60 minutos
    (`taxa_media_0_60`), sem substituir as variáveis temporais
    originais.

As bases original, de trabalho e com indicadores derivados são mantidas
separadas para favorecer a rastreabilidade.

## Como executar

1.  Abra o [Google Colab](https://colab.research.google.com/).
2.  Selecione **Arquivo → Fazer upload de notebook**.
3.  Envie o arquivo `.ipynb` deste projeto.
4.  Confirme que o repositório GitHub está público e que a URL RAW do
    CSV está acessível.
5.  Selecione **Ambiente de execução → Executar tudo**.
6.  Confira as saídas, tabelas e gráficos gerados e verifique se todas
    as células foram executadas sem erros.

O notebook realiza a leitura do dataset diretamente pela URL RAW do
GitHub; não é necessário fazer upload manual do CSV no Colab.

## Bibliotecas utilizadas

-   `pandas` --- manipulação e análise de dados;
-   `numpy` --- operações numéricas;
-   `matplotlib` e `seaborn` --- visualização de dados;
-   `scipy` --- testes estatísticos;
-   `statsmodels` --- suporte a análises estatísticas utilizadas no
    notebook.

## Limitações

-   A fonte primária, a autoria original e a licença do dataset não
    estão documentadas nos materiais disponíveis.
-   Não há informações completas sobre lotes, replicatas, plano amostral
    ou todos os parâmetros experimentais.
-   A independência entre os registros é uma premissa adotada na análise
    e não pode ser confirmada com os metadados disponíveis.
-   A correlação de Pearson avalia relações lineares e pode não
    representar relações não lineares.
-   A comparação pelo teste t não controla possíveis diferenças na
    distribuição de `release_type` ou de outras características entre os
    aparatos.
-   Os resultados representam associações e diferenças observadas no
    conjunto analisado; não demonstram causalidade, equivalência
    farmacopéica, eficácia clínica ou desempenho de produtos comerciais.

## Transparência no uso de IA

Ferramentas de inteligência artificial generativa foram utilizadas como
apoio à estruturação do notebook, elaboração e revisão de comentários,
organização do código e redação de interpretações. A estudante é
responsável por revisar o conteúdo, compreender os procedimentos,
executar e validar o notebook e conferir os resultados antes da entrega.

## Referências técnicas

-   [Documentação do pandas](https://pandas.pydata.org/docs/)
-   [Documentação do NumPy](https://numpy.org/doc/)
-   [Documentação do SciPy](https://docs.scipy.org/doc/scipy/)
-   [Documentação do Matplotlib](https://matplotlib.org/stable/)
-   [Documentação do seaborn](https://seaborn.pydata.org/)
-   [Documentação do statsmodels](https://www.statsmodels.org/stable/)

------------------------------------------------------------------------

**Autora:** Lohaine das Neves Pereira Cruz\
**Projeto:** MVP --- Análise de Dados e Boas Práticas\
**Ambiente recomendado:** Google Colab / Jupyter Notebook
