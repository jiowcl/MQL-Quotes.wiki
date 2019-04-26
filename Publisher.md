# Publisher Optins for MT4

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