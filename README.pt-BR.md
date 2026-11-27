# Painel de Pedidos de Sementes — Power BI

🇺🇸 [English](README.md) | 🇧🇷 **Português**

Painel comercial de uma empresa de sementes (soja, trigo, aveia e milho), feito em **Power BI**. É baseado em um projeto real que desenvolvi de ponta a ponta para uma empresa do agronegócio no Sul do Brasil, da extração dos dados do ERP até o relatório usado todo dia pelo comercial.

Este repositório é uma **vitrine**: telas, o modelo de dados e alguns exemplos de DAX. O projeto completo não é público. Todos os números, nomes e empresas daqui são **fictícios** ("Lumina Sementes" é inventada).

![Visão Geral](imagens/01_visao_geral.png)

## O problema
Os pedidos ficavam no ERP em várias embalagens (bag de 5 milhões de sementes, saca de 200 mil, bigbag, saco em kg), e pedidos fechados carregavam saldos que nunca foram entregues. A gestão não tinha uma visão única do que foi vendido, entregue, recebido e ainda falta carregar.

## O que o painel entrega
- **Visão Geral**: valor total, recebido, a receber e preço por bag em cartões de KPI, com rankings por cultivar, obtentor, biotecnologia, tratamento de sementes, safra e vendedor.
- **Cultivar × TSI × Embalagem**: a matriz por cliente pedida pelo comercial.
- **Entregas**: pedido × entregue × a carregar, e clientes com saldo.
- **Detalhamentos** por cultivar, obtentor, receita de TSI, biotecnologia e vendedor, com mapa e evolução mensal.

## Telas
| Visão Geral | Cultivar × TSI × Embalagem |
|---|---|
| ![Visão Geral](imagens/01_visao_geral.png) | ![Cultivar × TSI × Embalagem](imagens/02_cultivar_tsi_embalagem.png) |
| **Entregas** | **Detalhe por Cultivar** |
| ![Entregas](imagens/03_entregas.png) | ![Detalhe por Cultivar](imagens/04_detalhe_cultivar.png) |

**Detalhe por Vendedor**
![Detalhe por Vendedor](imagens/05_detalhe_vendedor.png)

## Como foi construído
- **Modelo de dados**: modelo estrela com duas tabelas fato (itens de pedido e recebimentos) e dimensões compartilhadas — veja [docs/data_model.png](docs/data_model.png).
- **Regras de negócio validadas com o ERP**: cada número foi conferido com os relatórios do sistema antes de entrar em produção.
- **DAX**: conversão de embalagens por cultura, quantidade efetiva, cartões de KPI em SVG, títulos e formatos dinâmicos — exemplos em [docs/DAX_SAMPLES.md](docs/DAX_SAMPLES.md).
- **Padrão visual**: um tema JSON e um conjunto de componentes reaproveitados em todos os meus painéis.
- **Ferramentas**: Power BI · DAX · Power Query (M) · SQL · PBIP/TMDL · Python (dados fictícios).

## Parte de um projeto maior
Este é o primeiro módulo de um BI gerencial integrado: contratos de grãos, lavoura e colheita, lotes de sementes e financeiro vêm a seguir, com as mesmas dimensões.

## Quer algo assim na sua empresa?
Desenvolvo BI e automações para o agronegócio: mapeamento do banco do ERP, modelagem, painéis e validação com quem usa.
📫 [LinkedIn — César Barth](https://www.linkedin.com/in/barthcesar07)

---
© 2026 César Barth. Todos os direitos reservados. Telas e trechos de código compartilhados apenas como portfólio.
