# TG2 - Modelagem de negócio e prototipação Modelo de Domínio

![image](https://github.com/user-attachments/assets/92d4d03f-d4a3-44c3-b0d3-20f1ed9e05c3)

Link para acesso do diagrama: [Drive](https://drive.google.com/file/d/1Yo4NgCgeiyt11V7inssQOpOjKwXy5Wqn/view)

Este Link direcionará para um Drive, a visualização nele estará em uma versão antiga. É necessário abrir o Link e na parte superior central da tela ir em “Abrir com draw.io”. Assim é possível visualizar o arquivo corretamente!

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
Acesso: 
[Figma executável](https://www.figma.com/proto/VclWdUZGgsV4gLBwTkA24u/TG2?node-id=0-1&t=NLv34ZMZ5r5ixGoj-1)

Visualização de edição:
[Edição](https://www.figma.com/design/VclWdUZGgsV4gLBwTkA24u/TG2?node-id=0-1&t=NLv34ZMZ5r5ixGoj-1)
## Telas

### Home
Página principal do sistema, onde pode-se encontrar a maioria das funcionalidades e navegar.

![image](https://github.com/user-attachments/assets/8de7390c-2628-4908-a732-555de5bb76e9)


#### Funcionalidades Home:

![image](https://github.com/user-attachments/assets/f711f66f-3014-4b31-b846-1d65afb80de7)


1. Ao clicar em **“Gestão de Estoque”** você será redirecionado para a página de estoque;
2. Ao clicar em **“CRM - Gestão de Clientes”** você será redirecionado para a página de CRM;
3. Ao clicar em **“Processamento de Pedidos”** você será redirecionado para a página de pedidos;
4. Ao clicar em **“Relatórios e Análises”** você será redirecionado para a página de relatórios.

---

### Gestão de Estoque
Nessa página é possível realizar o controle e gerenciamento do estoque, obtendo o produto, quantidade, preço e informações adicionais.

![image](https://github.com/user-attachments/assets/219829a7-796d-42fc-9d2d-62fe9390d48e)


#### Funcionalidades Gestão de Estoque:

![image](https://github.com/user-attachments/assets/1c343a4e-3771-4949-943c-d8224da1ab4f)

1. Ao clicar na **seta do cabeçalho**, o usuário é redirecionado para a página **Home**;

![image](https://github.com/user-attachments/assets/64b349b5-c92f-4933-ac8c-362fb3ffd9d9)


2. Essas **elipses** correspondem a produtos, ao clicá-las você é redirecionado para a página **Produto**.

---

### Produto
Página onde é possível visualizar e editar informações de um certo produto.

![image](https://github.com/user-attachments/assets/03746d2c-8762-4d4a-a98f-519bda5918b4)


#### Funcionalidades e informações de Produto:

![image](https://github.com/user-attachments/assets/94a953bc-f09b-42ea-9775-08cfe38b1b92)


1. É possível **editar** as informações citadas acima caso necessário.

![image](https://github.com/user-attachments/assets/8b45c473-17d1-41d6-b249-6e7103561f68)


2. Ao clicar na **seta**, o usuário será redirecionado de volta para a página de **Gestão de Estoque**.

---

### CRM – Gestão de Clientes
Nesta página será possível ter controle dos clientes, onde o histórico deles será importante para tirar conclusões estratégicas.

![image](https://github.com/user-attachments/assets/3f7eff4a-869b-4497-934e-e9112ddbdd57)


#### Funcionalidades de CRM:

![image](https://github.com/user-attachments/assets/0acedfd8-df0b-481c-a421-f87b5da26aae)

1. Na **identificação** estará a foto de cadastro do cliente (caso preenchido) e abaixo o seu nome;
2. Nesse campo da **direita**, haverá informações cadastrais do cliente. Além disso, também estará o seu **histórico de compras** que pode ser útil para vários setores tomarem decisões comerciais;
3. Ao clicar na **seta de voltar**, o usuário retorna para **Home**.

---

### Processamento de Pedidos
Permite visualizar a condição e tratar pedidos.

![image](https://github.com/user-attachments/assets/da2a5a92-9737-480c-863b-5119856903b5)


#### Funcionalidades e informações de Processamento de Pedidos:

![image](https://github.com/user-attachments/assets/88cfa8e7-37e7-4091-958b-3c8f6c9a3517)


1. Na **elipse**, é um campo para **pesquisa e filtragem**. O usuário pode procurar por nome ou informações do cliente, filtrar pedidos pendentes, em separação ou enviados e mais detalhes que são registrados quando se processa um pedido;
2. Aonde a **seta indica**, será os **pedidos**, com todas as informações necessárias. Pode-se **baixar informações de NFs e comprovantes** que já são sempre geradas automaticamente em uma compra.

---

### Relatórios e Análises
É possível visualizar, editar e adicionar gráficos, relatórios e conclusões que correspondem ao desempenho da empresa nos últimos tempos. Essa página será muito importante para gestores e pessoas do financeiro, pois elas poderão tomar medidas estratégicas com esses dados.

![image](https://github.com/user-attachments/assets/158b3d36-6769-487c-b061-8cfe010adf5c)


#### Funcionalidades e informações de Relatórios e Análises:

![image](https://github.com/user-attachments/assets/db689c49-b4a4-4b4d-b8c3-8d1670614fdd)


1. **Gráficos**: é possível visualizar gráficos já criados;
2. **Adicionar**: é possível adicionar gráficos e relatórios de vários tipos. Ao clicar nele, o usuário é redirecionado para a página de **Edição**;
3. **Relatórios**: é possível visualizar os relatórios já criados.

---

### Edição
Página para onde o usuário é redirecionado ao clicar em **“Adicionar”** na página **Relatórios e Análises**.

![image](https://github.com/user-attachments/assets/13d5ac0b-aad2-4664-a706-2cc3008dd194)


#### Funcionalidades e informações de Edição:

![image](https://github.com/user-attachments/assets/85545691-e687-4137-8724-6d07fa43705b)


1. **Opções de edição** com funcionalidades tipo PowerPoint;
2. **Dashboard** onde é possível visualizar e criar seus insights.
