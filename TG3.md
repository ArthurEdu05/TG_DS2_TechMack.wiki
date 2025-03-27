# TG3 - Levantamento e especificação de requisitos

## Especificação Suplementar

### 1. Introdução
Este documento é o repositório de todos os requisitos não documentados nos casos de uso, referente ao grupo TechMack e à atividade TG3.

#### Histórico de Revisões

| Versão | Data       | Descrição                                                                               | Autor                      |
|--------|------------|-----------------------------------------------------------------------------------------|----------------------------|
| Minuta da concepção | 24/03/202 | Primeira minuta. A ser refinada, principalmente durante a elaboração.         | Manuel Padilla, Arthur Eduardo, Felipe Melantonio |
| Rodada individual    | 24/03/2025 | Cada integrante fez a identificação de requisitos individualmente.          | Manuel Padilla, Arthur Eduardo, Felipe Melantonio |
| Definição dos requisitos | 25/04/2025 | Os integrantes se reuniram e definiram os requisitos finais junto com as regras de negócio. | Manuel Padilla, Arthur Eduardo, Felipe Melantonio |
| Documentação         | 26/04/2025 | Foi realizada a documentação e formatação para entrega.                    | Manuel Padilla, Arthur Eduardo |
| Revisão Final        | 26/04/2025 | Revisão final para entrega do documento.                                   | Felipe Melantonio         |

---

### 2. Funcionais

O levantamento foi realizado com base nos artefatos produzidos no TG1/TG2 e por meio de uma rodada individual de identificação de requisitos, e em seguida uma consolidação colaborativa entre os integrantes do grupo. As principais fontes utilizadas foram o cenário de negócio, os problemas enfrentados pela empresa, os objetivos do sistema proposto e os principais casos de uso identificados.

Com base nas informações levantadas nas fases anteriores, identificamos os seguintes requisitos principais para o sistema ERP da Mobile Technology:

#### 1.1 Requisitos Funcionais

**Gestão de Estoque**
- **RF01** O sistema deve permitir o cadastro, edição e remoção de produtos.
- **RF02** O estoque deve ser atualizado automaticamente após cada venda.
- **RF03** O sistema deve gerar alertas automáticos para produtos com estoque baixo.

**CRM (Customer Relationship Management)**
- **RF04** O sistema deve registrar o histórico de compras e preferências de cada cliente.
- **RF05** O sistema deve permitir atendimento ao cliente via chat online.
- **RF06** O sistema deve permitir o acompanhamento de problemas registrados pelos clientes.

**Integração Financeira**
- **RF07** O sistema deve unificar dados dos módulos de vendas, estoque e financeiro.
- **RF08** O sistema deve gerar relatórios financeiros consolidados, com filtros e visualização gráfica. Para isso, também é necessário permitir o envio das finanças da empresa.

**Relatórios e Análises**
- **RF09** O sistema deve permitir a geração de relatórios detalhados sobre vendas, estoque, finanças e comportamento dos clientes.

**Vendas**
- **RF10** O sistema deve permitir com que os usuário (gestores nesse caso) visualizem as métricas da empresa e possam gerenciar os planejamentos da melhor forma.
- **RF11** O sistema deve gerar e permitir a visualização do histórico de vendas.

**Fornecedores**
- **RF12** O sistema deve avisar os fornecedores sobre a falta de produtos, e eles poderão enviar uma solicitação para enviar o produto deles para a loja.
- **RF13** O sistema deve permitir a visualização ou fornecer do rastreio de produtos que estão chegando.

---

#### 1.2 Requisitos Não Funcionais

**FURPS**

1. **Funcionalidade (Functionality)**
   - **RNF01**: O sistema deve permitir a integração total entre os módulos de vendas, estoque, financeiro e CRM, para garantir que as informações sejam atualizadas automaticamente e estejam disponíveis em tempo real para todos os departamentos.

2. **Usabilidade (Usability)**
   - **RNF02**: A interface do sistema deve ser intuitiva e fácil de usar, permitindo o aprendizado rápido dos usuários, independentemente do nível de experiência. A interface deve ser responsiva, ajustando-se automaticamente a diferentes tamanhos de tela (desktop, tablet e smartphone) e deve estar disponível nos navegadores mais comuns e populares da atualidade.

3. **Confiabilidade (Reliability)**
   - **RNF03**: O sistema deve garantir alta disponibilidade e robustez, com um tempo de inatividade mínimo. Deve ser capaz de lidar com falhas de forma segura e retomar automaticamente sem perda de dados.
   - **RNF04**: O sistema deve garantir a integridade dos dados, com validação de todas as transações, especialmente no caso de transações financeiras e modificações no estoque.

4. **Performance (Performance)**
   - **RNF05**: O sistema deve ser capaz de processar grandes volumes de dados e transações simultâneas, sem degradação significativa na performance. O tempo de resposta do sistema deve ser inferior a 2 segundos para 95% das operações.
   - **RNF06**: O sistema deve atualizar informações mais robustas caso necessário no período máximo de 45 segundos.

5. **Suportabilidade (Supportability)**
   - **RNF07**: O sistema deve ser desenvolvido com uma arquitetura modular, permitindo fácil manutenção, atualização contínua e adição de novos módulos ou recursos sem impactar as funcionalidades existentes.
   - **RNF08**: O sistema deve permitir atualizações e patches frequentes sem causar interrupções nas operações, utilizando práticas de deploy contínuo.

## 2. Especificação de Requisitos

### 2.1 Requisitos Funcionais

Abaixo está a descrição detalhada dos principais requisitos funcionais utilizando Caso de Uso e toda a documentação:

#### Caso de Uso 1 – Gerenciar Estoque

**Elemento** | **Descrição**
------------ | --------------
Atores | Equipe de Estoque
Descrição | O sistema deve permitir o cadastro, atualização e exclusão de produtos, com atualização automática do estoque após cada venda
Fluxo Principal | 1. Usuário acessa o módulo de estoque. 2. Seleciona ação (incluir, editar ou remover produto). 3. Confirma alterações. 4. Estoque atualizado automaticamente após movimentações.
Pós-condição | O sistema cadastrou e fez a remoção de produtos
Referência | RF01: O sistema deve permitir o cadastro, edição e remoção de produtos

**Elemento** | **Descrição**
------------ | --------------
Atores | Equipe de Estoque
Descrição | O sistema assegura que o estoque seja atualizado de forma automática e em tempo real após cada venda finalizada.
Fluxo Principal | A transação de venda é registrada no sistema e o estoque é atualizado em tempo real.
Pós-condição | Estoque automaticamente atualizado ao finalizar a venda.
Referência | RF02: O estoque deve ser atualizado automaticamente após cada venda.

**Elemento** | **Descrição**
------------ | --------------
Atores | Equipe de Estoque
Descrição | O sistema monitora constantemente os níveis de estoque dos produtos e gera alertas automaticamente.
Fluxo Principal | Quando o estoque de um produto é o mínimo configurado, o sistema identifica a necessidade de reposição e lança a alerta.
Pós-condição | O sistema gerou alerta automático por produtos com estoque baixo com sucesso.
Referência | RF03: O sistema deve gerar alertas automáticos para produtos com estoque baixo.

---

#### Caso de Uso 2 - CRM (Gestão de Clientes) (Customer Relationship Management)

**Elemento** | **Descrição**
------------ | --------------
Atores | Equipe de Atendimento ao Cliente
Descrição | O sistema armazena e gerencia as informações dos clientes e seus históricos de compras
Fluxo Principal | 1. Usuário acessa o módulo CRM. 2. Pesquisa ou insere dados do cliente. 3. Visualiza histórico de compras e preferências.
Pós-condição | Dados atualizados com sucesso e disponíveis para futuras interações e personalização de atendimento.
Referência | RF04: O sistema deve registrar o histórico de compras e preferências de cada cliente.

**Elemento** | **Descrição**
------------ | --------------
Atores | Equipe de Atendimento ao Cliente
Descrição | O sistema oferece uma funcionalidade ao cliente de maneira via chat online.
Fluxo Principal | O cliente envia sua mensagem, explicando a dúvida ou problema e o sistema oferece ao cliente atendimentos as dúvidas.
Pós-condição | Cliente atendido com sucesso pela via chat online do sistema.
Referência | RF05: O sistema deve permitir atendimento ao cliente via chat online.

**Elemento** | **Descrição**
------------ | --------------
Atores | Equipe de Atendimento ao Cliente
Descrição | O sistema acompanha o status dos clientes que têm algum problema registrado.
Fluxo Principal | O usuário acessa ao sistema acompanhando os problemas dos clientes.
Pós-condição | O problema dos clientes está registrado e devidamente atualizado.
Referência | RF06: O sistema deve permitir o acompanhamento de problemas registrados pelos clientes.

---

#### Caso de Uso 3 - Integração Financeira

**Elemento** | **Descrição**
------------ | --------------
Atores | Financeiro
Descrição | A integração financeira deve unificar dados dos módulos de vendas.
Fluxo Principal | O sistema unifica os dados dos módulos de vendas, estoque e financeiro.
Pós-condição | Sistema unificou os dados das vendas, estoque e financeiro.
Referência | RF07: O sistema deve unificar dados dos módulos de vendas, estoque e financeiro.

**Elemento** | **Descrição**
------------ | --------------
Atores | Financeiro
Descrição | Geração de relatórios consolidados do financeiro da empresa e gera relatórios.
Fluxo Principal | O usuário acessa aos relatórios financeiros da empresa e o mesmo envia.
Pós-condição | Sistema consegue com sucesso gerar relatórios e envio para as finanças para futuras gestões da empresa.
Referência | RF08: O sistema deve gerar relatórios financeiros consolidados, com filtros e visualização gráfica. Para isso, também é necessário permitir o envio das finanças da empresa.

---

#### Caso de Uso 4 – Gerar Relatórios Gerenciais

**Elemento** | **Descrição**
------------ | --------------
Atores | Gestores
Descrição | O sistema gera relatórios sobre vendas, estoque e finanças para apoio à tomada de decisões
Fluxo Principal | 1. Gestor acessa o módulo de relatórios. 2. Seleciona filtros (ex.: período, produto, cliente). 3. Gera visualizações e exporta relatórios
Pós-condição | Relatórios são gerados e podem ser salvos, exportados ou utilizados em reuniões estratégicas.
Referência | RF09: O sistema deve permitir a geração de relatórios detalhados sobre vendas, estoque, finanças e comportamento dos clientes.

---

#### Caso de Uso 5 - Vendas

**Elemento** | **Descrição**
------------ | --------------
Atores | Vendas
Descrição | O sistema permite que os gestores visualizem as métricas e o desempenho da empresa.
Fluxo Principal | 1. O sistema permite com que os gestores visualizem as métricas e possam gerenciar os planejamentos da melhor forma.
Pós-condição | Venda realizada e o sistema gerou a visualização do histórico sobre as métricas da empresa.
Referência | RF10: O sistema deve permitir com que os usuário (gestores nesse caso) visualizem as métricas da empresa e possam gerenciar os planejamentos da melhor forma.

**Elemento** | **Descrição**
------------ | --------------
Atores | Vendas
Descrição | O sistema deve ser capaz de gerar e permitir que os usuários visualizem o histórico de vendas.
Fluxo Principal | O usuário acessa a opção "Histórico de Vendas" no sistema e o mesmo o apresenta.
Pós-condição | O sistema disponibiliza ao usuário uma visão clara e completa do histórico de vendas.
Referência | RF11: O sistema deve gerar e permitir a visualização do histórico de vendas.

---

#### Caso de Uso 6 - Fornecedores

**Elemento** | **Descrição**
------------ | --------------
Atores | Fornecedores
Descrição | O sistema deve avisar os fornecedores sobre a falta de produtos, eles poderão enviar uma solicitação para enviar o produto deles para a loja e o sistema rastreia os produtos.
Fluxo Principal | 1. O sistema avisa os fornecedores sobre a falta de produtos, e eles enviam uma solicitação para enviar o produto deles para a loja. 2. O sistema permite a visualização dos produtos que estão chegando.
Pós-condição | O sistema avisou os fornecedores e enviará os produtos para a loja.
Referência | RF12: O sistema deve avisar os fornecedores sobre a falta de produtos, e eles poderão enviar uma solicitação para enviar o produto deles para a loja.

**Elemento** | **Descrição**
------------ | --------------
Atores | Fornecedores
Descrição | O sistema permite que os usuários visualizem informações detalhadas sobre o rastreamento de produtos que estão em processo de chegada.
Fluxo Principal | 1. O usuário acessa a funcionalidade de rastreamento no sistema. 2. O sistema consulta o rastreamento da transportadora para buscar informações atualizadas. 3. Sistema apresenta ao usuário.
Pós-condição | O usuário obtém acesso às informações precisas e atualizadas do rastreamento de produtos.
Referência | RF13: O sistema deve permitir a visualização ou fornecer do rastreio de produtos que estão chegando.


---

#### 2.2 Requisitos Não Funcionais

#### Funcionalidade

**Elemento** | **Descrição**
------------ | --------------
Atores | Funcionários do Estoque
Descrição | Monitorar e relatar estoque em tempo real , dessa forma facilitaria a empresa.
Fluxo Principal | Registrar a entrada e saída de produtos conforme movimentação.
Pós-condição | Atualização automática do estoque, evitando discrepâncias.
Referência | RNF1: O sistema deve processar atualizações do estoque sem atraso.

---

### Usabilidade

**Elemento** | **Descrição**
------------ | --------------
Atores | Usuários do sistema
Descrição | Usabilidade do sistema
Fluxo Principal | Utilização do sistema em geral
Pós-condição | O sistema responde as ações do usuário de maneira intuitiva e fluida.
Referência | RNF2: O sistema deve possuir uma interface intuitiva e de fácil operação para minimizar erros humanos.

---

### Confiabilidade

**Elemento** | **Descrição**
------------ | --------------
Atores | Usuários e sistema
Descrição | Acessar sistema
Fluxo Principal | Ao realizar o acesso ao sistema ele deve garantir sempre o acesso mesmo com possíveis falhas
Pós-condição | O cliente tem que receber o pedido no prazo esperado.
Referência | RNF3: O sistema deve garantir alta disponibilidade e ser capaz de lidar com falhas

**Elemento** | **Descrição**
------------ | --------------
Atores | Sistema
Descrição | Garantir Integridade dos dados, com validação de transações, especialmente bancárias
Fluxo Principal | Ao realizar um processo, o Sistema deve garantir a integridade dos dados, e armazenar os tais.
Pós-condição | Os dados ficam armazenados da forma que foram inseridos ou processados.
Referência | RNF4: O sistema deve garantir a integridade dos dados

---

### Performance

**Elemento** | **Descrição**
------------ | --------------
Atores | Sistema
Descrição | Processar dados de grandes volumes sem degradação significativa da performance
Fluxo Principal | Após usuários fazerem processos pesados o sistema deve suportar e responder de maneira dinâmica
Pós-condição | Dados consolidados e acessíveis, sem perca de informações.
Referência | RNF5: O Sistema deve ser capaz de processar grandes volumes de dados e transações simultâneas

**Elemento** | **Descrição**
------------ | --------------
Atores | Sistema
Descrição | Atualizar informações mais robustas no período máximo de 45 segundos
Fluxo Principal | Usuários sobem arquivos ou informações robustas e o Sistema responde em um bom intervalo de tempo
Pós-condição | Dados consolidados e acessíveis, sem perca de informações.
Referência | RNF6: O Sistema deve atualizar informações mais robustas no período máx. de 45 seg

---

#### Suportabilidade

**Elemento** | **Descrição**
------------ | --------------
Atores | Sistema
Descrição | Sistema deve ser desenvolvido com uma arquitetura modular para fácil manutenção e atualização posterior
Fluxo Principal | O projeto do sistema ser desenvolvido de uma forma fácil e prática para poder haver atualizações no futuro.
Pós-condição | Código final do sistema realizado com boas práticas de desenvolvimento permitindo com que haja alterações.
Referência | RNF7: O sistema deve ser desenvolvido com uma arquitetura modular, permitindo fácil manutenção.

**Elemento** | **Descrição**
------------ | --------------
Atores | Sistema
Descrição | Sistema permitindo com que haja atualizações necessárias para um melhor fluxo operacional.
Fluxo Principal | No sistema já existente, quando houver necessidade, os usuários podem entrar em contato com os desenvolvedores para realizarem atualizações.
Pós-condição | O sistema fica atualizado para uma nova versão onde melhora o fluxo dos processos.
Referência | RNF8: O sistema deve permitir atualizações e patches frequentes sem causar interrupções nas operações.


---

### 2.3 Regras de Negócio

| ID  | Regra                       | Descrição                                                                 |
|-----|-----------------------------|---------------------------------------------------------------------------|
| RN01 | Validação de Estoque       | Não é permitido vender um produto sem estoque disponível.                 |
| RN02 | Segurança no Acesso        | Apenas usuários autorizados podem acessar os relatórios financeiros       |
| RN03 | Cadastro Obrigatório       | O cadastro de cliente (nome, e-mail e telefone) é obrigatório para finalizar uma compra. |
| RN04 | Descontos e Promoções      | Descontos só podem ser aplicados a clientes cadastrados com histórico de compras. |
| RN05 | Cancelamento de Pedido     | Um pedido só pode ser cancelado antes do faturamento; após isso, é necessário abrir um processo de devolução |
| RN06 | Classificação de Cliente   | Clientes com mais de 5 compras no mês devem ser sinalizados automaticamente como "VIP" |
| RN07 | Log de Auditoria           | Todas as alterações no estoque e dados sensíveis devem gerar logs com data, hora e autor da ação. |
| RN08 | Cálculo de Impostos        | O sistema deve calcular automaticamente os impostos incidentes em cada venda. |

---
