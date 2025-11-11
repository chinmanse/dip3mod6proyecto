## Objetivo

Reducción de retrasos y mejora en la estimación de entrega

De acuerdo a la informacion recabada del data set podemos ver que la cantidad de pedidos realizados son 99441, de los cuales 7827 fueron entregados en retraso y 88649.

```sql
select count(*) from orders 
select count(*) from orders where order_delivered_customer_date > order_estimated_delivery_date
select count(*) from orders where order_delivered_customer_date <= order_estimated_delivery_date
```

Aunque la cantidad no paresca significativa, esto hacer que los cliente esten insatisfechos, ya que del total de los clientes, al menos 5mil dejaron una resenia negativa.

```sql
select review_score, count(*) from order_reviews where order_id in (
select order_id from order_items where order_id in (
select order_id from orders where order_delivered_customer_date > order_estimated_delivery_date
)
)
group by review_score
```


## Hipotesis

Los retrasos en las entregas del e-commerce Olist se explican significativamente por factores logísticos y operativos, como la distancia entre vendedor y cliente, las características físicas de los productos, el tiempo de procesamiento del pedido y las particularidades del vendedor, los cuales permiten construir un modelo predictivo capaz de estimar con precisión la probabilidad y magnitud del retraso.
