Riskipohjainen?
Testitapaus ID : HHS001

Testitapauksen suunnittelija: Nuuska Muikkunen
Date : 15.09.2015
Testin kuvaus(Topic): Pystyykö luomaan käyttäjän jolla ei voi kirjautua.

Vaatimus/Syy: (Vaatimus1)- Käyttäjän tulee pystyä kirjautumaan sisään.
Alkutilanne (Pre-state): Käyttäjällä on kirjautumis sivu auki.
Testiaskeleet (Test Steps)

Annetaan validi email.
Yritetään luoda salasana joka hyväksytään luodessa, muttei kirjautuessa.

yritetään laittaa mongoDb komentoja luonnin yhteydessä

Testin lopputilanne (End-State)

Käyttäjä luotu ja kirjautuminen joko onnistuu tai ei.
Testin "tuomio"/tulos (Pass/Fail Criteria):

Fail: Ei onnistuttu luomaan käyttäjää jolla ei voisi kirjautua.
Pass: Onnistuttiin luomaan käyttäjä jolla ei voi kirjautua.


