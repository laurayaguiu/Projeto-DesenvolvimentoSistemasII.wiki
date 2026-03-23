# TG2 - Modelagem de negócio e prototipação

## Modelo de Domínio:
<img width="991" height="683" alt="Modelagem de Negócio drawio" src="https://github.com/user-attachments/assets/95fc6fc1-dcc3-4b2d-aa3f-473538cb8471" />

> Uma das principais referências utilizadas foi o padrão de **E-commerce – Carrinho de Compras**, que serviu de base para a estrutura envolvendo as classes Pedido, LinhaItem e Produto. Nesse os produtos são organizados em itens contendo quantidade e associação ao produto, ideia aplicada no modelo por meio da entidade LinhaItem . Além disso, o padrão de **Processamento de Faturas** influenciou a separação de responsabilidades no sistema, refletida na divisão entre Gerente, responsável por autorizar pedidos, e Financeiro, responsável por alterações . Também foi utilizado um **padrão organizacional** com a criação da classe Funcionário e suas especializações (Caixa, Estoquista, Gerente, Analista e Financeiro), reutilizando estruturas comuns em diferentes domínios .

> Ao mesmo tempo, a modelagem foi construída com base nos casos de uso. A partir do caso de uso **Registrar vendas**, foram definidas as classes Venda, Produto e Caixa. Em **Consultar estoque**, destaca-se a classe Estoque associada ao Caixa. Nos casos Adicionar estoque, Solicitar produtos e Consultar validades, foram reforçadas as classes Estoque, Produto e Estoquista. Já em **Cadastrar produtos**, evidencia-se a classe Produto relacionada ao Gerente. O caso **Admitir solicitações** contribuiu para a definição de Pedido e sua relação com o Gerente, enquanto **Gerenciar demanda** originou a classe Financeiro. Por fim, **Gerenciar vendas** levou à definição da classe Analista, associada à análise de Venda.


# Prototipação:
## Telas
## Sistema Caixa

<img width="898" height="637" alt="Caixa" src="https://github.com/user-attachments/assets/944a7a11-aa3a-40be-9e90-29afccc26832" />

---
> Essa tela representa o momento em que o caixa está escaneando os produtos da compra, bem como diz respeito a tela principal para usuários do tipo Sistema de Caixa.

> Ao lado direito estão s outras ações possíveis de serem efetuadas (consultar estoque e fazer outra venda) .
---

<img width="898" height="637" alt="Caixa2" src="https://github.com/user-attachments/assets/031ab073-92a0-4e1c-8c91-dfd76e12c268" />

---
> Quando o usuário escolhe a opção "Consultar Estoque", essa página será carregada, seta ao lado esquerdo volta para página inicial.

> Nela é mostrado todos os produtos em estoque cadastrados, com seu código, nome e quantidade. Também é possível fazer pesquisas específicas a partir da barra de pesquisa.
---

## Estoquista

<img width="893" height="632" alt="Estoquista1" src="https://github.com/user-attachments/assets/dabb7b1d-e4d2-4a00-9c09-bd213b68499e" />

---
> Página inicial de usuários do tipo "Estoquista", as opções de ações para esse usuário estão descritas na imagem (Solicitar produtos, Consultar validades e Adicionar Estoque).
---

<img width="897" height="637" alt="Estoquista2" src="https://github.com/user-attachments/assets/5de84eb9-2459-4a71-aadb-fac503d1c46e" />

---
> Para a função adicionar estoque, é mostrado um catálogo com todos os produtos disponíveis, bem como uma barra de pesquisa, seta ao lado esquerdo volta para página inicial. 

> Para aumentar o estoque, é necessário clicar no botão de "mais" do produto escolhido e inserir nova quantidade, será pedido uma conformação o valor.
--- 

<img width="895" height="642" alt="Estoqusta3" src="https://github.com/user-attachments/assets/ad774c47-eefc-49aa-b561-e9bd74d04081" />

---
> Para a função solicitar produto, possui uma barra de pesquisa que mostrará a quantidade desse produto pesquisado, também possui produtos recomendados por estarem com estoque negativo ou baixo, seta ao lado esquerdo volta para página inicial.

> Quando o produto é escolhido, basta clicar no botão solicitar que uma solicitação será encaminhada para o Gerente.
---

<img width="899" height="640" alt="Estoquista4" src="https://github.com/user-attachments/assets/d8c54b81-2dd5-4a43-a201-1bb1697711c1" />

---
> Para a função consultar validades, o sistema mostra produtos com datas de validade próximas e os classifica como prioridade, seta ao lado esquerdo volta para página inicial.

> O campo principal é para colocar as informações de produtos os quais o estoquista considerou realmente prioridade e que precisam ir a venda.
---

## Gerente

<img width="892" height="640" alt="Gerente" src="https://github.com/user-attachments/assets/f95483df-6bb3-45fa-abed-d06e7b147a11" />

---
> O Gerente , responsável pelo cadastro de novos produtos, possui como campo principal em sua página, a inserção das informações nos novos produtos.

> O sininho ao lado esquerdo superior , avisa o usuário sobre as solicitações, as quais o Gerente pode aceitar ou negar.
---
## Analista

<img width="903" height="640" alt="Analista" src="https://github.com/user-attachments/assets/1d02be18-3f47-4c75-b6cd-cffe1066f987" />

---
> Sistema disponibiliza para esse tipo de usuário tabelas de dados para análise de cenário.

> Também há a opção de alimentar dados de um produto no dashboard.
---

## Financeiro

<img width="896" height="637" alt="Financeiro" src="https://github.com/user-attachments/assets/c9522262-49de-4ab8-8853-27158af07a39" />

---
> O financeiro, recebe as funcionabilidades de consultar estatísticas e demanda. 

> Ao lado esquerdo há uma barra de pesquisa das estatísticas de cada mês do ano, ao lado é mostrados dados do mês selecionado, logo a baixo estão as informações de demanda de produtos, as quais o financeiro pode modificar.
---

### Link do Figma: https://www.figma.com/design/pjDl7dAzTAo7tmH3T8FBts/Sem-t%C3%ADtulo?node-id=0-1&t=fGyI1vwT2ZUnYnUs-1
