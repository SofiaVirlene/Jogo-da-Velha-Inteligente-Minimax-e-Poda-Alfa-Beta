# 🎮 Jogo da Velha Inteligente — Minimax e Poda Alfa-Beta

<p align="center">
  <strong>Inteligência Artificial aplicada à busca adversarial</strong>
</p>

<p align="center">
  Projeto acadêmico desenvolvido em Python como atividade da disciplina de Inteligência Artificial do IFPI.
</p>

---

## 📌 Sobre o projeto

Este projeto consiste no desenvolvimento de um software jogador de **Jogo da Velha**, utilizando técnicas de busca adversarial da Inteligência Artificial.

Foram implementados os algoritmos **Minimax** e **Minimax com poda Alfa-Beta**, permitindo analisar possíveis jogadas, escolher decisões estratégicas e comparar o desempenho das duas abordagens.

A aplicação possui uma interface gráfica interativa desenvolvida com `ipywidgets`, executada no Google Colab.

## ✨ Funcionalidades

- 🤖 **Humano contra Computador:** jogue contra a inteligência artificial.
- 🧠 **Computador contra Computador:** acompanhe duas inteligências artificiais disputando uma partida.
- 🎯 **Escolha do primeiro jogador:** defina quem inicia o jogo.
- 🔄 **Reiniciar partida:** comece uma nova partida quando desejar.
- 📊 **Comparação de algoritmos:** análise da quantidade de nós visitados e do tempo de execução.
- 📈 **Gráficos e tabelas:** visualização dos resultados experimentais.

## 🧠 Algoritmos utilizados

### Minimax

Algoritmo de busca adversarial que analisa as possíveis jogadas e escolhe aquela que oferece o melhor resultado, considerando que o adversário também tomará decisões ótimas.

### Minimax com poda Alfa-Beta

Otimização do Minimax que elimina ramos desnecessários da árvore de busca, reduzindo o esforço computacional sem alterar o valor da decisão final.

## 📊 Resultados dos experimentos

A comparação inicial foi realizada a partir do tabuleiro vazio.

| Métrica | Minimax | Alfa-Beta |
|---|---:|---:|
| Nós visitados | 549.946 | 18.297 |
| Redução de nós | — | 96,67% |

Nos experimentos com as nove aberturas possíveis do jogador humano, a poda Alfa-Beta apresentou uma redução média de **94,44%** na quantidade de nós visitados.

Os resultados demonstraram a eficiência da poda Alfa-Beta na otimização da busca.

## 🛠️ Tecnologias utilizadas

- **Python** — linguagem de programação.
- **Google Colab** — ambiente de desenvolvimento e execução.
- **ipywidgets** — construção da interface interativa.
- **Matplotlib** — geração dos gráficos.
- **Pandas** — organização e apresentação dos resultados.

## ▶️ Como executar

1. Faça o download do arquivo `Jogo_da_Velha_Trabalho_de_IA.ipynb`.
2. Acesse o [Google Colab](https://colab.research.google.com/).
3. Clique em **Arquivo → Fazer upload de notebook**.
4. Selecione o arquivo `.ipynb`.
5. Execute as células na ordem apresentada.
6. Aguarde a instalação e inicialização dos componentes da interface.
7. Escolha o modo de jogo e comece a jogar!

## 📁 Arquivos do projeto

- `Jogo_da_Velha_Trabalho_de_IA.ipynb` — implementação, interface e experimentos.
- `Relatorio_SBC_Jogo_da_Velha.pdf` — relatório acadêmico do projeto.

## 🎓 Informações acadêmicas

**Instituição:** Instituto Federal do Piauí (IFPI) — Campus Picos  
**Curso:** Tecnologia em Análise e Desenvolvimento de Sistemas (ADS)  
**Disciplina:** Inteligência Artificial  
**Professor:** Rogério Figueredo de Sousa  
**Aluna:** Sofia Virlene Lopes Pereira

---

<p align="center">
  Desenvolvido com 🧠, Python e muita dedicação.
</p>
