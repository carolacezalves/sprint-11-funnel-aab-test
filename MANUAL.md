# Manual de execução — Funil e teste A/A/B

1. Na raiz do projeto, instale as dependências com `python -m pip install -r requirements.txt`.
2. Coloque o ficheiro original `logs_exp_us.csv`, delimitado por tabulações, em `data/raw/`.
3. Abra o [notebook](notebooks/analise_sprint_11.ipynb) no VS Code ou Jupyter, selecione o ambiente Python do projeto e execute todas as células.

O funil distingue alcance por evento de sequência temporal. As taxas da experiência usam utilizadores ativos de cada grupo na janela observada. O critério principal aplica Holm aos 20 testes com α = 0,05.
