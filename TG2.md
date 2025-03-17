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

