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

Toiminnalisuustesti  
Testitapaus ID: HHS002  

Testitapauksen suunnittelija: Mikki hiiri  
Date: 15.09.2015  

Testin kuvaus: Voiko toinen käyttäjä tuhota tiketin toisen käyttäjän samanaikaisesti sitä muokatessa  
Vaatimus/Syy: Halutaanko, että tiketti voidaan tuhota kun sitä muokataan  
Alkutilanne (Pre-sate): Käyttäjät ovat kirjautuneena guest-käyttäjinä jaettuun contriboardiin  

Testiaskeleet:  
1. Minni hiiri luo taulun    
2. Minni hiiri aloittaa taulun muokkauksen    
3. Mikki hiiri avaa taulun ja painaa delete -nappia  
4. ?profit?  

Testin lopputilanne (End-State):  
1. Käyttäjä saa indikaation, että poistaminen ei onnistu  
2. Taulu tuhoutuu  
3. Tapahtuu jotain odottamatonta  

Riskipohjainen testi  
Testitapaus ID: HHS003  

Testitapauksen suunnittelija: Tarzan  
Date: 14.09.2015  

Testin kuvaus: Kaksi käyttäjää yrittää luoda saman guest -tunnuksen samaan aikaan  
Vaatimus/syy: Halutaanko, että palvelussa voi samanaikaisesti olla kaksi tai useampi käyttäjä samalla nimellä  
Alkutilanne: Käyttäjä on saanut jaetun linkin ja on login ruudussa  

Testiaskeleet:  
1. Tarzan ja Jane valmistautuvat syöttämään saman käyttäjätunnuksen  
2. Molemmat painavat Log in as guest -nappia samanaikaisesti  

Testin lopputilanne:  
1.Molemmat käyttäjän pääsevät kirjautumaan palveluun samalla käyttäjänimellä  
2.Jotain odottamatonta tapahtuu  
