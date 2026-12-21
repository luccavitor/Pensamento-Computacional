# Aula 05 — Mundo da programação

## 1. Linguagens de programação

A programação consiste em traduzir algoritmos para uma linguagem que o computador consiga compreender e executar.

Um programa é um conjunto ordenado de instruções que determina quais operações o hardware deverá realizar. Um mesmo programa pode reunir diversos algoritmos.

### O que é uma linguagem de programação?

É um conjunto de símbolos, palavras-chave e regras de sintaxe utilizado para construir algoritmos.

Cada linguagem possui suas próprias regras de escrita.

Exemplos de linguagens de programação:

- Python;
- C++;
- C#;
- Java;
- JavaScript;
- PHP;
- Go.

### Componentes de um software

- **Front-end:** responsável pela interface e pela interação com a pessoa usuária.
- **Back-end:** responsável pelas regras de negócio e pelo processamento dos dados.
- **Banco de dados:** responsável pelo armazenamento das informações.

HTML e CSS são utilizados na estruturação e estilização de páginas, não sendo classificados como linguagens de programação de propósito geral.

### Arquitetura de von Neumann

Durante a execução de um programa, diferentes componentes do computador trabalham em conjunto:

- **UCP:** unidade central de processamento, também conhecida como processador.
- **Unidade de controle:** busca e decodifica as instruções.
- **ULA:** realiza operações lógicas e aritméticas.
- **Memória RAM:** armazena temporariamente as instruções e variáveis dos programas em execução.
- **HD e SSD:** armazenam permanentemente programas e arquivos.

O SSD possui um tempo de acesso aos dados menor que o HD.

## 2. Compilação e interpretação

### Linguagem de máquina

O computador processa informações por meio de código binário, representado por sequências de 0 e 1.

Os circuitos eletrônicos trabalham com estados elétricos que são interpretados como bits.

### Linguagens de baixo nível

São linguagens mais próximas do hardware e da linguagem de máquina.

Exemplo:

- Assembly.

São utilizadas em situações que exigem maior controle sobre os recursos do hardware.

### Linguagens de alto nível

São linguagens mais próximas da linguagem humana, facilitando a escrita e a compreensão do código.

Exemplos:

- Python;
- Java;
- C#;
- Go.

### Compilador

O compilador traduz o código-fonte antes de sua execução, podendo gerar código de máquina.

Exemplos de linguagens normalmente compiladas:

- C;
- C++.

### Interpretador

O interpretador realiza a execução do programa durante o processamento das instruções.

Exemplo:

- Python.

### Bytecode

É uma representação intermediária do código-fonte, utilizada por algumas linguagens durante a execução.

- Java utiliza bytecode e a máquina virtual JVM.
- C# utiliza a linguagem intermediária CIL e o ambiente .NET.
- Python utiliza bytecode executado por uma máquina virtual em sua implementação padrão.

### Compilação x interpretação

| Compilação | Interpretação |
|---|---|
| Tradução antes da execução | Processamento durante a execução |
| Pode proporcionar maior velocidade de execução | Facilita testes e depuração |
| Exemplo: C++ | Exemplo: Python |

Na prática, algumas linguagens combinam os dois processos.

## 3. Utilizando o terminal e o VS Code

### Visual Studio Code

O VS Code é um editor de código que permite trabalhar com diversas linguagens de programação por meio de extensões.

Algumas de suas funcionalidades:

- Edição de código;
- Gerenciamento de arquivos e pastas;
- Depuração de programas;
- Instalação de extensões;
- Integração com Git;
- Terminal integrado.

### Ambientes de desenvolvimento

Uma IDE (Integrated Development Environment) é um ambiente integrado de desenvolvimento.

Alguns exemplos apresentados:

- Visual Studio Code;
- IntelliJ IDEA;
- PyCharm;
- Apache NetBeans;
- Eclipse;
- Visual Studio.

O VS Code é um editor de código que pode funcionar como uma IDE por meio de extensões.

### Terminal

O terminal é uma interface de linha de comando que permite interagir com o sistema operacional por meio de comandos.

No VS Code, podemos acessá-lo por:

`Terminal → New Terminal`

### Shell

A palavra *shell* significa concha.

O shell é uma camada de interação entre a pessoa usuária e o sistema operacional, responsável por interpretar os comandos digitados.

Alguns exemplos de shells:

- PowerShell;
- CMD;
- Bash;
- Zsh.

### Linguagem do shell

Cada shell possui sua própria linguagem e seus próprios comandos.

Por exemplo, escrever um pseudocódigo no terminal não significa que ele será executado corretamente.

```text
exibir "Hello World!"
```

O comando `exibir` não é reconhecido pelo PowerShell.

### Primeiro comando no terminal

Para exibir uma mensagem no terminal, podemos utilizar:

```powershell
echo "Hello World!"
```

**Saída:**

```text
Hello World!
```

No PowerShell, `echo` é um apelido (alias) para o comando `Write-Output`.

### Aplicações do terminal

O terminal também pode ser utilizado para automatizar tarefas, como:

- Organizar pastas;
- Movimentar arquivos;
- Executar programas;
- Automatizar tarefas repetitivas;
- Gerenciar aplicações em servidores.

## 4. Desenvolvendo um programa

### Entendimento da demanda

Antes de começar a programar, é necessário compreender o problema que deverá ser resolvido.

O desenvolvimento envolve:

1. Compreender a demanda;
2. Identificar as regras de negócio;
3. Definir os requisitos;
4. Modelar a solução;
5. Escolher a linguagem de programação;
6. Implementar o código;
7. Testar e aprimorar a solução.

### Regras de negócio

São as condições e regras que determinam o funcionamento de um sistema.

**Exemplo:**

Um sistema de venda de ingressos oferece 50% de desconto para pessoas que atendam a pelo menos uma das seguintes condições:

- Possuem menos de 18 anos;
- Possuem 60 anos ou mais;
- São estudantes.

Nesse caso, podemos utilizar o operador lógico OU.

### Modelagem da solução

Antes de implementar o código, podemos representar a solução utilizando:

- Linguagem natural;
- Pseudocódigo;
- Fluxogramas.

A modelagem ajuda a organizar o raciocínio e construir soluções eficazes e eficientes.

### Lógica de programação

A lógica de programação envolve os seguintes elementos:

- Sequências de instruções;
- Variáveis;
- Funções;
- Condicionais;
- Laços de repetição;
- Operadores aritméticos;
- Operadores relacionais;
- Operadores lógicos.

Um programa é a combinação de lógica e linguagem de programação.

A lógica define a solução do problema, enquanto a linguagem permite expressá-la por meio de uma sintaxe específica.

## 5. Ciclos de desenvolvimento

O desenvolvimento de software é um processo iterativo, ou seja, acontece por meio de ciclos de construção e aprimoramento.

Esses ciclos envolvem:

- Construir;
- Testar;
- Refatorar;
- Aprimorar;
- Receber feedback.

### Debugging

É o processo de identificar e corrigir erros no código.

Os erros são naturais durante o desenvolvimento e fazem parte do aprendizado em programação.

Além de funcionar corretamente, um programa deve apresentar:

- Bom desempenho;
- Eficiência;
- Segurança;
- Qualidade de código.

## 6. Git e GitHub

### Git

É um sistema de controle de versão que permite registrar o histórico de alterações realizadas em um projeto.

### GitHub

É uma plataforma online que permite hospedar repositórios Git, compartilhar códigos e colaborar com outras pessoas.

### Diferença entre Git e GitHub

| Git | GitHub |
|---|---|
| Sistema de controle de versão | Plataforma de hospedagem de repositórios |
| Registra alterações no código | Permite compartilhar projetos |
| Pode ser utilizado localmente | Permite colaboração online |

## 7. Conhecimentos adquiridos

Nesta aula, aprendi sobre:

- Linguagens de programação;
- Funcionamento de compiladores e interpretadores;
- Linguagens de alto e baixo nível;
- Funcionamento do terminal e do shell;
- Utilização do VS Code;
- Desenvolvimento e modelagem de programas;
- Depuração de código;
- Controle de versão com Git e GitHub.

## 8. Conclusão

A aula apresentou os principais conceitos relacionados ao mundo da programação, desde a tradução de algoritmos em código até os processos de desenvolvimento de software.

Também reforçou a importância de compreender o problema antes de programar, utilizar ferramentas adequadas e aprimorar continuamente as soluções desenvolvidas.
