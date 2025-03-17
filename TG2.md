# TG2 - Modelagem de negócio e prototipação Modelo de Domínio

## 1. Padrões de Análise Utilizados

O modelo segue princípios da análise orientada a objetos, definindo classes que representam conceitos do domínio:

- **Cliente**
- **Compra**
- **Atendimento**
- **Fatura**
- **Estoque**
- **Catálogo de Produtos**
- **Fornecedor**
- **Linha de Item**
- **Item**
- **Descrição do Produto**

Aplicamos os seguintes padrões:

- **Coesão**: As classes conceituais são baseadas em objetos do mundo real, garantindo que cada uma tenha uma única responsabilidade bem definida.
- **Agregação e Composição**: Por exemplo, a relação entre **Fatura** e **LinhaItem** sugere que uma fatura contém múltiplos itens comprados, refletindo um relacionamento de agregação.

## 2. Base na Modelagem de Casos de Uso

O diagrama foi construído a partir de casos de uso típicos para um ERP, como:

- **Registrar uma Compra**
- **Gerenciar Estoque**
- **Emitir Fatura**
- **Gerenciar Fornecedores**
- **Solicitar Atendimento**

Aspectos importantes:

- A entidade **Cliente** interage diretamente com **Compra** e **Atendimento**, refletindo os fluxos de interação do usuário no mundo real.
- A classe **Atendimento** foi incluída para representar casos de suporte ou solicitações feitas por clientes durante a compra.

## 3. Modificações e Decisões de Modelagem

- **Diferenciação entre Item e DescriçãoProduto**: Em vez de tratar um produto como um único objeto, o modelo diferencia entre uma instância específica (**Item**) e suas características gerais (**DescriçãoProduto**). Isso permite controle sobre número de série e rastreabilidade, reduzindo o hiato representacional.
- **Uso de LinhaItem**: Cada linha de um pedido ou fatura registra detalhes sobre os produtos vendidos e suas quantidades.
- **Relacionamentos bem definidos**: Por exemplo, **Fornecedor** fornece **Itens**, que são registrados em **LinhaItem** e posteriormente atualizam **Estoque**.

## 4. Conclusão

A modelagem de domínio seguiu uma abordagem bem estruturada, utilizando padrões conhecidos de análise orientada a objetos e refletindo os principais casos de uso do mundo real. Algumas decisões, como a separação entre **Item** e **DescriçãoProduto**, demonstram uma preocupação com escalabilidade e rastreabilidade, garantindo uma atualização eficiente do estoque em tempo real.


# Prototipação

## Telas

### Home
Página principal do sistema, onde pode-se encontrar a maioria das funcionalidades e navegar.

#### Funcionalidades Home:

1. Ao clicar em **“Gestão de Estoque”** você será redirecionado para a página de estoque;
2. Ao clicar em **“CRM - Gestão de Clientes”** você será redirecionado para a página de CRM;
3. Ao clicar em **“Processamento de Pedidos”** você será redirecionado para a página de pedidos;
4. Ao clicar em **“Relatórios e Análises”** você será redirecionado para a página de relatórios.

---

### Gestão de Estoque
Nessa página é possível realizar o controle e gerenciamento do estoque, obtendo o produto, quantidade, preço e informações adicionais.

#### Funcionalidades Gestão de Estoque:

1. Ao clicar na **seta do cabeçalho**, o usuário é redirecionado para a página **Home**;
2. Essas **elipses** correspondem a produtos, ao clicá-las você é redirecionado para a página **Produto**.

---

### Produto
Página onde é possível visualizar e editar informações de um certo produto.

#### Funcionalidades e informações de Produto:

1. É possível **editar** as informações citadas acima caso necessário.
2. Ao clicar na **seta**, o usuário será redirecionado de volta para a página de **Gestão de Estoque**.

---

### CRM – Gestão de Clientes
Nesta página será possível ter controle dos clientes, onde o histórico deles será importante para tirar conclusões estratégicas.

#### Funcionalidades de CRM:

1. Na **identificação** estará a foto de cadastro do cliente (caso preenchido) e abaixo o seu nome;
2. Nesse campo da **direita**, haverá informações cadastrais do cliente. Além disso, também estará o seu **histórico de compras** que pode ser útil para vários setores tomarem decisões comerciais;
3. Ao clicar na **seta de voltar**, o usuário retorna para **Home**.

---

### Processamento de Pedidos
Permite visualizar a condição e tratar pedidos.

#### Funcionalidades e informações de Processamento de Pedidos:

1. Na **elipse**, é um campo para **pesquisa e filtragem**. O usuário pode procurar por nome ou informações do cliente, filtrar pedidos pendentes, em separação ou enviados e mais detalhes que são registrados quando se processa um pedido;
2. Aonde a **seta indica**, será os **pedidos**, com todas as informações necessárias. Pode-se **baixar informações de NFs e comprovantes** que já são sempre geradas automaticamente em uma compra.

---

### Relatórios e Análises
É possível visualizar, editar e adicionar gráficos, relatórios e conclusões que correspondem ao desempenho da empresa nos últimos tempos. Essa página será muito importante para gestores e pessoas do financeiro, pois elas poderão tomar medidas estratégicas com esses dados.

#### Funcionalidades e informações de Relatórios e Análises:

1. **Gráficos**: é possível visualizar gráficos já criados;
2. **Adicionar**: é possível adicionar gráficos e relatórios de vários tipos. Ao clicar nele, o usuário é redirecionado para a página de **Edição**;
3. **Relatórios**: é possível visualizar os relatórios já criados.

---

### Edição
Página para onde o usuário é redirecionado ao clicar em **“Adicionar”** na página **Relatórios e Análises**.

#### Funcionalidades e informações de Edição:

1. **Opções de edição** com funcionalidades tipo PowerPoint;
2. **Dashboard** onde é possível visualizar e criar seus insights.
