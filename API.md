## Orders

#### 1. `POST /orders/add`

**REQUEST:**
POST body must be a market order or limit order:

MarketOrder
```
{
  "orderType" : "buy",
  "orderQuantity" : 19.00,
  "orderId" : "5eb5576d-d983-4073-9574-0d10de9a657a",
  "accountId" : "41bff678-1963-4a2b-9121-6b4e514504df"
}
```

LimitOrder
```
{
  "orderType" : "buy",
  "orderQuantity" : 19.00,
  "orderThreshold" : 23.34,
  "orderId" : "5eb5576d-d983-4073-9574-0d10de9a657a",
  "accountId" : "41bff678-1963-4a2b-9121-6b4e514504df"
}
```

**RESPONSE:**
Success
```
{
    "status": "Order Added"
}
```

Error
```
{
    "status": "Order Not Added"
}
```

#### 2. `POST /orders/cancel`
**REQUEST:**
A market order or a limit order (see above)

Let's say we add an order with a quantity of 20. Then a partial order crosses and it has 10 outstanding. Now we cancel the order with the original order quantity that we know about.

**RESPONSE:**
A full or partially filled order.
```
{
    "status": "Order Canceled",
    "remainingOrder": {
        "orderId": "6eb5576d-d983-4073-9574-0d10de9a657a",
        "orderQuantity": 10,
        "accountId": "61bff678-1963-4a2b-9121-6b4e514504df",
        "orderThreshold": 1234123412341,
        "orderType": "sell"
    }
}
```

#### 3. `GET /orders/account/:account_guid`
**RESPONSE:**
```
{
    "orders": [
        {
            "orderId": "6eb5576d-d983-4073-9574-0d10de9a657a",
            "orderQuantity": 20,
            "accountId": "61bff678-1963-4a2b-9121-6b4e514504df",
            "orderThreshold": 1234123412341,
            "orderType": "sell"
        }
    ]
}
```

## Engine

#### 4. `GET /snapshot`
**RESPONSE:**
Shows the quantity of orders at each limit order price point:

```
{
    "spread": 1234023412341,
    "buyBook": [
        {
            "threshold": 100000000,
            "quantity": 1000030
        },
        {
            "threshold": 10,
            "quantity": 70
        }
    ],
    "sellBook": [
        {
            "threshold": 1234123412341,
            "quantity": 20
        }
    ],
    "referencePrice": 1234123412341
}
```

## Trades

#### 5. `GET /trades?limit=N`
**RESPONSE:**

```
# Limit = 2:
[
    {
        "quantity": 10,
        "sellOrderId": "6eb5576d-d983-4073-9574-0d10de9a657a",
        "price": 1234123412341,
        "tradeId": "ba31299b-bd12-4e2c-8a6a-f4dab6fcd545",
        "buyerId": "71bff678-1963-4a2b-9121-6b4e514504df",
        "buyOrderId": "7eb5576d-d983-4073-9574-0d10de9a657a",
        "sellerId": "61bff678-1963-4a2b-9121-6b4e514504df"
    },
    {
        "quantity": 6023,
        "sellOrderId": "7eb5576d-d983-4073-9574-0d10de9a657a",
        "price": 100000000,
        "tradeId": "de290333-ffd7-4ff1-b5bb-c2f6363a4dda",
        "buyerId": "61bff678-1963-4a2b-9121-6b4e514504df",
        "buyOrderId": "6eb5576d-d983-4073-9574-0d10de9a657a",
        "sellerId": "71bff678-1963-4a2b-9121-6b4e514504df"
    }
]
```

#### 6. `GET /trades/:trade_guid`
**RESPONSE:**

```
{
    "quantity": 10,
    "sellOrderId": "6eb5576d-d983-4073-9574-0d10de9a657a",
    "price": 1234123412341,
    "tradeId": "ba31299b-bd12-4e2c-8a6a-f4dab6fcd545",
    "buyerId": "71bff678-1963-4a2b-9121-6b4e514504df",
    "buyOrderId": "7eb5576d-d983-4073-9574-0d10de9a657a",
    "sellerId": "61bff678-1963-4a2b-9121-6b4e514504df"
}
```

#### 7. `GET /trades/account/:account_guid?limit=N`
**RESPONSE:**

```
[
    {
        "quantity": 10,
        "sellOrderId": "6eb5576d-d983-4073-9574-0d10de9a657a",
        "price": 1234123412341,
        "tradeId": "ba31299b-bd12-4e2c-8a6a-f4dab6fcd545",
        "buyerId": "71bff678-1963-4a2b-9121-6b4e514504df",
        "buyOrderId": "7eb5576d-d983-4073-9574-0d10de9a657a",
        "sellerId": "61bff678-1963-4a2b-9121-6b4e514504df"
    },
    ...
]
```