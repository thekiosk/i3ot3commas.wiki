Welcome to the i3ot3commas wiki!


## Add code below to your Pine Scripts
This code will compose json messages and will be sent to 3commas endpoint.

`msgBuy = '{"side":"buy","symbol":"' + ticker + '","exchange":"' + syminfo.prefix + '","tf":"' + period + '"}'`

`msgSell = '{"side":"sell","symbol":"' + ticker + '","exchange":"' + syminfo.prefix + '","tf":"' + period + '"}'`

`strategy.entry("Long",strategy.long,when=Buy,comment=msgBuy)`

`strategy.entry("Short",strategy.short,when=Sell,comment=msgSell)`


## Create Tradingview Alert with below information.
Add web hook URL here.

<img width="440" alt="image" src="https://user-images.githubusercontent.com/6868978/156971087-6b2401c9-9688-46da-8d3d-7abc6eeff6ab.png">


Below configuration will send json messages to 3commas endpoint.

`{
    "owner" : "User1",
    "data": {{strategy.order.comment}}
}`

<img width="424" alt="image" src="https://user-images.githubusercontent.com/6868978/156970397-70801f11-8bc6-47a7-802f-3fc31cd2e9d9.png">
