# Análise de Vendas de uma Loja Online

## Integrante

-   **JEANDERSON CHAVES MELO**

## Sobre o projeto

Este trabalho analisa uma base de pedidos de uma loja de roupas online.
A ideia é observar alguns padrões de compra, usando Python e pandas para
organizar os dados e responder às perguntas escolhidas.

## Perguntas da análise

1.  **Qual canal de venda recebe mais pedidos?**
2.  **Quais cidades aparecem com mais compras?**
3.  **O valor médio dos pedidos muda entre quem usou cupom e quem não
    usou?**

## Principais conclusões

-   **Canal de venda:** o Instagram foi o canal com maior número de
    pedidos (181). Em seguida aparecem o Site (150) e o WhatsApp (89).
-   **Cidade:** São Luís concentrou mais pedidos (259), seguida por São
    José de Ribamar (87), Paço do Lumiar (55) e Raposa (19).
-   **Cupom:** na comparação sem os valores considerados muito extremos,
    os pedidos com cupom tiveram valor médio de **R\$ 189,44**, enquanto
    os pedidos sem cupom tiveram média de **R\$ 166,71**. A diferença
    foi de **R\$ 22,73**. O teste t de Welch apontou valor-p de
    **0,0246**, indicando diferença estatística entre as médias neste
    conjunto, ao nível de 5%. Isso não prova que o cupom causou pedidos
    maiores, pois outros fatores também podem influenciar o valor da
    compra.

## Tratamento dos dados

Foram removidos registros duplicados e padronizados os nomes dos canais,
cidades e respostas de uso de cupom. A base passou de 428 registros para
420 registros. As datas também foram convertidas para o formato de data.
Os valores muito extremos foram mantidos na base tratada e excluídos
apenas da comparação de médias entre pedidos com e sem cupom.

## Arquivos do trabalho

-   Notebook: `analise_vendas_loja_online_natural.ipynb`
-   Base tratada: `base_vendas_tratada.csv`
