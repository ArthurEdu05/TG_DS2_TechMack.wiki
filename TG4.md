# TG4 - Modelos de interação com aplicação de padrões GRASP

## Diagrama de Sequência
Link para acesso do diagrama: [Drive](https://drive.google.com/file/d/16wgG8RvR6NpZODDWC7gk1q3DJB6-f3Yf/view?usp=sharing) 

Este Link direcionará para um Drive, a visualização nele estará em uma versão antiga. É necessário abrir o Link e na parte superior central da tela ir em “Abrir com draw.io”. Assim é possível visualizar o arquivo corretamente!

## Aplicando padrões GRASP definiendo responsabilidades aos objetos.

Este sistema foi projetado para permitir que funcionários de estoque realizem login, registrem produtos, atualizem o estoque em tempo real e gerem relatórios estatísticos automaticamente. A arquitetura foi construída com base nos princípios GRASP (General Responsibility Assignment Software Patterns) para garantir organização, flexibilidade, escalabilidade e manutenibilidade.

GRASP define 9 princípios básicos de projeto orientado a objetos ou blocos construtivos de projeto.

| Nº | Padrão GRASP               | Aplicação no Sistema                                                                                                     |
|----|----------------------------|---------------------------------------------------------------------------------------------------------------------------|
| 1  | Criador                    | O padrão foi aplicado implicitamente em objetos como `:Service` e `:Produto`, que criam estruturas auxiliares (como listas ou objetos de resposta) por serem os que mais usam esses dados. Isso garante coesão e autonomia. |
| 2  | Especialista na Informação| `:Produto` é responsável por fornecer seus próprios dados (como listas ou atributos), e `:Service` contém as regras de negócio. Ambos têm o conhecimento necessário para executar suas funções. |
| 3  | Acoplamento Baixo          | Cada camada se comunica apenas com as camadas adjacentes. A interface (`:telaSistema`) fala apenas com o `:Controller`, que interage com `:Service`, que por sua vez acessa `:DAO`. Isso evita dependências diretas e facilita manutenção. |
| 4  | Controlador                | O objeto `:Controller` centraliza o fluxo do caso de uso: recebe comandos da UI, delega ao serviço e ao domínio, organiza as interações. Atua como um mediador entre interface e lógica de negócio. |
| 5  | Coesão Alta                | As classes possuem responsabilidades bem definidas: `:Service` lida com regras de negócio, `:DAO` com persistência, `:registrarLogConfirmacao` com logs. Nenhuma classe mistura funções, o que facilita manutenção. |
| 6  | Polimorfismo               | Embora não esteja explicitamente representado no diagrama de sequência, o uso de polimorfismo seria planejado para evolução futura do sistema. |
| 7  | Fabricação                 | `:DAO` e `:registrarLogConfirmacao` são classes criadas artificialmente para isolar responsabilidades técnicas que não pertencem ao domínio. Isso reduz acoplamento e melhora a coesão do domínio principal. |
| 8  | Indireção                  | O `:Controller` serve como intermediário entre a interface e as camadas internas, desacoplando a UI da lógica de negócio. Isso evita que a interface precise conhecer detalhes internos do domínio. |
| 9  | Variações Protegidas       | A arquitetura em camadas protege o sistema de mudanças. Por exemplo, se o DAO mudar, isso não afeta a interface. Isso segue o princípio de encapsular o que varia, permitindo evoluções com impacto mínimo. |





---

## Descrevendo os padrões foram aplicados com o motivo de na utilização do sistema de estoque em tempo real

## 🎯 Criador

**Conceito:**  
Segundo o padrão Creator, a responsabilidade de criar uma instância de uma classe deve ser atribuída à classe que:

- Agrega ou compõe a instância;  
- Usa intensivamente a instância criada;  
- Tem os dados necessários para inicializá-la.

**Aplicação no diagrama:**  
Esse padrão foi aplicado implicitamente a objetos como `:Service` e `:Produto`, que são responsáveis por criar estruturas auxiliares internas, como listas de dados ou objetos de resposta. Como essas classes utilizam fortemente esses dados, elas são naturalmente responsáveis por criá-los, promovendo assim maior coesão e baixo acoplamento.

**Motivo:** 
Facilita a manutenção e reduz o acoplamento, pois quem usa o objeto é quem o cria.


---

## 🎯 Especialista na Informação

**Conceito:**  
O Information Expert atribui responsabilidade àquela classe que tem as informações necessárias para realizar a tarefa. Isso contribui para alta coesão e encapsulamento das responsabilidades.

**Aplicação no diagrama:**  
Os objetos `:Produto` e `:Service` foram escolhidos como experts porque possuem o conhecimento necessário para realizar as tarefas específicas.

- `:Produto` conhece seus próprios dados e, por isso, fornece a lista de informações sobre o produto.  
- `:Service` contém as regras de negócio, como verificar permissões e atualizar registros no estoque.

---


## 🎯 Acoplamento Baixo

**Conceito:**  
Low Coupling (baixo acoplamento) busca minimizar as dependências entre as classes, de modo que mudanças em uma classe afetem o mínimo possível as outras.

**Aplicação no diagrama:**  
Todos os objetos do sistema seguem essa diretriz:

- A interface (`:telaSistema`) se comunica apenas com o `:Controller`  
- O `:Controller` delega para `:Service`, que por sua vez se conecta com `:DAO`  

Essa arquitetura evita acoplamentos diretos entre camadas e permite que cada uma evolua independentemente.

---
## 🎯 Controlador 

**Conceito:**  
O padrão Controller define que deve haver um objeto responsável por lidar com os eventos do sistema, especialmente aqueles oriundos da interface do usuário. Ele atua como coordenador do caso de uso, recebendo as entradas e organizando o fluxo de controle.

**Aplicação no diagrama:**  
O objeto `:Controller` foi utilizado para centralizar a coordenação do fluxo do caso de uso. Ele recebe as entradas da interface (`:telaSistema`) e delegar tarefas aos objetos de negócio (`:Service`, `:Produto`, `:DAO`), promovendo assim a separação de preocupações e facilitando o reaproveitamento e a manutenção da lógica do sistema.

**Motivo:**
Centralizar o controle do caso de uso, separando a interface da lógica de negócio.

---

## 🎯 Coesão Alta

**Conceito:**  
Cohesion refere-se ao grau em que os elementos de uma classe estão relacionados. High Cohesion significa que uma classe tem responsabilidades focadas e bem definidas.

**Aplicação no diagrama:**  

- `:Service` concentra as regras de negócio, sem misturar lógica de interface ou persistência.  
- `:DAO` é focado unicamente em persistência de dados.  
- `:registrarLogConfirmacao` é responsável apenas por log.  

Essas responsabilidades claras aumentam a manutenibilidade e o entendimento do sistema.


**Motivo:** 
Manter cada classe focada em uma única responsabilidade melhora a organização e a clareza do sistema.

---

## 🎯 Fabricação 

**Conceito:**  
Quando uma responsabilidade não pertence naturalmente a nenhuma classe do domínio, pode-se criar uma classe artificial (fabricada) apenas para manter coesão e baixo acoplamento. Isso é Pure Fabrication.

**Aplicação no diagrama:**  

- `:DAO` é uma classe de acesso a dados que não faz parte do domínio, mas é necessária para manter o domínio limpo.  
- `:registrarLogConfirmacao` também é uma classe fabricada para manter separada a responsabilidade de registrar logs.  

Ambas foram criadas para organizar melhor o sistema e aplicar boas práticas de arquitetura.

**Motivo:** 
Permite organizar funcionalidades auxiliares (como persistência e logging) sem poluir as classes do domínio principal.

---

## 🎯 Indireção

**Conceito:**  
Indirection introduz um intermediário entre componentes para desacoplar e permitir que os componentes evoluam de forma independente.

**Aplicação no diagrama:**  
O objeto `:Controller` atua como intermediário entre a interface do usuário (`:telaSistema`) e os objetos de negócio. Isso impede que a UI se acople diretamente à lógica, o que facilita mudanças futuras e separa responsabilidades com clareza.


**Motivo:** 

Evita acoplamento direto entre UI e regras de negócio, promovendo flexibilidade e manutenção desacoplada.

---

**A utilização dos padrões GRASP no sistema foi essencial para alcançar uma estrutura de código organizada, flexível e escalável. Cada objeto desempenha funções compatíveis com seu papel, garantindo clareza e facilidade de evolução da aplicação no sistema de estoque em tempo real.**