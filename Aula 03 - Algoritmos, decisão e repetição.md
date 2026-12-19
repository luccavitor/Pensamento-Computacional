# Aula 03 — Algoritmos, decisão e repetição

## 1. Algoritmos na prática

Um algoritmo é uma sequência finita e organizada de instruções utilizadas para resolver um problema ou executar determinada tarefa.

Para construir um algoritmo, é necessário dividir a atividade em etapas menores e estabelecer uma sequência de instruções claras, objetivas e executáveis.

### Exemplo: preparação de café coado

Um tutorial para preparar café precisa apresentar instruções que permitam que qualquer pessoa, mesmo sem experiência, consiga realizar a tarefa.

**Passo a passo:**

1. Pegue um filtro de papel, um suporte e uma garrafa térmica.
2. Posicione o filtro no suporte e o suporte sobre a garrafa.
3. Adicione o pó de café (uma colher por xícara de água).
4. Aqueça a água até quase ferver, quando aparecerem bolhas no fundo da chaleira ou do canecão.
5. Derrame um pouco de água sobre o pó para umedecê-lo.
6. Derrame o restante da água em movimentos circulares.
7. Aguarde a conclusão da filtragem.
8. Sirva o café na garrafa.

Esse exemplo utiliza linguagem natural, ou seja, a linguagem que usamos no cotidiano para comunicar as instruções.

### Outro exemplo: cálculo da média de notas

Imagine um sistema de gestão de alunos que precisa calcular a média aritmética simples das quatro notas de um ano letivo.

**Etapas do algoritmo:**

1. Obter as quatro notas.
2. Somar todas as notas.
3. Dividir o resultado por quatro.
4. Exibir ou armazenar a média calculada no sistema.

**Fórmula:**

Média = (Nota 1 + Nota 2 + Nota 3 + Nota 4) / 4

---

## 2. Pseudocódigo

O pseudocódigo é uma forma de representar algoritmos utilizando uma linguagem próxima da linguagem natural, mas organizada de maneira estruturada e lógica.

Ele permite descrever as instruções de um problema sem depender diretamente da sintaxe de uma linguagem de programação específica.

### Pseudocódigo do café coado

```text
INÍCIO

    // Preparar utensílios
    pegar(filtro de papel, suporte, garrafa)
    colocar(filtro de papel, suporte)
    posicionar(suporte, garrafa)

    // Adicionar pó de café
    quantidade = número de xícaras * colher
    adicionar(pó de café, quantidade, filtro de papel)

    // Aquecer água
    colocar(água, bule)
    aquecer(bule, 90°C)

    // Umedecer o pó de café
    derramar(água, modo, vazão, filtro de papel)

    // Filtragem principal
    derramar(água, modo, vazão, filtro de papel)

    // Finalização
    aguardar(água, filtro de papel)
    servir(café, garrafa)

FIM
```

### Características do pseudocódigo

- **Organização:** divide o algoritmo em blocos de instruções.
- **Clareza:** utiliza instruções que descrevem as ações necessárias.
- **Parâmetros:** permite especificar valores e informações utilizados nas operações.
- **Modularidade:** facilita a alteração de uma parte do algoritmo sem modificar necessariamente as demais.

Uma diferença importante entre a linguagem natural e o pseudocódigo é a precisão das instruções.

Por exemplo, em vez de escrever "aqueça a água até quase ferver", podemos especificar uma temperatura de 90 °C, eliminando uma possível dúvida.

### Sequência de execução

A sequência é a estrutura básica de um algoritmo. As instruções são executadas uma após a outra, seguindo uma ordem definida, sem desvios.

Um programa é um algoritmo escrito em uma linguagem de programação específica, cuja sintaxe permite que o computador interprete e execute as instruções.

---

## 3. Problema dos missionários e canibais

O problema dos missionários e canibais é um exemplo clássico utilizado para trabalhar o raciocínio lógico e a construção de algoritmos.

### Descrição do problema

Três missionários e três canibais estão em uma margem de um rio e precisam atravessar para a margem oposta.

Existem algumas regras:

- O barco transporta no máximo duas pessoas.
- O barco não pode retornar sozinho: alguém precisa conduzi-lo.
- Os canibais não podem ficar em maior número que os missionários em uma margem onde existam missionários.

**Objetivo:** transportar todos para a outra margem sem desrespeitar as regras de segurança.

### Representação dos estados

O problema pode ser organizado por meio de representações que mostram a quantidade de missionários e canibais em cada margem.

O estado inicial é:

```text
(3 missionários, 3 canibais) | (0 missionários, 0 canibais)
```

Após cada travessia, a situação é atualizada até alcançar o resultado desejado.

A solução apresentada na aula utiliza 11 travessias.

Esse exemplo demonstra como uma situação aparentemente complexa pode ser organizada em etapas, permitindo analisar as possibilidades e escolher uma sequência válida de ações.

---

## 4. Tomada de decisão

A tomada de decisão permite que um algoritmo escolha diferentes caminhos de acordo com uma condição.

Uma condição é uma pergunta que pode apresentar dois resultados: verdadeiro ou falso.

### Exemplo: números pares e ímpares

Um número é considerado par quando é divisível por 2 e o resto da divisão inteira é zero.

Caso o resto seja diferente de zero, o número é ímpar.

**Exemplos:**

- 4 ÷ 2 = 2, resto 0. Portanto, é par.
- 9 ÷ 2 = 4, resto 1. Portanto, é ímpar.
- 5 ÷ 2 = 2, resto 1. Portanto, é ímpar.

Na divisão inteira, consideramos o quociente inteiro e o resto da divisão, e não o resultado decimal.

### Condicional

O condicional é uma estrutura utilizada para verificar uma condição e determinar qual caminho o algoritmo deverá seguir.

Exemplo:

```text
SE número for divisível por 2:

    exibir("O número é par")

SENÃO:

    exibir("O número é ímpar")
```

Nesse caso, o algoritmo verifica se o número é divisível por 2.

- Se a condição for verdadeira, informa que o número é par.
- Se a condição for falsa, informa que o número é ímpar.

### Fluxograma

O fluxograma é uma representação gráfica de um algoritmo, utilizando símbolos para demonstrar as etapas e os caminhos de execução.

Alguns símbolos utilizados:

| Símbolo | Representação | Função |
|---|---|---|
| Elipse | Início/Fim | Indica o começo ou encerramento do algoritmo. |
| Paralelogramo | Entrada/Saída | Representa a entrada ou apresentação de dados. |
| Retângulo | Processamento | Representa uma operação ou instrução. |
| Losango | Decisão | Representa uma condição com diferentes caminhos possíveis. |
| Setas | Fluxo | Indicam a direção e a ordem de execução. |

**Exemplo de funcionamento:**

1. Início.
2. Receber um número informado pela pessoa usuária.
3. Verificar se o número é divisível por 2.
4. Se sim, informar que é par.
5. Caso contrário, informar que é ímpar.
6. Finalizar.

---

## 5. Estruturas de repetição

A repetição, também conhecida como laço de repetição ou loop, é uma estrutura que permite executar um conjunto de instruções várias vezes, enquanto determinada condição for atendida.

Ela evita que seja necessário escrever repetidamente as mesmas instruções.

### Exemplo: lista de compras

Imagine uma pessoa realizando compras em um supermercado.

Para cada item da lista, é necessário:

1. Ir até a prateleira.
2. Pegar o produto.
3. Colocar o produto no carrinho.

Em vez de escrever essas instruções individualmente para cada produto, podemos utilizar uma estrutura de repetição.

**Pseudocódigo:**

```text
para cada item em lista_de_compras:

    pegar item na prateleira

    colocar item no carrinho
```

O algoritmo repete as mesmas instruções até que todos os itens da lista sejam colocados no carrinho.

---

## 6. Combinando decisão e repetição

Um algoritmo pode utilizar estruturas condicionais e de repetição ao mesmo tempo.

### Exemplo: jogo de adivinhação

Imagine um jogo no qual o computador gera um número secreto entre 1 e 10 e a pessoa precisa descobrir qual é esse número.

A cada tentativa, o algoritmo verifica o palpite e apresenta uma orientação.

**Regras:**

- Se o palpite for maior que o número secreto, informar que a pessoa deve tentar um número menor.
- Se o palpite for menor que o número secreto, informar que deve tentar um número maior.
- Se acertar, apresentar uma mensagem de vitória e encerrar o jogo.

### Pseudocódigo

```text
gerar número secreto entre 1 e 10

enquanto palpite for diferente do número secreto:

    ler palpite do jogador

    se palpite for maior que número secreto:

        exibir("Tente um número menor")

    senão se palpite for menor que número secreto:

        exibir("Tente um número maior")

exibir("Parabéns! Você acertou!")
```

### Entendendo a execução

Imagine que o número secreto seja 5:

| Palpite | Resultado |
|---|---|
| 7 | Tente um número menor. |
| 3 | Tente um número maior. |
| 5 | Parabéns! Você acertou! |

Nesse exemplo, a estrutura de repetição mantém o jogo funcionando enquanto a pessoa não acerta o número.

Já a estrutura condicional verifica cada tentativa e determina qual mensagem será apresentada.

---

## 7. Diferença entre sequência, decisão e repetição

Essas estruturas são fundamentais para organizar o funcionamento de um algoritmo.

| Estrutura | Funcionamento | Exemplo |
|---|---|---|
| Sequência | Executa instruções em uma ordem definida. | Preparar um café. |
| Decisão | Escolhe um caminho de acordo com uma condição. | Verificar se um número é par ou ímpar. |
| Repetição | Executa instruções várias vezes. | Percorrer uma lista de compras. |

Um algoritmo pode utilizar apenas uma dessas estruturas ou combinar todas elas, dependendo do problema que precisa resolver.

---

## 8. Aprendizados da aula

Nesta aula, foi possível compreender como os algoritmos podem ser construídos e representados de diferentes maneiras.

A linguagem natural permite descrever instruções de forma simples, enquanto o pseudocódigo organiza essas instruções de maneira mais estruturada.

Além disso, as estruturas de sequência, decisão e repetição permitem desenvolver algoritmos capazes de executar tarefas, analisar condições e repetir operações.

Esses conceitos são fundamentais para a lógica de programação, pois representam a base da construção de programas e da resolução de problemas por meio da computação.
