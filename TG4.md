# TG4 - Modelos de interação com aplicação de padrões GRASP

### Diagrama de Sequência
Link para acesso do diagrama: [Drive](https://drive.google.com/file/d/1Fps1mUEU8YTcjxEG0fk2tEK6mgckcQbR/view?usp=sharing ) 

Este Link direcionará para um Drive, a visualização nele estará em uma versão antiga. É necessário abrir o Link e na parte superior central da tela ir em “Abrir com draw.io”. Assim é possível visualizar o arquivo corretamente!

## 📌 Documentação de Padrões GRASP Aplicados

### 1. Creator (Criador)

Aplicamos o padrão **Creator** ao encarregar para `TelaSistema` a responsabilidade de instanciar objetos e iniciar interações com o sistema. Como a `TelaSistema` é o ponto de entrada do usuário e possui as informações necessárias para iniciar o processo, ela é logicamente responsável pela criação das requisições, como o login e o envio de dados do produto.

**⚙️ Aplicação prática:**  
A `TelaSistema` cria a requisição de login e também os objetos que carregam os dados dos produtos a serem registrados no sistema, conforme observado nas interações 2 e 5.

---

### 2. Controller (Controlador)

O padrão **Controller** é utilizado ao atribuir à `TelaSistema` a responsabilidade de gerenciar as interações entre o ator (Funcionário) e o sistema. Esse componente atua como um controlador de interface, coordenando as ações sem realizar a lógica de negócios diretamente.

**⚙️ Aplicação prática:**  
A `TelaSistema` controla o fluxo dos casos de uso **“Registrar produto no estoque”** e **“Conferência de estoque”**, repassando as informações necessárias ao sistema central para que a lógica seja processada adequadamente.

---

### 3. Information Expert (Especialista da Informação)

Seguimos o princípio do **Information Expert** ao atribuir responsabilidades de verificação e atualização dos dados à entidade que possui as informações necessárias para realizá-las: o `Sistema`.

**⚙️ Aplicação prática:**  
O `Sistema` realiza:
- Verificação de autenticação e permissões (passo 3)
- Atualização do estoque em tempo real (passo 7)
- Geração de relatórios estatísticos (passos 8 e 9)

---

### 4. High Cohesion (Alta Coesão)

Optamos por **Alta Coesão** ao manter cada classe focada em uma única responsabilidade principal, promovendo manutenibilidade e clareza no sistema.

**⚙️ Aplicação prática:**  
- `TelaSistema`: responsável apenas pela interação com o usuário.  
- `Sistema`: centraliza a lógica de negócio.

Dessa forma, evitamos sobrecarga de responsabilidades em uma única classe.

---

### 5. Low Coupling (Baixo Acoplamento)

Adotamos o princípio de **Baixo Acoplamento** ao garantir que a `TelaSistema` não conhece a implementação interna do `Sistema`, apenas interage com ele via mensagens e dados.

**⚙️ Aplicação prática:**  
A `TelaSistema` envia dados (ex: produto) para o `Sistema`, sem realizar diretamente a lógica de atualização ou geração de relatórios. Isso permite mudanças internas independentes entre classes.

---

### 6. Polymorphism (Polimorfismo)

Embora o diagrama atual não detalhe diferentes tipos de usuários, planejamos o uso do **Polimorfismo** para variações futuras nos perfis de usuário (gerentes, operadores, fornecedores), com comportamentos distintos mas interfaces comuns.

**⚙️ Aplicação futura:**  
Métodos como `registrarProduto()` ou `consultarRelatorios()` podem ser implementados em subclasses específicas para cada tipo de usuário, respeitando o **Princípio de Substituição de Liskov**.

---

### 7. Indirection (Indireção)

Utilizamos o padrão **Indirection** ao fazer com que a `TelaSistema` atue como intermediária entre o `Funcionário` e o `Sistema`, desacoplando o ator do sistema principal.

**⚙️ Aplicação prática:**  
O `Funcionário` nunca interage diretamente com o `Sistema`. Isso facilita testes, manutenção e escalabilidade, promovendo um design mais modular.

---

### 8. Pure Fabrication (Fabricação Pura)

Planejamos utilizar o padrão **Pure Fabrication** para classes auxiliares que não representam entidades do domínio, mas contribuem tecnicamente para modularidade.

**⚙️ Aplicação futura:**  
- `RelatorioEstoqueServico`
- `ValidadorLogin`

Essas classes podem ser criadas exclusivamente para melhorar a organização e reutilização do código, sem pertencer diretamente ao modelo de domínio.

---

## ✅ Conclusão

Nosso sistema de controle de estoque foi projetado com base em princípios sólidos de **GRASP**, promovendo:

- Coesão  
- Baixo acoplamento  
- Clareza nas responsabilidades  
- Escalabilidade  
- Facilidade de manutenção

A interação clara entre ator, interface (`TelaSistema`) e sistema central (`Sistema`), conforme representada no **Diagrama de Sequência**, é resultado direto da aplicação consciente desses padrões de design.

---

### Visualização do Diagrama


Colocamos uma print do diagrama aqui apenas para apresentar uma ideia de como ele se apresenta no momento, para mais detalhes vá no começo do Wiki e entre no link do Drive e siga as instruções!


![image](https://github.com/user-attachments/assets/4bd6ca57-38ee-4016-873c-380b1baf3746)

