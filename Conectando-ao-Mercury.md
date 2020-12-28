Diferente do Hades, o Mercury requer que o seu client de WebSocket suporte deflate, se a sua requisiação de conexão ao WebSocket server não possuir no header
```
Sec-WebSocket-Extensions: permessage-deflate
```

Você será bloqueado com o seguinte request:
```html
<HTML><HEAD>
<TITLE>Service Unavailable</TITLE>
</HEAD><BODY>
<H1>Service Unavailable - Zero size object</H1>
The server is temporarily unable to service your request.  Please try again
later.<P>
Reference&#32;&#35;15&#46;2f2488c8&#46;1609162322&#46;3417972c
</BODY></HTML>
```

Lembrando que como os pacotes usam deflate, os pacotes serão comprimidos com deflate!