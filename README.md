# Trabalho Final de IA — Sistema de Triagem Hospitalar

# Integrantes:
   - Carlos Henrriky Vieira Sousa - 514128
   - Eduardo Cardoso Andrade Carvalho - 538281
   - Paulo Ricardo Monteiro da Silva - 517115
   - Roberth Douglas Da Silva Costa - 508622


Sistema que combina uma **Rede Bayesiana** (para estimar a gravidade de pacientes) com **algoritmos de busca** (FIFO, Gulosa e A*) para otimizar a ordem de atendimento em uma triagem hospitalar.


## Pré-requisitos

- Python 3.8+
- Jupyter Notebook, JupyterLab ou Google Colab

## Instruções de Execução

1. Clone o repositório:
   ```bash
   git clone git@github.com:Henrriky2014/Projeto-Final-IA.git
   cd Projeto-Final-IA
   ```

2. Abra o notebook `Trabalho_Final_de_IA.ipynb` (localmente no Jupyter/JupyterLab, ou fazendo upload no Google Colab).

3. Instale as dependências rodando a primeira célula do notebook (ela já faz isso automaticamente):
   ```bash
   pip install pgmpy networkx pandas matplotlib
   ```

4. Execute todas as células em ordem, de cima para baixo (no Jupyter/Colab: **Run All** ou `Cell > Run All`). O notebook está dividido em:
   - Instalação e importação das bibliotecas
   - Construção da Rede Bayesiana e das CPTs
   - Implementação dos algoritmos de triagem (FIFO, Gulosa e A*)
   - Execução dos experimentos e geração dos gráficos comparativos
   - Visualização da rede e simulação do atendimento

5. Os resultados (gráficos e simulação da fila de atendimento) serão exibidos diretamente no notebook.
