# TG2 - Modelagem de negócio e prototipação

Modelo de Domínio:

1. Realize a modelagem de domínio para o projeto;
2. Vocês podem utilizar qualquer uma das 3 formas de realizar a modelagem, inclusive usar mais de uma forma;
3. Descreva como a modelagem foi realizada. Por exemplo, quais partes foram definidas usando padrões de análise e quais modificações foram realizadas; quais partes foram descritas tendo como base os casos de uso, etc.;

# Prototipação:
## Telas
## Sistema Caixa

<img width="882" height="811" alt="caixa" src="https://github.com/user-attachments/assets/8fdbb326-a3ab-4dd6-bbff-a9ae3c0a9486" />

---
> Essa tela representa o momento em que o caixa está escaneando os produtos da compra, bem como diz respeito a tela principal para usuários do tipo Sistema de Caixa.

> Ao lado direito estão s outras ações possíveis de serem efetuadas (consultar estoque e fazer outra venda) .
---

<img width="886" height="815" alt="caixa (2)" src="https://github.com/user-attachments/assets/44c0d22d-b146-4bf6-b252-89dacac936d1" />

---
> Quando o usuário escolhe a opção "Consultar Estoque", essa página será carregada.

> Nela é mostrado todos os produtos em estoque cadastrados, com seu código, nome e quantidade. Também é possível fazer pesquisas específicas a partir da barra de pesquisa.
---

## Estoquista

<img width="883" height="815" alt="estoquista1" src="https://github.com/user-attachments/assets/df4f2b85-a882-4f58-808a-e08a48084e68" />

---
> Página inicial de usuários do tipo "Estoquista", as opções de ações para esse usuário estão descritas na imagem (Solicitar produtos, Consultar validades e Adicionar Estoque).
---

<img width="889" height="820" alt="Estoquista2" src="https://github.com/user-attachments/assets/54c0ce42-1042-4c74-904e-86c2db692c34" />

---
> Para a função adicionar estoque, é mostrado um catálogo com todos os produtos disponíveis, bem como uma barra de pesquisa. 

> Para aumentar o estoque, é necessário clicar no botão de "mais" do produto escolhido e inserir nova quantidade, será pedido uma conformação o valor.
--- 

<img width="891" height="819" alt="estoquista3" src="https://github.com/user-attachments/assets/551703f3-4d6f-4c41-8900-158ad7ba967e" />

---
> Para a função solicitar produto, possui uma barra de pesquisa que mostrará a quantidade desse produto pesquisado, também possui produtos recomendados por estarem com estoque negativo ou baixo.

> Quando o produto é escolhido, basta clicar no botão solicitar que uma solicitação será encaminhada para o Gerente.
---

<img width="886" height="821" alt="estoquista4" src="https://github.com/user-attachments/assets/f35c4ba5-6a24-4a3b-b8d5-cc821365b146" />

---
> Para a função consultar validades, o sistema mostra produtos com datas de validade próximas e os classifica como prioridade.

> O campo principal é para colocar as informações de produtos os quais o estoquista considerou realmente prioridade e que precisam ir a venda.
---

## Gerente

<img width="886" height="815" alt="gerente" src="https://github.com/user-attachments/assets/cec9331e-4abb-4cc3-864b-07b944c5cb1a" />

---
> O Gerente , responsável pelo cadastro de novos produtos, possui como campo principal em sua página, a inserção das informações nos novos produtos.

> O sininho ao lado esquerdo superior , avisa o usuário sobre as solicitações, as quais o Gerente pode aceitar ou negar.
---
## Analista

<img width="885" height="813" alt="analista" src="https://github.com/user-attachments/assets/6c87fa7e-b850-435d-8dcb-d9a5f8c54657" />

---
> Sistema disponibiliza para esse tipo de usuário tabelas de dados para análise de cenário.

> Também há a opção de alimentar dados de um produto no dashboard.
---

## Financeiro

<img width="885" height="816" alt="financeiro" src="https://github.com/user-attachments/assets/9ee61aa4-b9dc-4ef0-8e46-bc3cd6d71984" />

---
> O financeiro, recebe as funcionabilidades de consultar estatísticas e demanda. 

> Ao lado esquerdo há uma barra de pesquisa das estatísticas de cada mês do ano, ao lado é mostrados dados do mês selecionado, logo a baixo estão as informações de demanda de produtos, as quais o financeiro pode modificar.
---

### Link do Figma: https://www.figma.com/design/pjDl7dAzTAo7tmH3T8FBts/Sem-t%C3%ADtulo?node-id=0-1&t=fGyI1vwT2ZUnYnUs-1
