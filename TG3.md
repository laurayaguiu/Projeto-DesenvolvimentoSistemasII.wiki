# TG3 - Levantamento e especificação de requisitos

## Especificação de requisitos

### Requisitos Funcionais (utilizando casos de uso)

• Registrar vendas  
> O sistema deve: Possibilitar login, permitir o escaneamento de produtos, registrar os itens da compra, calcular o valor total e possibilitar a emissão da nota fiscal.

• Gerenciar demanda  
> O sistema deve: Exibir dashboard, permitir que o setor financeiro selecione produtos, questionar sobre o aumento da quantidade no próximo pedido e permitir a confirmação ou recusa da ação.

• Gerenciar solicitações  
> O sistema deve: Notificar o usuário sobre solicitações recebidas, permitir que sejam aceitas ou recusadas e informar o solicitante sobre o resultado da análise.

• Cadastrar produtos  
> O sistema deve: Permitir que o gerente insira informações de novos produtos, realize a baixa e atualize os dados cadastrados.

• Adicionar estoque  
> O sistema deve: Exibir o catálogo de produtos cadastrados, permitir a adição de itens ao estoque e atualizar as informações após a operação.

• Consultar validades  
> O sistema deve: Informar ao estoquista as datas de validade dos produtos e permitir a seleção daqueles que serão disponibilizados para venda.

• Solicitar estoque  
> O sistema deve: Permitir que o usuário selecione produtos e realize solicitações de reposição de estoque.

• Consultar estoque  
> O sistema deve: Permitir a visualização dos dados de estoque conforme o perfil do usuário.

---

### Requisitos Não Funcionais 

• Segurança  
> Toda utilização do sistema requer autenticação conforme o tipo de usuário.  

> Cada perfil de usuário possui acesso apenas às funcionalidades pertinentes à sua função, com interfaces adequadas ao seu nível de permissão.  

> Todas as alterações de dados devem exigir confirmação do usuário antes de serem efetivadas.  

> O sistema deve registrar operações relevantes (ex: vendas, alterações de estoque), incluindo usuário, data e hora.  

> O sistema deve encerrar automaticamente as sessões inativas após determinado período, evitando uso indevido.  


• Usabilidade  
> Interface para funcionários como caixa e estoquista com funcionalidades simplificadas de fácil entendimento e intuitiva, a fim de evitar falhas durante o processamento de vendas e no controle de estoque, permitindo que novos usuários consigam utilizá-lo com pouco ou nenhum treinamento.  
 
> Velocidade, facilidade de uso e processamento sem erros são fatores de extrema importância no registro de vendas, considerando que o cliente deseja um atendimento ágil.  
 
> Disponibilização de recursos de suporte para funcionários com menor nível de autonomia, especialmente para o caixa. Caso surja algum problema durante a venda que não possa ser resolvido por ele, deve haver um mecanismo para acionar um supervisor mais experiente, garantindo a resolução da situação antes que haja insatisfação do cliente.  
 
> Deve ser acessível: uso de fontes legíveis e bom contraste de cores.  


• Confiabilidade  
> Apresentar baixa taxa de falhas durante sua operação, garantindo estabilidade principalmente em processos críticos.  

> Ser capaz de recuperar-se rapidamente após falhas, preservando os dados e permitindo a retomada das operações sem perda de informações.  

> O sistema deve realizar backups periódicos e permitir a restauração dos dados em caso de falhas graves.  

> Apresentar comportamento previsível, executando operações de forma padronizada, sem variações inesperadas.  


• Desempenho  
> Apresentar tempos de resposta rápidos e consistentes, especialmente em operações críticas como registro de vendas.  

> Ser capaz de processar múltiplas operações simultaneamente.  

> Estar disponível para uso contínuo durante o horário de funcionamento.  

> Garantir exatidão nos cálculos e operações realizadas.  

> Suportar a análise simultânea de múltiplos produtos e registros de vendas, mantendo desempenho estável durante consultas intensivas.  



---
### Regra de Negócio

| Id | Regra | Mutabilidade | Fonte |
|----------|----------|----------|----------|
| 1 | Não é permitido registrar a venda de produtos com estoque igual a zero. | Baixa. Regra essencial do sistema. | Controle de estoque |
| 2 | Toda venda deve gerar um registro (nota ou comprovante). | Baixa. Regra obrigatória. | Processo de vendas |
| 3 | Produtos com data de validade vencida não podem ser vendidos. | Baixa. Regra obrigatória. | Normas sanitárias |
| 4 | Solicitações de reposição de estoque devem ser aprovadas antes de serem efetivadas. | Baixa. Regra de controle | Processo interno |
| 5 | Apenas usuários autorizados podem realizar vendas e movimentações de estoque. | Baixa. Regra essencial. | Controle interno |
| 6 | Toda movimentação de estoque deve ser registrada. | Baixa. Regra obrigatória. | Controle de estoque |
| 7 | Produtos devem possuir identificação única para controle e rastreabilidade. | Baixa. Regra essencial. | Gestão de produtos |
| 8 | A entrada de produtos no estoque deve estar vinculada a uma reposição ou aquisição válida. | Média. Pode evoluir. | Processo de compras |
| 9 | O estoque não pode apresentar valores negativos. | Baixa. Regra obrigatória. | Controle de estoque |
| 10 | Produtos próximos ao vencimento devem ser priorizados para venda. | Média. Pode evoluir. | Boas práticas operacionais |
| 11 | O fechamento de venda só pode ocorrer após a confirmação do pagamento. | Baixa. Regra obrigatória. | Processo de vendas |
| 12 | Solicitações recusadas devem ser justificadas. | Média. Pode evoluir. | Processo interno |
| 13 | O sistema deve refletir fielmente a situação atual do estoque após cada operação. | Baixa. Regra essencial. | Controle de estoque |
| 14 | O usuário deve confirmar ações que alterem dados relevantes. | Média. Pode evoluir. | Controle operacional |
| 15 | O cadastro de um produto só pode ser realizado após a solicitação correspondente ser aprovada. | Baixa. Regra de controle. | Processo interno |
***

