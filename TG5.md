# TG5 - Modularização - Diagrama de componentes

## Diagrama de Componente
Link para acesso do diagrama: [Drive](https://drive.google.com/file/d/1GgmrbkgXdgFJ2ElX_3SvQnkxGoBQILFP/view?usp=sharing) 

Este Link direcionará para um Drive, a visualização nele estará em uma versão antiga. É necessário abrir o Link e na parte superior central da tela ir em “Abrir com draw.io”. Assim é possível visualizar o arquivo corretamente!

# Visão de Alto Nível do Sistema

## 🎯 Objetivo Geral

O sistema desenvolvido é um **gerenciador de estoque em tempo real**. Ele permite que os funcionários:

- Façam login
- Passem por validação de permissões
- Registrem entradas de produtos
- Atualizem os dados do estoque
- Gerem relatórios automáticos para os gestores

O foco principal é garantir que todas as operações ocorram com **agilidade**, **segurança** e **precisão**.

---

## Descrição dos Componentes e Relações

### InterfaceLogin
Primeiro ponto de interação do usuário com o sistema. Conectada ao **FormadorDeDados**.

### FormadorDeDados
Estrutura e valida os dados inseridos. Envia as informações para o **ValidadorLogin**.

### ValidadorLogin
Valida as credenciais fornecidas. Quando válidas, aciona o **VerificadorPermissoes**.

### VerificadorPermissoes
Verifica se o usuário tem as permissões necessárias. Em caso positivo, libera acesso à **InterfaceFuncionario**.

### InterfaceFuncionario
Interface principal para o funcionário. Permite:

- Gerenciar produtos via **AcessadorDeDados** e **GerenciadorProduto**
- Emitir relatórios via **AtualizadorDeDados**

### AcessadorDeDados
Atua como intermediário entre a interface e o **GerenciadorProduto**.

### GerenciadorProduto
Controla entrada e saída de produtos. Conecta-se ao **ControladorEstoque**.

### ControladorEstoque
Atualiza e consulta dados de estoque em **tempo real**.

### AtualizadorDeDados
Recebe comandos da **InterfaceFuncionario** e envia para o **GeradorRelatorio**.

### GeradorRelatorio
Gera relatórios automáticos e pode retornar estatísticas ao **ControladorEstoque**.

---

## 🧾 Justificativa das Conexões

As conexões entre os componentes seguem um **fluxo lógico**:

1. Login e validação
2. Verificação de permissões
3. Controle e movimentação de estoque
4. Emissão de relatórios

Cada componente tem **responsabilidade única** e clara, promovendo:

- 🔧 Manutenção facilitada
- 📐 Modularidade
- 🚀 Escalabilidade futura

---

## 🗺️ Visão de Alto Nível – Diagrama de Componentes

O sistema é modular e organizado em agrupamentos funcionais:

### Interfaces com o Usuário
- **InterfaceLogin**
- **InterfaceFuncionario**

### Autenticação e Permissões
- **FormadorDeDados**
- **ValidadorLogin**
- **VerificadorPermissoes**

### Gestão de Produtos e Estoque
- **AcessadorDeDados**
- **GerenciadorProduto**
- **ControladorEstoque**

### Relatórios e Atualizações
- **AtualizadorDeDados**
- **GeradorRelatorio**

---

## 🔗 Motivo das Conexões

Cada ligação foi definida com base no caso de uso **“Gerência de Estoque em Tempo Real”**. A arquitetura segue os princípios de:

- Responsabilidade única
- Modularidade
- Clareza estrutural
- Facilidade de manutenção


---


