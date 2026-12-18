# Aula 02 — Explorando o pensamento computacional

## 1. Introdução ao pensamento computacional

O pensamento computacional é uma abordagem utilizada para resolver problemas de maneira lógica e organizada. Ele permite transformar uma demanda complexa em partes menores, identificar semelhanças, selecionar as informações relevantes e elaborar instruções para chegar a uma solução.

Essa abordagem é composta por quatro etapas:

1. Decomposição.
2. Reconhecimento de padrões.
3. Abstração.
4. Elaboração de algoritmos.

---

## 2. Decomposição

A decomposição consiste em dividir um problema complexo em partes menores, facilitando sua compreensão, organização e resolução.

Uma demanda geralmente chega de maneira ampla, misturando diferentes necessidades. Ao separá-la em etapas menores, fica mais fácil identificar o que precisa ser desenvolvido e como cada parte será resolvida.

### Exemplo: desenvolvimento de um sistema de login

Uma funcionalidade de login pode ser dividida em diferentes etapas:

1. Quais dados precisam ser coletados?
2. Como verificar os dados informados?
3. O que fazer quando ocorre um erro, como uma senha incorreta?
4. O que acontece depois de um login bem-sucedido?

Dessa maneira, não é necessário resolver todo o problema de uma só vez.

### Aplicação no dia a dia

A decomposição também pode ser utilizada em atividades cotidianas.

**Exemplo: organização de uma faxina**

Em vez de tentar limpar toda a casa de uma vez, é possível dividir a atividade em tarefas menores:

- Limpar o banheiro.
- Organizar o quarto.
- Arrumar os armários.

Essa divisão torna a atividade mais organizada e facilita sua execução.

### Reaproveitamento de soluções

Uma vantagem da decomposição é identificar partes do problema que já possuem soluções disponíveis.

No desenvolvimento de software, bibliotecas e frameworks oferecem funcionalidades e estruturas prontas que podem ser utilizadas ou adaptadas, evitando retrabalho.

---

## 3. Reconhecimento de padrões

O reconhecimento de padrões consiste em identificar semelhanças entre diferentes partes de um problema ou entre problemas atuais e soluções que já existem.

Ao perceber que determinadas situações se repetem, é possível criar soluções reutilizáveis, economizando tempo e aumentando a produtividade.

### Exemplo: atendimento ao cliente

Em uma loja, algumas perguntas dos clientes podem aparecer repetidamente.

Em vez de responder individualmente às mesmas perguntas, é possível identificar os padrões e criar respostas reutilizáveis.

Uma alternativa seria desenvolver um **chatbot de triagem**, capaz de responder automaticamente às dúvidas mais frequentes antes de encaminhar o atendimento para uma pessoa.

### Reconhecimento de padrões no desenvolvimento de software

No desenvolvimento de aplicações, funcionalidades diferentes podem apresentar estruturas e comportamentos semelhantes.

Ao identificar essas semelhanças, é possível reutilizar componentes, estruturas e soluções já existentes.

**Exemplo: criação de um blog**

Um blog pode possuir diferentes seções:

- Artigos.
- Códigos.
- Fórum para visitantes.

Em vez de desenvolver cada componente individualmente, é possível utilizar ferramentas e templates prontos, como o Google Sites, adaptando estruturas existentes às necessidades do projeto.

### Aprendendo com experiências anteriores

O reconhecimento de padrões também permite aproveitar experiências anteriores.

- **Resultados positivos:** ajudam a identificar práticas que podem ser repetidas.
- **Resultados negativos:** mostram caminhos que devem ser evitados.

Dessa forma, experiências anteriores podem contribuir para a construção de novas soluções.

---

## 4. Abstração

A abstração consiste em ocultar a complexidade de uma atividade e expor apenas as informações necessárias para realizá-la.

O objetivo é concentrar a atenção no que realmente importa para resolver determinado problema, deixando de lado detalhes que não interferem na solução.

### Exemplo: mapa do metrô

Um mapa geográfico de uma cidade apresenta diversas informações, como ruas, avenidas, quarteirões e localização dos lugares.

Já um mapa do metrô apresenta apenas as informações necessárias para utilizar o transporte:

- Linhas.
- Estações.
- Direções.
- Pontos de integração.

Os detalhes geográficos são ocultados para facilitar a identificação dos caminhos.

Isso é abstração: apresentar somente o que é necessário para realizar determinada tarefa.

### Abstração no cotidiano

**Exemplo: preparar um café**

Ao preparar um café, não é necessário conhecer todos os processos envolvidos na fabricação do pó ou no funcionamento do aquecimento da água.

A pessoa utiliza os recursos disponíveis e segue os passos necessários para preparar a bebida, sem precisar lidar com todos os detalhes envolvidos.

### Abstração no desenvolvimento de software

A abstração também está presente em diferentes recursos tecnológicos.

**Botão de enviar:**

Um botão possui aparência e comportamento básico já definidos. Entretanto, sua função depende do contexto em que é utilizado.

Por exemplo:
- Enviar informações para um banco de dados.
- Abrir um chamado de atendimento.
- Compartilhar um artigo por e-mail.

**Sistema operacional:**

O sistema operacional abstrai o funcionamento dos componentes físicos do computador e gerencia os recursos de hardware.

Isso permite utilizar diferentes aplicações no mesmo dispositivo sem precisar conhecer diretamente o funcionamento dos circuitos internos.

**Linguagens de programação:**

As linguagens de programação também trabalham com abstrações, permitindo que as pessoas desenvolvedoras se concentrem nas funcionalidades e na lógica da aplicação, sem precisar executar manualmente todas as operações realizadas pelo computador.

**Computação em nuvem:**

A infraestrutura em nuvem permite executar diferentes aplicações e hospedar vários sites utilizando recursos computacionais compartilhados, sem que a pessoa usuária precise lidar diretamente com toda a infraestrutura física.

---

## 5. Elaboração de algoritmos

Depois de decompor o problema, reconhecer padrões e aplicar a abstração, chega o momento de elaborar os algoritmos.

Um **algoritmo é uma sequência finita de instruções** organizada para resolver determinado problema.

Cada parte identificada durante a decomposição pode ser resolvida por meio de um algoritmo específico.

### Estrutura de um algoritmo

Todo algoritmo possui três partes principais:

1. **Começo:** instrução inicial que determina o início da execução.
2. **Meio:** conjunto de instruções que devem ser executadas em uma ordem definida.
3. **Fim:** etapa que representa a conclusão das instruções e a obtenção do resultado.

### Características de um algoritmo

Cada instrução precisa ser:

- **Precisa:** deve apresentar informações específicas, sem ambiguidades.
- **Clara:** precisa ser compreendida facilmente.
- **Executável:** deve apresentar uma ação que possa ser realizada.
- **Ordenada:** deve seguir uma sequência lógica.

### Exemplo: receita de bolo

Uma receita é um exemplo de sequência ordenada de instruções.

Imagine uma receita que apresenta a seguinte orientação:

"Assar o bolo a 200 °C."

Essa instrução pode gerar dúvidas, pois não informa por quanto tempo o bolo deve permanecer no forno.

Uma orientação mais precisa seria:

"Assar o bolo a 200 °C e verificar após 20 minutos."

Assim, as instruções ficam mais claras e permitem alcançar um resultado mais consistente.

A ordem também é importante: inverter as etapas de uma receita pode comprometer o resultado final.

### Algoritmos nas aplicações

Nos softwares, algoritmos são responsáveis por executar as etapas de processamento que implementam as regras de negócio.

Uma ação realizada pela pessoa usuária, como um clique ou uma requisição, pode iniciar a execução de um algoritmo que processa informações e produz determinado resultado.

---

## 6. Aplicando as quatro etapas

As quatro etapas do pensamento computacional podem ser utilizadas em conjunto para solucionar problemas.

### Exemplo: montagem de um móvel

Imagine a montagem de um móvel com diferentes peças e componentes.

**1. Decomposição**

Separar os componentes do móvel, como pés, tampo, rodízios e compartimentos.

**2. Reconhecimento de padrões**

Identificar as peças que possuem formas de montagem semelhantes e podem seguir procedimentos parecidos.

**3. Abstração**

Organizar as ações em etapas maiores, concentrando-se no que é necessário para cada parte da montagem.

**4. Elaboração de algoritmos**

Definir a sequência correta de instruções para realizar a montagem, respeitando a ordem das etapas e dos procedimentos de fixação.

Esse exemplo demonstra como as quatro etapas trabalham juntas para transformar um problema em uma solução organizada.

---

## 7. Aprendizados da aula

O pensamento computacional permite transformar problemas complexos em soluções mais simples e organizadas.

As quatro etapas possuem funções complementares:

| Etapa | Função |
|---|---|
| Decomposição | Dividir o problema em partes menores. |
| Reconhecimento de padrões | Identificar semelhanças e reutilizar soluções. |
| Abstração | Ocultar detalhes desnecessários e manter o essencial. |
| Algoritmos | Organizar instruções para resolver o problema. |

Ao receber uma nova demanda, é importante dividir o problema em partes, identificar o que pode ser reaproveitado, selecionar as informações relevantes e organizar os passos necessários para chegar à solução.

**O pensamento computacional transforma ideias em soluções estruturadas, preparando o caminho para o desenvolvimento de algoritmos e programas.**
