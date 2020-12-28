**Link do código do Frontend do Home Broker:** https://homebroker.rico.com.vc/dist/app.js?v=1607611258843
(O código não é minificado e possui comentários em funções!)

## Servidores
É possível ver os servidores que o home broker utiliza vendo o código-fonte da página do Home Broker.
```js
 "prod": {
        "ARR_IP_PORT_INFOPROXY": ["wss://infoproxy.rico.com.vc:443/wss"],
        "ARR_IP_PORT_MARKET_DATA": ["wss://mercuryproxy.rico.com.vc:443/wss"],
        "ARR_IP_PORT_EXECUTION": ["wss://hadesproxy.rico.com.vc:443/wss"]
    },
    "homolog": {
        "ARR_IP_PORT_INFOPROXY": ["ws://10.50.2.23:2921/ws"],
        "ARR_IP_PORT_MARKET_DATA": ["ws://10.50.2.23:2922/ws"],
        "ARR_IP_PORT_EXECUTION": ["ws://10.50.2.23:2923/ws"]
    },
```

**Info Proxy:**
* Envia informações sobre o cliente para o servidor.
* **URL:** `wss://infoproxy.rico.com.vc:443/wss`

**Market Data (Mercury Proxy):**
* Parece ser utilizado para comunicação de valores de ações.
* Pacotes estão em formato binário.
* **URL:** `wss://mercuryproxy.rico.com.vc:443/wss`

**Hades Proxy:**
* Realiza a comunicação de diversas ações no Home Broker, como posição atual de ações, compra e venda de ações, status de ordens, etc.
* Valores de ações *não* são atualizados pelo Hades, e sim pelo Mercury, mesmo que o Hades tenha algumas fields relacionadas a valores de ações.
* **URL:** `wss://hadesproxy.rico.com.vc:443/wss`