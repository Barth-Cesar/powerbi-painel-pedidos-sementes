# DAX samples / Exemplos de DAX

A few selected pieces of the model, simplified for reading. The full model is not public.
Alguns trechos escolhidos do modelo, simplificados para leitura. O modelo completo não é público.

---

## 1. Effective quantity — closed orders count only what was invoiced
*Quantidade efetiva: pedido fechado conta só o faturado.*

```dax
QTD_EFETIVA =
IF (
    FATO_ITENS_PEDIDO[STATUS_PEDIDO] = "FECHADO",
    FATO_ITENS_PEDIDO[QTD_FATURADA],
    FATO_ITENS_PEDIDO[QUANTIDADE_ORIGINAL]
)
```
Every volume measure uses this column, so a closed order with an undelivered balance never inflates sales.

---

## 2. Packaging → bag conversion by crop (excerpt)
*Conversão de embalagem para bag por cultura (trecho).*

```dax
FATOR_BAG =
VAR _u  = TRIM ( FATO_ITENS_PEDIDO[UNIDADE_ORIGINAL] )
VAR _c  = UPPER ( FATO_ITENS_PEDIDO[NOME_CULTURA] )
VAR _kg = FATO_ITENS_PEDIDO[KG_POR_UNIDADE]
RETURN
    SWITCH (
        TRUE (),
        CONTAINSSTRING ( _c, "SOJA" ),
            SWITCH ( TRUE (),
                _u = "5MM",   1,          -- 5 million seeds = 1 bag
                _u = "SC200", 1 / 25,     -- 200k-seed sack
                DIVIDE ( _kg, 1000 )      -- kg sacks
            ),
        CONTAINSSTRING ( _c, "AVEIA" ), DIVIDE ( _kg, 760 ),
        -- ... other crops and legacy codes
        DIVIDE ( _kg, 1000 )
    )
```

---

## 3. KPI card rendered as SVG (simplified)
*Cartão de KPI desenhado em SVG (simplificado).*

```dax
SVG KPI Valor Total =
VAR _v = FORMAT ( [Valor Total] / 1e6, "#,0.0" )
VAR _svg =
    "<svg xmlns='http://www.w3.org/2000/svg' width='176' height='70'>"
        & "<text x='12' y='20' font-size='11' fill='#5B6B78'>Valor total</text>"
        & "<text x='12' y='44' font-size='19' font-weight='700'>R$ " & _v & " mi</text>"
        & "<rect x='124' y='15' width='40' height='40' rx='12' fill='#E3EEF3'/>"
        & "</svg>"
RETURN
    "data:image/svg+xml;utf8," & SUBSTITUTE ( _svg, "#", "%23" )
```
Data category = **Image URL**, shown in a table without headers. Rings are drawn with `<path>` arcs, because `<circle>` does not render in Power BI.

---

## 4. Received per order, capped and allocated to the filter context (pattern)
*Recebido por pedido, limitado ao valor do pedido e rateado pelo contexto (padrão).*

```dax
Valor Recebido =
SUMX (
    VALUES ( FATO_ITENS_PEDIDO[ID_PEDIDO_INTERNO] ),
    VAR _id  = FATO_ITENS_PEDIDO[ID_PEDIDO_INTERNO]
    VAR _ctx = [Valor Total Financeiro]
    VAR _ped = CALCULATE ( [Valor Total Financeiro], REMOVEFILTERS ( FATO_ITENS_PEDIDO ),
                           FATO_ITENS_PEDIDO[ID_PEDIDO_INTERNO] = _id )
    VAR _rec = CALCULATE ( SUM ( FATO_RECEBIMENTO_PEDIDO[VL_RECEBIDO_NOTAS] ),
                           FATO_RECEBIMENTO_PEDIDO[ID_PEDIDO] = _id )
    RETURN IF ( _ped > 0, MIN ( _rec, _ped ) * DIVIDE ( _ctx, _ped ) )
)
```
Receivables live at order level; this keeps "received" correct when the user filters by variety or packaging inside an order.

---
© 2026 César Barth. All rights reserved.
