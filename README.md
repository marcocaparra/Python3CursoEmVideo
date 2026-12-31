# Python 3 — Exercícios e estudos de programação

Este é meu registro de estudos dos três Mundos do curso de Python 3 do professor **Gustavo Guanabara**, do **Curso em Vídeo**. Reuni anotações de aula, desafios e programas de terminal até a aula 23.

## Roteiro de estudos

| Etapa | O que pratiquei | Material |
| --- | --- | --- |
| Mundo 1 | Entrada e saída de dados, tipos, operadores, módulos e condições | [Aulas](Mundo%201/Classes/) · [Exercícios](Mundo%201/Exercises/) · [Desafios](Mundo%201/Challenges/) |
| Mundo 2 | Condições aninhadas e repetição com `for` e `while` | [Aulas](Mundo%202/Classes/) · [Exercícios](Mundo%202/Exercises/) |
| Mundo 3 | Tuplas, listas, dicionários, funções, pacotes e tratamento de exceções | [Aulas](Mundo%203/Classes/) · [Exercícios](Mundo%203/Exercices/) |

Concluí os três Mundos do curso. Na branch `main`, os nomes dos arquivos e das pastas de exercícios identificam **114 desafios distintos** entre EX01 e EX115. A sequência passa do EX111 ao EX113.

## Como executar

Com Git e Python 3 instalados, abra um terminal e execute:

```bash
git clone https://github.com/marcocaparra/Python3CursoEmVideo.git
cd Python3CursoEmVideo
python "Mundo 1/Exercises/EX01 - Olá Mundo.py"
```

O primeiro exercício imprime a saudação duas vezes, primeiro diretamente e depois por meio de uma variável. Se o seu sistema usar `python3`, substitua `python` nos comandos.

A maioria dos exemplos usa a biblioteca padrão. A aula 8 usa `emoji` e o exercício 21 usa `pygame`. Para esses exemplos, instale os pacotes em um ambiente virtual ativo com `python -m pip install emoji pygame`. Execute o EX21 dentro de `Mundo 1/Exercises` para que ele encontre o MP3 pelo caminho relativo.

## Projeto final · EX115

O [programa de cadastro](Mundo%203/Exercices/EX115%20-%20Projeto%20Final/) separa o menu das operações de arquivo. Para testar com dados fictícios, abra um terminal na raiz do repositório e execute:

```bash
cd "Mundo 3/Exercices/EX115 - Projeto Final"
python main.py
```

Escolha **2** para cadastrar um nome e uma idade, **1** para conferir a listagem e **3** para sair. O programa grava os registros em `pessoas.txt` na pasta de execução. Para começar com uma lista vazia, copie apenas `main.py` e a pasta `lib/` para uma pasta nova e execute `python main.py` nela.

## Notas de compatibilidade

Na verificação com Python 3.13, dois arquivos apresentaram erros de sintaxe: a aula 12 do Mundo 2 (linha 34) e o exercício 96 do Mundo 3 (linha 11). Os demais arquivos passaram pela análise sintática. Cada exercício pode ser executado separadamente.

## Autoria e créditos

Preparei estas resoluções e anotações com base nas aulas e nos desafios do professor Gustavo Guanabara, do Curso em Vídeo. [Meu LinkedIn](https://www.linkedin.com/in/marco-caparra-b20b5a333/).
