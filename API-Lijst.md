# Lijst met alle API routes

### Authenticatie

Method: POST<br>
URL: /authenticate<br>
Authenticated: false<br>
Description: Authenticate met de library pass barcode<br>

Method: GET<br>
URL: /logout<br>
Authenticated: true<br>
Description: Log uit<br>

Method: POST<br>
URL: /items/return<br>
Authenticated: false<br>
Description: Breng een item terug<br>

Method: POST<br>
URL: /items/borrow<br>
Authenticated: true<br>
Description: Lijst met alle items die geleend gaan worden<br>
<br>
Method: POST<br>
URL: /items/reserve<br>
Authenticated: true<br>
Description: Reserveer items<br>

Method: POST<br>
URL: /items/search<br>
Authenticated: true<br>
Description: Zoek een item d.m.v. naam, identifier<br>

Method: POST<br>
URL: /user/grants/history<br>
Authenticated: true<br>
Description: Krijg een lijst met de items die eerder geleend zijn<br>

Method: POST<br>
URL: /<br>
Authenticated: true<br>
Description: <br>