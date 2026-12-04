\# Desafio 02 — Análise Exploratória: Desempenho de Alunos em Cursinho



Análise exploratória completa em Python sobre a base `cursinho\_notas.csv`, com limpeza de dados, estatística descritiva, gráficos e teste de hipótese\[cite: 1, 2, 3].



\*\*Integrante:\*\* Sergio Murilo Santos da Silva (realização individual)



\## 1. Base Escolhida

Base `cursinho\_notas.csv` com 368 linhas e 8 colunas (`id\_aluno`, `turno`, `bairro`, `idade`, `horas\_estudo\_semana`, `faltas`, `fez\_simulados` e `nota\_final`), atendendo ao mínimo de 300 linhas do desafio\[cite: 1, 4, 15].



\## 2. Perguntas Investigadas

1\. \*\*Há diferença na nota final entre os turnos da Manhã e da Noite?\*\* (Ajuda a coordenação pedagógica a avaliar apoio por turno)\[cite: 4].

2\. \*\*Como varia a nota final entre os bairros e qual a relação com horas de estudo semanais?\*\* (Ajuda a direcionar reforço e incentivar estudo)\[cite: 4].

3\. \*\*Alunos que fazem simulados têm nota final maior do que os que não fazem?\*\* \*(Teste de hipótese comparando dois grupos)\*\[cite: 1, 3, 4].



\## 3. Preparação dos Dados

\* Remoção de 8 linhas duplicadas exatas\[cite: 15].

\* Padronização de categorias em `turno` (`Manhã` e `Noite`) e `fez\_simulados` (`Sim` e `Não`).

\* Remoção de 2 registros com idades fora da faixa realista (`200` e `180`), restando 358 linhas em `dados/cursinho\_notas\_tratado.csv`\[cite: 17].



\## 4. Principais Conclusões e Teste de Hipótese

\* \*\*Turnos:\*\* Manhã (média 56,91; mediana 56,35) e Noite (média 56,36; mediana 56,00) têm desempenhos muito próximos\[cite: 18].

\* \*\*Bairros e estudo:\*\* Vinhais tem a maior média (58,03) e Maiobão a menor (55,29, com média de 8,66 h/semana de estudo)\[cite: 18]. Horas de estudo têm correlação positiva moderada com a nota final ($r \\approx 0,51$)\[cite: 18].

\* \*\*Teste de hipótese (`fez\_simulados`):\*\*

&#x20; \* $H\_0$: médias iguais entre quem fez e quem não fez simulados\[cite: 3, 4, 19].

&#x20; \* $H\_1$: médias diferentes entre os dois grupos\[cite: 3, 4, 19].

&#x20; \* Quem fez simulados (\*\*Sim\*\*, média 59,32) teve \*\*+5,36 pontos\*\* a mais na média do que quem não fez (\*\*Não\*\*, média 53,96), com teste $t = 4,5420$ e \*\*valor-$p = 0,000008$\*\* ($< 0,05$). Rejeita-se $H\_0$: a diferença é estatisticamente significativa\[cite: 3, 4, 19].



\## 5. Reflexão

\* Em Python, limpar textos bagunçados, remover duplicados/outliers, gerar gráficos e rodar testes de hipótese é muito mais rápido e repetível do que em planilha\[cite: 1, 2, 3, 5].

\* Trabalho feito individualmente por Sergio Murilo Santos da Silva\[cite: 5].



\## Arquivos e Como Rodar

\* `dados/cursinho\_notas.csv`: base original intacta\[cite: 2, 5, 8].

\* `dados/cursinho\_notas\_tratado.csv`: base limpa.

\* `desafio02\_analise\_cursinho.ipynb`: notebook executado com código, tabelas e gráficos\[cite: 5, 8, 9].

\* `requirements.txt`: dependências Python.



Para visualizar no GitHub, basta clicar em `desafio02\_analise\_cursinho.ipynb`\[cite: 8, 9]. Para rodar no computador (Python 3.10+), instale as bibliotecas com `pip install -r requirements.txt` e execute todas as células do notebook mantendo a pasta `dados/` ao lado\[cite: 8, 9].

