# Publisher Optins for MT4/MT5

| Properties | Description |
| --- | --- |
| `Server`                  | Bind the Publisher server IP address |
| `ServerDelayMilliseconds` | Push the order to subscriber delay milliseconds |
| `ServerReal`              | Under real server |
| `AllowSymbols`            | Allow trading Symbols |
| `OnlyInMarketWatch`       | Only push symbols in market watch |

# Publisher Response

| Properties | Type | Description |
| --- | --- | --- |
| `Login`  | Integer | Login |
| `Symbol` | String  | Symbol name |
| `Ask`    | Double  | Ask price |
| `Bid`    | Double  | Bid price |
| `Spread` | Integer | Spread value in points |

# Example

Bind a IP address for MT4/MT5 login under Cloud Computer IP address `172.6.50.1`.

<pre>
Server = tcp://172.6.50.1:5559
</pre>

Push a Symbol `EURUSD`.

<pre>
AllowSymbols = EURUSD
</pre>

Push a Symbol `EURUSD` and `USDJPY`.

<pre>
AllowSymbols = EURUSD,USDJPY
</pre>

Push a Symbol by MarketWatch window.

<pre>
OnlyInMarketWatch = true
</pre>

If the MarketWatch window displays the Symbol EURUSD, USDJPY, USDCHF, EURJPY, the equivalent is as follows:

<pre>
AllowSymbols = EURUSD,USDJPY,USDCHF,EURJPY
</pre>