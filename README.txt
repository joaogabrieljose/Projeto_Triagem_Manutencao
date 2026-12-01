============================================================
             TRIAGEM DE PEDIDOS DE MANUTENÇÃO
============================================================

Unidade Curricular: Inteligência Artificial
Curso: Engenharia Informática e Multimédia
Instituição: Instituto Politécnico de Castelo Branco


1. DESCRIÇÃO DO PROJETO
------------------------------------------------------------

O presente projeto tem como objetivo desenvolver e avaliar
modelos de aprendizagem automática capazes de apoiar a
triagem de pedidos de manutenção num contexto académico.

Os pedidos são classificados em duas classes:

    0 - Pedido não urgente
    1 - Pedido urgente

Foram estudadas três famílias de classificadores:

    - Árvore de Decisão (Decision Tree);
    - Random Forest;
    - Multilayer Perceptron (MLP).

O modelo desenvolvido funciona como uma ferramenta de apoio
à decisão, não substituindo a intervenção humana.


2. REQUISITOS DE SOFTWARE
------------------------------------------------------------

Ambiente de desenvolvimento:

    Python 3.9.6
    Visual Studio Code
    Jupyter Notebook

Principais bibliotecas utilizadas:

    NumPy          2.0.2
    Pandas         2.3.3
    Matplotlib     3.9.4
    Scikit-learn   1.6.1
    Jupyter        1.1.1
    IPykernel      6.29.5

A lista de dependências encontra-se no ficheiro
requirements.txt.


3. ORGANIZAÇÃO DO PROJETO
------------------------------------------------------------

    Trabalho_IA/
    |
    |-- dados/
    |   |-- treino.csv
    |   |-- validacao.csv
    |   |-- teste.csv
    |   |-- rotulos_teste.csv
    |
    |-- notebooks/
    |   |-- projeto_ia.ipynb
    |
    |-- requirements.txt
    |-- README.txt
    |-- relatorio.pdf

Descrição dos conjuntos de dados:

    treino.csv
        1800 pedidos utilizados na análise exploratória
        e no treino inicial dos modelos.

    validacao.csv
        600 pedidos utilizados na comparação e seleção
        das configurações e dos limiares.

    teste.csv
        600 pedidos utilizados na avaliação final.

    rotulos_teste.csv
        Classes reais dos pedidos do conjunto de teste,
        associadas através do atributo id_pedido.


4. CONFIGURAÇÃO DO AMBIENTE
------------------------------------------------------------

4.1. Extrair o ficheiro ZIP para uma pasta local.

4.2. Abrir um terminal na diretoria principal do projeto.

4.3. Criar um ambiente virtual.

    Windows:

        python -m venv .venv

    macOS / Linux:

        python3 -m venv .venv

4.4. Ativar o ambiente virtual.

    Windows (PowerShell):

        .\.venv\Scripts\Activate.ps1

    macOS / Linux:

        source .venv/bin/activate

4.5. Instalar as dependências.

        python -m pip install -r requirements.txt

4.6. Verificar a consistência das dependências.

        python -m pip check

    Resultado esperado:

        No broken requirements found.


5. EXECUÇÃO DO NOTEBOOK
------------------------------------------------------------

5.1. Execução através do Visual Studio Code

    1. Abrir a pasta Trabalho_IA no Visual Studio Code.

    2. Instalar as extensões Python e Jupyter, caso ainda
       não estejam instaladas.

    3. Abrir o ficheiro:

        notebooks/projeto_ia.ipynb

    4. Selecionar o kernel correspondente ao ambiente
       virtual .venv.

    5. Reiniciar o kernel através da opção Restart.

    6. Executar todas as células através da opção Run All.

    7. Aguardar a conclusão da execução.


5.2. Execução através do Jupyter Notebook

    Com o ambiente virtual ativo, executar:

        cd notebooks
        python -m notebook

    Abrir o ficheiro projeto_ia.ipynb no navegador.

    Reiniciar o kernel e executar todas as células
    sequencialmente.


6. PROTOCOLO EXPERIMENTAL
------------------------------------------------------------

A divisão original dos dados foi preservada durante
todo o processo experimental.

Foram avaliadas seis configurações de modelos e cinco
limiares de classificação por configuração, totalizando
30 combinações.

Os limiares utilizados foram:

    0.20, 0.35, 0.50, 0.65 e 0.80

A seleção da configuração final foi realizada com base
no menor custo médio no conjunto de validação.

Após a seleção, foi efetuado um novo treino utilizando
os 2400 pedidos dos conjuntos de treino e validação.

O conjunto de teste foi utilizado exclusivamente para
a avaliação final, sem alteração posterior da configuração
ou do limiar selecionado.

A semente aleatória utilizada foi 42.


7. RESULTADOS ESPERADOS
------------------------------------------------------------

Modelo selecionado:

    Experiência:          RF01
    Classificador:        RandomForestClassifier
    Número de árvores:    100
    Profundidade máxima:  6
    Semente aleatória:    42
    Limiar:               0.20

Resultados no conjunto de teste:

    Verdadeiros negativos (TN): 267
    Falsos positivos (FP):      186
    Falsos negativos (FN):       35
    Verdadeiros positivos (TP): 112

    Accuracy:             0.6317
    Precision:            0.3758
    Recall:               0.7619
    F1-score:             0.5034
    Taxa de sinalização:  0.4967
    Custo total:          326
    Custo médio:          0.5433

O custo médio foi calculado através da expressão:

    Custo médio = (4 * FN + FP) / N

Em que N representa o número total de pedidos avaliados.


8. OBSERVAÇÕES IMPORTANTES
------------------------------------------------------------

- Os ficheiros CSV originais não devem ser modificados.

- A estrutura das pastas deve ser preservada, uma vez
  que o notebook utiliza caminhos relativos.

- A diretoria de trabalho do notebook deve corresponder
  à pasta notebooks/.

- Todas as células devem ser executadas sequencialmente,
  desde a primeira até à última.

- Durante o treino dos modelos MLP poderão surgir avisos
  de convergência (ConvergenceWarning). Estes avisos foram
  identificados e analisados durante a fase experimental.

- O modelo final é criado e avaliado durante a execução
  do notebook, não sendo necessário carregar um modelo
  previamente treinado.

- Os dados utilizados são simulados, pelo que os resultados
  não garantem o mesmo desempenho num contexto real.

- A pasta do ambiente virtual (.venv) não é incluída
  na entrega, devendo ser criada conforme as instruções
  apresentadas neste documento.


============================================================
                     FIM DO DOCUMENTO
============================================================