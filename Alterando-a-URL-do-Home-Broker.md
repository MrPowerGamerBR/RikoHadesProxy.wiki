Com um pequeno script é possível alterar a URL que o Home Broker se comunica, assim podendo alterar para a URL de um proxy ou algo do tipo.

Neste script eu estou apenas alterando a URL do Hades e do Mercury, mas você pode alterar a URL de outros elementos da lista de `objServers`.

```js
// ==UserScript==
// @name        Replace rico.com.vc WSS with Proxy WSS
// @namespace   Violentmonkey Scripts
// @include     https://homebroker.rico.com.vc/
// @grant       none
// @version     0.0.1
// @author      MrPowerGamerBR
// @description 26/12/2020 16:36:21
// @run-at      document-start
// ==/UserScript==

// We need to use window.parent because this script is executed in a iFrame because "wow let's track performance with boomerang!"
console.log(window.parent.objServers)

console.log("Using Local WS proxy...")

// Hades Proxy
window.parent.objServers.prod.ARR_IP_PORT_EXECUTION = [ "ws://127.0.0.1:8777/ws" ]
// Mercury/Market Data Proxy
window.parent.objServers.prod.ARR_IP_PORT_MARKET_DATA = [ "ws://127.0.0.1:8778/ws" ]

console.log(window.parent.objServers)