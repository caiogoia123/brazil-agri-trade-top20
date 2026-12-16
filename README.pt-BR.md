# Comércio do agro brasileiro: top 20 produtos

Painel em Power BI sobre os produtos agropecuários e alimentos que o Brasil exporta e importa. Ele mostra os 20 produtos com mais toneladas, para onde vão, de onde vêm, e compara cada ano com o anterior. Os dados vêm direto da API do Comex Stat.

In English: [README.md](README.md)

![Página de exportação](docs/exportacao.png)

![Página de importação](docs/importacao.png)

## O que o painel mostra

São duas páginas, exportação e importação, com o mesmo layout:

- toneladas, valor FOB e o peso dos 20 maiores produtos, ao lado dos dois anos anteriores
- os 20 produtos com mais toneladas, com a variação sobre o ano anterior
- toneladas por mês nos três últimos anos
- países parceiros e as quatro seções do agro

Dá para filtrar por ano e por país. Os 27 países da União Europeia contam como um parceiro só.

## Alguns números (janeiro a novembro de 2026)

- A soja é quase metade das toneladas exportadas: 110,4 de 226,5 milhões de toneladas. A China compra 38% de tudo o que sai.
- O trigo é 35% das toneladas importadas, e Argentina e Paraguai vendem 69% delas.
- Os 20 maiores produtos são 97% das toneladas exportadas, mas só 87% das importadas. A importação se espalha por mais produtos.

## Dados

- Fonte: API do Comex Stat (`api-comexstat.mdic.gov.br`), da Secex. É pública e não pede chave.
- Escopo: seções I a IV do SH (produtos animais, produtos vegetais, gorduras e óleos, e produtos da indústria alimentar, que incluem bebidas e fumo). Isso é alimento e produto agropecuário, não o "agronegócio" do Ministério da Agricultura, que também conta celulose, algodão, couro e madeira. O etanol aparece porque o SH o coloca no capítulo 22, dentro da seção IV.
- Período: janeiro de 2024 a novembro de 2026, o último mês publicado. 2026 é comparado com janeiro a novembro de 2025, e não com o ano inteiro.
- Valor FOB em dólares. Peso em kg líquido, mostrado em toneladas.

## Como foi feito

- O Power Query chama a API uma vez por fluxo e por ano (seis chamadas) e monta a tabela fato `Comex`. É a única tabela que acessa a API.
- As outras tabelas são calculadas em DAX a partir da `Comex`.
- O projeto está salvo como `.pbip`, então o modelo (TMDL) e o relatório (PBIR) ficam em texto no git.

## Modelagem dos dados

Um esquema estrela: uma tabela fato, três dimensões e uma tabela auxiliar pequena.

![Modelo de dados](docs/modelo-dados-pt.png)

- `Comex` tem uma linha por fluxo, mês, produto (SH4) e país, com o valor FOB e o peso líquido em kg. Todas as colunas ficam ocultas, menos `FLUXO`, então os visuais usam as dimensões e as medidas.
- `Produto` tem uma linha por código SH4 que aparece na `Comex`, com um nome curto (`PRODUTO_CURTO`), o capítulo do SH e a seção (I a IV).
- `País` tem uma linha por país. `PARCEIRO` junta os 27 países da União Europeia em "União Europeia" e mantém os outros nomes. `BLOCO` marca a União Europeia e o Mercosul.
- `Calendário` tem uma linha por dia, de janeiro de 2024 a dezembro de 2026, e está marcada como tabela de datas. Os nomes dos meses são ordenados pelo número do mês. A data/hora automática está desligada.
- `Anos` guarda só os anos. Ela não tem relação de propósito: é o eixo das mini-colunas dos KPIs e a série do gráfico mensal, então todos os anos continuam aparecendo enquanto o filtro de ano escolhe qual fica destacado.

As relações são de muitos para um e filtram numa direção só, da dimensão para a fato.

As medidas ficam na `Comex`, em pastas: `Valores` (toneladas, FOB, US$/t), `Comparação` (ano anterior nos mesmos meses e a variação em %), `Top 20` (peso dos 20 maiores produtos e parte das toneladas), `Mini-colunas` (valores por ano para as colunas dos KPIs e o gráfico de linha, mais a cor de destaque) e `Textos` (rótulos como "+3,4% vs 2025" e "Dados até novembro de 2026").

## Como abrir

1. Instale o Power BI Desktop (gratuito).
2. Abra `powerbi/Painel.pbip`.
3. Clique em Atualizar. O cache dos dados não está no repositório, então o painel fica vazio até a primeira atualização. Se o Power BI perguntar como se conectar à API, escolha Anônimo.
4. Para carregar outro ano, mude o parâmetro `AnoFinal` no Power Query.

## O que deu trabalho

- A API devolve todas as colunas como texto. Converter com a localidade "en-US" evita que o ponto decimal vire separador de milhar.
- O filtro de seção só aceita algarismos romanos. Mandar "01" devolve uma lista vazia, sem erro.
- Algumas linhas têm o próprio Brasil como país parceiro, e outras vêm com valor e peso zerados. Tirei as duas (771 e 38 linhas na exportação de 2024).
- Algumas descrições de produto têm um espaço não separável, que atrapalha a comparação de textos. Os nomes curtos dos produtos já saem limpos.
- O ano corrente está sempre incompleto, então toda comparação usa os mesmos meses do ano anterior.
