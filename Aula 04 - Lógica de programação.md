# Aula 04 — Lógica de programação

## 1. Variáveis e operações

Uma variável é um espaço na memória do computador utilizado para armazenar um valor que pode ser consultado ou alterado durante a execução de um algoritmo.

Podemos imaginar uma variável como uma caixa identificada por um nome, que guarda determinada informação.

### Exemplo

```text
idade = 20
nome = "Maria"
estudante = verdadeiro
```

Cada variável armazena um dado que pode ser utilizado em operações, comparações e tomadas de decisão.

### Atribuição de valores

O operador `=` é utilizado para atribuir um valor a uma variável.

```text
x = 1
y = 2
z = x + y

exibir(z)
```

**Resultado:** 3.

Nesse exemplo, os valores armazenados em `x` e `y` são somados, e o resultado é armazenado na variável `z`.

---

## 2. Tipos de dados

Os dados utilizados em um algoritmo podem apresentar diferentes tipos, dependendo da informação que precisam representar.

| Tipo | Descrição | Exemplo |
|---|---|---|
| Texto (String) | Representa informações textuais. | `"Coado"` |
| Inteiro (Integer) | Representa números inteiros. | `90` |
| Decimal (Float) | Representa números com casas decimais. | `90.5` |
| Booleano (Boolean) | Representa um valor lógico. | `True` ou `False` |

### Dados booleanos

O tipo booleano possui apenas dois valores possíveis: verdadeiro ou falso.

É utilizado principalmente em condições, comparações e estruturas de decisão.

---

## 3. Operadores e expressões

Os operadores são símbolos utilizados para realizar operações sobre valores e variáveis.

Eles podem ser divididos em três categorias principais:

- Operadores aritméticos.
- Operadores relacionais.
- Operadores lógicos.

### 3.1. Operadores aritméticos

São utilizados para realizar cálculos matemáticos.

| Operador | Operação | Exemplo | Resultado |
|---|---|---|---|
| `+` | Adição | `5 + 2` | 7 |
| `-` | Subtração | `5 - 2` | 3 |
| `*` | Multiplicação | `5 * 2` | 10 |
| `/` | Divisão | `10 / 2` | 5 |
| `%` | Resto da divisão | `9 % 2` | 1 |

### Operador de resto da divisão

O operador `%`, também conhecido como módulo, permite obter o resto de uma divisão.

Ele é especialmente útil para identificar números pares e ímpares.

**Exemplo:**

```text
4 % 2 = 0
9 % 2 = 1
```

Quando o resto da divisão por 2 é igual a zero, o número é par. Caso contrário, é ímpar.

### Exemplo de operação com variáveis

```text
a = 5
b = 2
c = a - b

exibir(c)
```

**Resultado:** 3.

### 3.2. Operadores relacionais

São utilizados para comparar valores e retornar um resultado booleano: verdadeiro ou falso.

| Operador | Significado | Exemplo | Resultado |
|---|---|---|---|
| `==` | Igual a | `10 == 10` | Verdadeiro |
| `!=` | Diferente de | `10 != 12` | Verdadeiro |
| `>` | Maior que | `20 > 10` | Verdadeiro |
| `<` | Menor que | `16 < 20` | Verdadeiro |
| `>=` | Maior ou igual a | `10 >= 8` | Verdadeiro |
| `<=` | Menor ou igual a | `50 <= 40` | Falso |

Esses operadores são fundamentais para a tomada de decisões e para a definição das condições de repetição de um algoritmo.

### Diferença entre atribuição e comparação

É importante não confundir os operadores `=` e `==`.

- `=` atribui um valor a uma variável.
- `==` compara dois valores.

```text
idade = 16
idade == 18
```

Nesse exemplo, a variável `idade` recebe o valor 16.

Em seguida, o algoritmo verifica se esse valor é igual a 18, retornando falso.

### 3.3. Operadores lógicos

São utilizados para combinar ou modificar condições lógicas.

| Operador | Representação | Função |
|---|---|---|
| E | AND | Todas as condições devem ser verdadeiras. |
| OU | OR | Pelo menos uma condição deve ser verdadeira. |
| NÃO | NOT | Inverte o valor lógico. |

A representação dos operadores pode variar conforme a linguagem de programação.

#### Operador E (AND)

O resultado será verdadeiro somente quando todas as condições forem verdadeiras.

**Exemplo:**

Uma pessoa pode dirigir se tiver pelo menos 18 anos e possuir carteira de habilitação.

```text
idade = 20
tem_carteira = verdadeiro

se idade >= 18 E tem_carteira:
    exibir("Pode dirigir")
```

#### Operador OU (OR)

O resultado será verdadeiro quando pelo menos uma das condições for verdadeira.

**Exemplo:**

Uma pessoa possui direito a desconto se tiver 60 anos ou mais ou se for estudante.

```text
idade = 65
estudante = falso

se idade >= 60 OU estudante:
    exibir("Tem direito a desconto")
senão:
    exibir("Não tem direito a desconto")
```

#### Operador NÃO (NOT)

Inverte o valor lógico de uma condição.

- Verdadeiro torna-se falso.
- Falso torna-se verdadeiro.

```text
usuario_logado = falso

se NÃO usuario_logado:
    exibir("Faça login para continuar")
```

### Tabela-verdade

| A | B | A E B | A OU B |
|---|---|---|---|
| V | V | V | V |
| V | F | F | V |
| F | V | F | V |
| F | F | F | F |

| A | NÃO A |
|---|---|
| V | F |
| F | V |

---

## 4. Processamento de algoritmos

O funcionamento de um algoritmo pode ser compreendido por meio de três etapas fundamentais:

1. **Entrada (Input):** recebimento dos dados.
2. **Processamento:** execução das operações e verificações.
3. **Saída (Output):** apresentação do resultado.

### Exemplo: cálculo de meia-entrada

Imagine um sistema responsável por calcular o valor de um ingresso.

Para este exemplo, consideramos que pessoas menores de 18 anos ou estudantes possuem direito à meia-entrada.

O ingresso custa R$ 40,00.

```text
// Entrada
exibir("Informe sua idade:")
idade = ler()

exibir("Você é estudante?")
estudante = ler()

preco_total = 40

// Processamento
se idade < 18 OU estudante:
    preco = preco_total / 2
    exibir("Meia-entrada aplicada")
senão:
    preco = preco_total

// Saída
exibir("Valor a pagar: ", preco)
```

### Analisando o algoritmo

- **Entrada:** idade, condição de estudante e preço total.
- **Processamento:** verificação das condições e cálculo do preço.
- **Saída:** valor final do ingresso.

### Testar, avaliar e ajustar

Um algoritmo pode apresentar falhas quando alguma condição importante não é considerada.

Por exemplo, se as regras do sistema também concederem desconto para pessoas com 60 anos ou mais, será necessário acrescentar essa condição.

```text
se idade < 18 OU estudante OU idade >= 60:
    preco = preco_total / 2
senão:
    preco = preco_total
```

O desenvolvimento de software envolve um ciclo de testes, avaliação e ajustes para garantir que a solução atenda aos requisitos estabelecidos.

---

## 5. Utilizando funções

Uma função é um bloco de instruções responsável por executar uma tarefa específica dentro de um algoritmo ou programa.

Ela permite dividir um problema maior em partes menores, facilitando a organização, a reutilização e a manutenção do código.

### Estrutura de uma função

Uma função pode apresentar:

- **Nome:** identificação da função.
- **Parâmetros:** dados recebidos para realizar a tarefa.
- **Processamento:** instruções executadas internamente.
- **Retorno:** resultado devolvido ao programa principal.

### Exemplo: conversor de temperatura

Para converter uma temperatura de Celsius para Fahrenheit, utilizamos a fórmula:

Fahrenheit = (Celsius × 9 / 5) + 32

**Algoritmo sem função:**

```text
// Entrada
exibir("Digite a temperatura em Celsius:")
celsius = ler()

// Processamento
fahrenheit = (celsius * 9 / 5) + 32

// Saída
exibir("Temperatura: ", fahrenheit, " °F")
```

### Conversor utilizando uma função

```text
funcao converterCparaF(celsius):
    retornar (celsius * 9 / 5) + 32

// Programa principal
exibir("Digite a temperatura em Celsius:")
c = ler()

f = converterCparaF(c)

exibir("Temperatura: ", f, " °F")
```

Nesse exemplo, a função recebe uma temperatura em Celsius, realiza o cálculo e retorna o valor convertido para Fahrenheit.

O programa principal pode utilizar o resultado sem precisar repetir a fórmula.

### Vantagens das funções

- Reutilização de código.
- Organização das instruções.
- Redução de repetições.
- Facilidade de manutenção.
- Identificação e correção de erros.
- Divisão de problemas complexos em tarefas menores.

---

## 6. Arquitetura de von Neumann

A arquitetura de von Neumann é um modelo de referência que explica como os computadores armazenam instruções e dados e realizam o processamento de informações.

Ela é composta por quatro unidades principais.

### Unidade de entrada

Responsável por receber os dados que serão processados pelo computador.

**Exemplos:**

- Teclado.
- Mouse.
- Dados informados em um formulário.

### Unidade de memória

Responsável por armazenar os dados e as instruções do programa.

Durante a execução de um algoritmo, os valores das variáveis são armazenados na memória para serem utilizados no processamento.

### Unidade central de processamento (UCP ou CPU)

Responsável por executar as instruções e coordenar as operações realizadas pelo computador.

### Unidade de saída

Responsável por apresentar os resultados do processamento.

**Exemplos:**

- Monitor.
- Impressora.
- Tela de um aplicativo.

### Representação simplificada

```text
       Unidade de entrada
               |
               v
       Unidade de memória
               ↕
      Unidade de processamento
               |
               v
        Unidade de saída
```

### Componentes da UCP

#### Unidade lógico-aritmética (ULA)

Responsável pela realização das operações aritméticas e lógicas solicitadas pelas instruções do programa.

Entre suas operações estão:

- Adição.
- Subtração.
- Comparação de valores.
- Operações lógicas.

#### Unidade de controle

Responsável por coordenar a execução das instruções e o funcionamento das demais unidades.

Ela busca instruções na memória e direciona as operações necessárias para que o processamento aconteça.

---

## 7. Aplicação prática: aplicativo de rotas

Um aplicativo de rotas utiliza o ciclo de entrada, processamento e saída para apresentar um caminho entre dois pontos.

### Entrada

- Localização atual.
- Origem.
- Destino.
- Informações sobre o trânsito.

### Processamento

O algoritmo analisa as informações disponíveis e realiza cálculos considerando fatores como:

- Distância.
- Tempo estimado.
- Condições do trânsito.
- Custo do percurso.

### Saída

O aplicativo apresenta a rota na interface do mapa.

Esse exemplo demonstra como operações lógico-aritméticas e regras de negócio trabalham em conjunto para solucionar um problema.

---

## 8. O que é programar?

Programar é criar instruções que o computador possa executar passo a passo para alcançar determinado objetivo.

Durante a execução de um programa, o computador:

1. Recebe os dados de entrada.
2. Armazena informações e instruções na memória.
3. Executa operações lógico-aritméticas.
4. Avalia condições.
5. Apresenta os resultados.

O desenvolvimento de programas envolve a transformação de problemas em instruções organizadas, claras e executáveis.

---

## 9. Aprendizados da aula

Nesta aula, compreendi como as variáveis e os tipos de dados são utilizados para armazenar informações durante a execução de algoritmos.

Também aprendi a utilizar operadores aritméticos, relacionais e lógicos para realizar cálculos, comparar valores e estabelecer condições.

Além disso, a utilização de funções permite organizar os algoritmos em blocos reutilizáveis, enquanto a arquitetura de von Neumann ajuda a compreender como o computador processa as instruções e os dados.

**A lógica de programação é fundamental para transformar problemas em soluções estruturadas e executáveis pelo computador.**
