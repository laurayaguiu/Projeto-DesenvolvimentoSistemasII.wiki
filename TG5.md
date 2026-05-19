
<img width="592" height="642" alt="image" src="https://github.com/user-attachments/assets/3c0b9123-7c84-40ca-b9b2-2aa77dc01e67" />


* `PainelPrincipal → ControleEstoque`
  O painel principal envia as ações do usuário para o controlador do sistema, responsável por coordenar as operações do estoque.

* `ControleEstoque → ControleProdutos`
  O controle de estoque precisa acessar os produtos para consultar e atualizar quantidades disponíveis.

* `ControleEstoque → GerenciadorSolicitacoes`
  O sistema utiliza esse componente para registrar e encaminhar solicitações de reposição de produtos.

* `GerenciadorVendas → InterfaceCaixa`
  O gerenciamento de vendas recebe as informações registradas pelo operador de caixa.

* `InterfaceCaixa → ControleEstoque`
  A interface do caixa consulta e atualiza o estoque após cada venda realizada.

* `GeradorRelatorios → GerenciadorDeDados`
  Os relatórios dependem dos dados armazenados no sistema para gerar análises e previsões.

* `GeradorEstatisticas → GerenciadorDeDados`
  As estatísticas utilizam os dados do sistema para calcular giro de estoque e demanda de produtos.

* `Autenticador → GerenciadorDeDados`
  O componente de autenticação acessa os dados dos usuários para validar login e permissões.

* `ControleProdutos → GerenciadorDeDados`
  O gerenciamento de produtos precisa salvar e consultar informações do estoque.

* `GerenciadorDeDados → BancoDados`
  O gerenciador de dados centraliza o acesso ao banco, organizando armazenamento e recuperação das informações do sistema.
