## Diagrama de Sequência 
<img width="1090" height="869" alt="WhatsApp Image 2026-05-12 at 17 04 17" src="https://github.com/user-attachments/assets/2b450f56-a013-4284-b7e3-b3d82ee7ff7d" />

---
## Padrões GRASP utilizados:

- Indireção: “CatalogoProdutos”e “ControleEtoque” são objetos que atuam como intermediários entre os componentes evitando o acoplamento direto.
 
- Controlador : “ControleEtoque” é responsável por receber e tratar as operações do sistema, como o recebimento de credenciais e solicitações, além de apresentar o menu, as boas-vindas e os produtos. Aumentando as possibilidades de reutilização. 

- Especialista na Informação: responsabilidade atribuída ao especialista na informação “Produto”. Assim, a classe que possui a informação necessária para satisfazer a responsabilidade é a responsável por executá-la. Apoiando a coesão alta e mantendo o encapsulamento da informação.

- Alta coesão: elementos criados com responsabilidades bem definidas e separadas, sem executar um grande volume de trabalho e mantendo forte foco em suas funções . Trazendo clareza e facilidade de compreensão do projeto.
