#  Arquitetura do Sistema para a construção de um produto de software – Projeto Estoque em tempo real

## Diagrama de Componente
Link para acesso do diagrama: [Drive](https://drive.google.com/file/d/1WspMKL5PL8Fyx0Qqf2p-E5SQVCZ8c-ig/view?usp=sharing)

Este Link direcionará para um Drive, a visualização nele estará em uma versão antiga. É necessário abrir o Link e na parte superior central da tela ir em “Abrir com draw.io”. Assim é possível visualizar o arquivo corretamente!

## 🎯 Arquitetura Utilizada

Este projeto adota a **Arquitetura em Camadas (Layered Architecture)**. Essa arquitetura organiza o sistema em níveis de responsabilidade distintos, facilitando a manutenção, escalabilidade e clareza do código.

As camadas do sistema são:

- **Apresentação**  
- **Aplicação (Controladores)**  
- **Negócio (Modelos de Domínio)**  
- **Persistência (Acesso a Dados)**

---

## 🎯 Objetivo do Diagrama

O **Diagrama de Pacotes** representa visualmente os principais módulos (ou pacotes) do sistema e a relação entre eles, respeitando a separação entre as camadas.

---

## 🎯 Descrição das Camadas

### 🔹 1. Apresentação

Contém as interfaces gráficas utilizadas pelo usuário final para interagir com o sistema.

- `UITelaProdutos`: Visualização e gerenciamento de produtos.
- `UITelaVenda`: Registro e visualização de vendas.
- `UITelaReposicao`: Reposição de itens no estoque.

---

### 🔹 2. Aplicação

Controla o fluxo entre a interface e a lógica de negócio. Recebe ações da camada de apresentação e executa regras usando os modelos.

- `ControladorProduto`: Gerencia operações relacionadas a produtos.
- `ControladorDeVenda`: Controla as vendas realizadas.
- `ControladorDeReposicao`: Controla ações de reposição no estoque.

---

### 🔹 3. Negócio

Camada central de domínio, onde estão os objetos e regras de negócio.

- `Produto`: Representa um item de estoque.
- `Venda`: Representa uma venda realizada.
- `Estoque`: Representa o controle de quantidades.
- `Reposicao`: Representa a reposição de produtos no estoque.

---

### 🔹 4. Persistência

Responsável pela leitura e gravação dos dados em banco.

- `ProdutoDAO`: Acesso e manipulação de dados de produtos.
- `VendaDAO`: Gerencia persistência das vendas.
- `EstoqueDAO`: Persiste o estado do estoque.
- `ReposicaoDAO`: Persiste dados das reposições.

---


## 🎯 Justificativa da Arquitetura

A arquitetura em camadas foi escolhida por:

- Permitir **separação clara de responsabilidades**
- Ser **fácil de manter, testar e evoluir**
- Permitir **reutilização** de classes de negócio
- Facilitar a **integração futura com APIs ou bancos de dados diferentes**

É uma abordagem clássica e robusta para sistemas como este, que envolvem CRUD e fluxo entre interface, lógica e persistência (MVC).

