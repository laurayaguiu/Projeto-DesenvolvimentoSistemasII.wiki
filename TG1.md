#  Sistema de Gerenciamento de Estoque

## Cenário de Negócio / Concepção

### Problemática a ser solucionada

> Dificuldade no controle organizacional do estoque.
> Descontrole de produtos vencidos.
> Falta de atualização das quantidades disponíveis, venda de produtos já esgotados e ruptura de estoque.
> Clientes insatisfeitos e cancelamento de compras.

### Justificativa da Demanda

> Melhorar o controle de produtos e gastos do supermercado, diminuindo perdas e tornando a gestão do estoque mais eficiente e profissional.

---

## Descrição do Software

Sistema de **gerenciamento de estoque para supermercados**.

O sistema permite que **Analistas** e **gerentes** gerenciem produtos, acompanhem vendas, e gerem relatórios de controle (previsão de duração do estoque e giro de estoque).

O **Financeiro** pode analisar o dashboard e, a partir dele, tomar decisões sobre os produtos que devem ser cadastrados e priorizados.

**Estoquistas** podem consultar o estoque, atualizar as quantidades após uma entrega e solicitar reposição de produtos quando necessário.

**Operadores de caixa** registram vendas e o sistema atualiza automaticamente as quantidades disponíveis no estoque após cada venda.

---

##  Clientes, Usuários e demais Envolvidos
> Clientes :  Pequenas e grandes redes de supermercado.

> Usuários : Gerente de vendas, Analista do Sistema e Funcionários.

> Envolvidos : Diretor do Supermercado, Acionistas e Sócios.

---

## Principais Critérios de Qualidade
> **Desempenho**: página carrega com alta velocidade e acesso simultâneo de vários usuários.
**Segurança**: cada tipo de usuário possui acesso a dados específicos, dados  protegidos e separados.
**Confiabilidade**: sistema atualiza corretamente as informações de estoque e pedidos, sem nenhum tipo de erro.
**Usabilidade**: manuseamento fácil para uso dos administradores e funcionários (estoquistas).

---

## Casos de Uso

| Sistema Caixa     | Estoquista          | Gerente              | Analista                    | Financeiro         |
|-------------------|---------------------|----------------------|-----------------------------|--------------------|
| Registrar vendas  | Adicionar Estoque   | Cadastrar produto    | Gerenciar vendas            | Gerenciar demanda  |
| Consultar estoque |  Solicitar produtos | Admitir solicitações |                             |                    |
|                   | Consultar validades |                      |                             |                    |
---

## Casos de Uso Resumidos

### Registrar vendas (Sistema Caixa)
> Sistema Caixa escaneia produtos. Sistema Estoque registra produtos na compra. Caixa finaliza compra. Sistema calcula total a ser pago. Caixa efetua o pagamento. Sistema libera nota fiscal e da baixa no estoque.

### Consultar Estoque (Sistema Caixa)
> Sistema Caixa pede acesso ao estoque. Sistema de estoque libera informações. Sistema Caixa exibi informações na tela.

### Adicionar Estoque (Estoquista)
> Estoquista recebe as entregas de produtos. Estoquista entra no sistema. Sistema mostra opções de ações. Estoquista seleciona cadastrar estoque . Sistema exibi catálogo de produtos cadastrados . Estoquista adiciona novo estoque. Sistema pede confirmação. Estoquista verifica informações e confirma. Sistema atualiza.


### Solicitar Produtos (Estoquista)
> Estoquista pede acesso ao sistema. Sistema solicita credenciais. Estoquista faz login. Sistema libera informações específicas para esse usuário. Estoquista seleciona “Solicitar Produtos” e faz solicitação. Sistema encaminha para Gerente.


### Consultar Validades (Estoquista)
> Sistema informa o usuário Estoquista sobre as validades do ano. Estoquista coloca os produtos em prioridade para irem á venda . 

### Cadastrar Produtos (Gerente)
> Gerente faz login. Sistema exibi opções de ações. Gerente seleciona "Cadastrar Novos Produtos". Sistema exige informações. Gerente insere informações do novo produto. Sistema da baixa e atualiza informações.

### Admitir solicitações (Gerente)
> Sistema notifica Gerente de novas solicitações. Gerente analisa as informações. Sistema pondera produtos com maior prioridade. Gerente aceita / nega solicitações. 

### Gerenciar demanda (Financeiro)
> Financeiro faz login. Sistema exibe dashboard com estatísticas da saída de produtos. Financeiro seleciona produtos com alta demanda. Sistema pergunta se deseja aumentar a quantidade no próximo pedido. Financeiro responde sim / não.

### Gerenciar vendas (Analista)
> Analista acessa o sistema e seleciona "Histórico de Vendas". Sistema exibe tabelas de dados. Analista analisa o cenário. Sistema fornece opção de alimentar dados de um produto no dashboard. Analista seleciona produtos com performance relevante. Sistema confirma o compartilhamento de dados.
 

---

## Caso de Uso Crítico
### Especificação de caso de uso
| Identificador     | UC01         | 
|-------------------|---------------------|
| Nome   | Adicionar Estoque | 
| Atores |  Estoquista | 
| Sumário | Quando uma entrega de produtos (novo estoque) chegar. O estoquista recebe esses produtos, faz login no sistema, escolhe a opção cadastrar estoque, o sistema mostra os produtos previamente cadastrados para o estoquista, ele seleciona o(s) referente(s) à entrega e confirma novo estoque. Assim, o sistema atualiza o estoque.
. |
| Pré-condição | O Gerente deve ter admitido a solicitação de aumento do estoque deste(s) produto(s). |
| Pós-condição | Sistema com quantidade atualizada dos produtos. |
| Pontos de Inclusão | |
| Pontos de Extensão | |

### Fluxo Principal
| Ações Ator | Ações do Sistema |
|-------------------|---------------------|
| 1.Estoquista recebe demanda de produtos. | |
|| 2. Sistema pede credenciais para login. |
| 3.Estoquista insere informações de login. ||
|| 4.Sistema mostra opções de ações. |
| 5.Estoquista seleciona “cadastrar estoque”. ||
|| 6.Sistema mostra informações dos produtos cadastrados. |
|7.Estoquista acrescenta novo estoque.||
||8.Sistema pede confirmação dos dados.|
|9.Estoquista verifica informações e confirma .||
||10.O sistema atualiza o estoque.|

### Fluxo Alternativo 1.b. Cancelamento da operação
| Ações Ator | Ações do Sistema |
|-------------------|---------------------|
| 1. Estoquista recebe as entregas de produtos. | |
|| 2. Sistema pede credenciais para login.|
| 3. Estoquista insere informações de login. ||
||4. Sistema mostra opções de ações. |
| 5. Estoquista seleciona “cadastrar estoque”.||
|| 6. Sistema exibe catálogo de produtos cadastrados. |
| 7. Estoquista adiciona novo estoque.||
||8. Sistema pede confirmação dos dados. |
|9. Estoquista verifica as informações e seleciona “cancelar operação”.||
||10. Sistema cancela a operação e retorna ao menu principal.|

### Fluxo de Exceção: 1.c. Falha ao encontrar produto pelo nome.
| Ações Ator | Ações do Sistema |
|-------------------|---------------------|
|1.Estoquista recebe demanda de produtos para dar entrada no sistema.||
||2.Sistema pede credenciais para login.|
|3.Estoquista insere informações de login. ||
||4.Sistema mostra opções de ações.|
|5.Estoquista seleciona “cadastrar estoque”.||
||6.Sistema mostra informações dos produtos cadastrados.|
|7. Estoquista pesquisa pelo nome do produto que deseja aumentar o estoque. ||
||8.Sistema falha em encontrar produto.|
|9.Estoquista busca produto pelo código.||
||10.Sistema encontra produto.|
|11..Estoquista acrescenta novo estoque.||
||12.Sistema pede confirmação dos dados.|
|13.Estoquista verifica informações e confirma. ||
||14.O sistema atualiza o estoque.|

### Fluxo de Exceção: 1.d. Quantidade incorreta adcionada.
| Ações Ator | Ações do Sistema |
|-------------------|---------------------|
| 1.Estoquista recebe demanda de produtos. | |
|| 2. Sistema pede credenciais para login. |
| 3.Estoquista insere informações de login. ||
|| 4.Sistema mostra opções de ações. |
| 5.Estoquista seleciona “cadastrar estoque”. ||
|| 6.Sistema mostra informações dos produtos cadastrados. |
|7.Estoquista acrescenta novo estoque.||
||8.Sistema pede confirmação dos dados.|
|9.Estoquista verifica informações e percebe erro.||
|10.Estoquista cancela ação.||
|11.Estoquista acrescenta novo estoque correto.||
||12.O sistema pede novamente confirmação dos dados.|
|13.Estoquista verifica informações e confirma. ||
||14.O sistema atualiza o estoque.|
---

## Diagrama de Casos de Uso 



<img width="437" height="397" alt="Diagrama Casos de Uso drawio" src="https://github.com/user-attachments/assets/2c96a6fe-aab3-43dc-8cdf-d71de872fd77" />


