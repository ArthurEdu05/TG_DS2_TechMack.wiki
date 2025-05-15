

# TG4 - Modelos de interação com aplicação de padrões GRASP

### Diagrama de Sequência
Link para acesso do diagrama: [Drive](https://drive.google.com/file/d/16wgG8RvR6NpZODDWC7gk1q3DJB6-f3Yf/view?usp=sharing) 

Este Link direcionará para um Drive, a visualização nele estará em uma versão antiga. É necessário abrir o Link e na parte superior central da tela ir em “Abrir com draw.io”. Assim é possível visualizar o arquivo corretamente!

# 📋 Sistema de Gerenciamento de Estoque com GRASP

## 📌 Visão Geral
Este sistema foi projetado para permitir que funcionários de estoque realizem login, registrem produtos, atualizem o estoque em tempo real e gerem relatórios estatísticos automaticamente. A arquitetura foi construída com base nos princípios GRASP (General Responsibility Assignment Software Patterns) para garantir organização, flexibilidade, escalabilidade e manutenibilidade.

---

## 🧩 Princípios GRASP Aplicados

### 1. 🧱 Creator
O padrão **Creator** foi aplicado ao atribuir à **TelaSistema** a responsabilidade de iniciar requisições e repassar informações.

**Motivo:** **TelaSistema** é o ponto inicial da interação com o ator **Funcionário**.

**Exemplo no diagrama:**

- FazerLogin()
- registrarProduto(produto)

---

### 2. 🎮 Controller
O padrão **Controller** é utilizado ao delegar à **TelaSistema** o controle das interações com o sistema, atuando como intermediária entre o ator e a lógica de negócios.

**Função:** Coordena o fluxo de cada caso de uso.

**Exemplo no diagrama:**

- Recebe os dados de login e produtos.
- Encaminha requisições para **Sistema**.

---

### 3. 📊 Information Expert
O **Sistema** centraliza as decisões e lógicas, pois detém as informações necessárias para processá-las.

**Exemplo no diagrama:**

- verificarPermissao()
- registrarProduto(produto)
- gerarRelatorio()

---

### 4. ⚙️ Alta Coesão
Cada classe tem uma única responsabilidade, evitando sobrecarga e facilitando a manutenção.

| **Classe** | **Responsabilidade Principal** |
|------------|-------------------------------|
| TelaSistema | Interface e controle de requisições |
| Sistema | Processamento da lógica de negócio |
| Estoque | Manipulação e armazenamento de produtos |
| DAO | Comunicação com banco de dados |
| AutenticacaoService | Autenticação e verificação técnica |

---

### 5. 🔗 Baixo Acoplamento
As classes não conhecem a estrutura interna umas das outras, interagindo apenas por mensagens.

- **TelaSistema** envia comandos para **Sistema** sem conhecer sua implementação.
- **Sistema** acessa **AutenticacaoService** e **DAO** de forma desacoplada.

---

### 6. 🧬 Polimorfismo (Planejado)
O sistema está preparado para suportar tipos diferentes de usuários (ex: gerentes, fornecedores) com comportamentos distintos, utilizando o mesmo contrato/interface.

**Aplicação futura:**

- Métodos como **registrarProduto()** e **consultarRelatorio()** poderão ser implementados em subclasses especializadas.

---

### 7. 🧭 Indireção
A **TelaSistema** atua como intermediária, desacoplando o ator do sistema central.

**Benefício:** Permite escalabilidade e modularidade.

---

### 8. 🛠 Pure Fabrication
Usamos classes como **AutenticacaoService** e **DAO** que não representam entidades do domínio, mas são fundamentais para modularidade técnica.

- **AutenticacaoService:** processa login.
- **DAO:** acessa banco de dados.

**Planejado:** **RelatorioEstoqueServico**, **ValidadorLogin**.

---

## 🔄 Detalhes Técnicos: Loop de Atualização com Get/Set
Mesmo sem a presença explícita do objeto **Produto**, o sistema simula os acessos usando **get** e **set** diretamente dentro do loop de atualização de estoque.



// Loop: enquanto houver produtos para atualizar

→ getQuantidade()   // sistema lê a quantidade do produto

→ setQuantidade()   // estoque recebe o valor atualizado

---

## 🧪 Relatórios e Persistência
- O **Sistema** chama **coletarDados()** para preparar os dados do relatório.
- O **DAO** executa **consultarBanco()** para buscar as informações necessárias.
- A exibição é feita em **14. exibirRelatorio()**.




