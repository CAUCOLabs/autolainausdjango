# Raseko -- Ajoneuvojen lainausjärjestelmä

Djangolla toteutettu suomenkielinen verkkosovellus oppilaitoksen ajoneuvojen lainausten ja palautusten hallintaan. Projekti on kehitetty osana Rasekon ohjelmistokehityksen opintoja.

## Käyttötarkoitus

Sovellus tukee ajoneuvojen luovuttamista opiskelijoille ja henkilökunnalle sekä palautusten kirjaamista. Tavoitteena on vähentää manuaalista tiedonsyöttöä ja helpottaa ajoneuvojen kunnon ja kilometrilukeman seurantaa.

## Toiminnot

-   Käyttäjän kirjautuminen Django-autentikoinnilla.
-   Ajoneuvojen lisääminen ja listaaminen sekä poistotoiminto.
-   Lainaajan tietojen, ajokorttiluokan ja laina-ajan kirjaaminen.
-   PDF-lainaustositteen muodostaminen WeasyPrintillä.
-   Code 128 -viivakoodin muodostaminen ajokortin tunnisteesta.
-   Manuaalinen palautus: lainauksen sulkeminen, palautusajan, kilometrilukeman ja kuntohuomioiden tallentaminen.
-   Palautuksen tietokantapäivitykset yhtenä transaktiona sekä kilometrilukeman ja avoimen lainauksen tarkistus.

Alkuperäiseen työnkulkuun kuuluu viivakoodinlukijalla tehtävä palautus, jossa lainaustiedot haetaan tositteesta luetun tunnisteen avulla. Manuaalinen palautus toimii vaihtoehtona, jos lukijaa ei ole käytettävissä. Fyysisen lukijan toimintaa ei ole vahvistettu viimeisimmässä testauksessa.

## Teknologiat

  Teknologia                             Käyttötarkoitus
  -------------------------------------- ----------------------------------------------
  Python 3.11                            Sovelluslogiikka
  Django 5.1.4                           Web-sovellus, ORM, autentikointi ja reititys
  SQLite                                 Relaatiotietokanta
  Django Templates, HTML, CSS            Käyttöliittymä
  python-decouple 3.8                    Ympäristöasetukset
  WeasyPrint 70.0                        PDF-tositteet
  python-barcode 0.15.1, Pillow 13.0.0   Viivakoodit ja kuvat
  GLib ja Pango                          PDF-renderöinnin natiivikirjastot

## Projektin rakenne

``` text
 autolainaus_django/       Django-projektin asetukset ja reititys
 rasekoautolainaus/        Sovelluslogiikka, mallit ja näkymät
   migrations/             Tietokantamigraatiot
   templates/              HTML-mallipohjat
 static/                   Staattiset resurssit
 manage.py                 Django-hallintakomennot
 requirements.txt          Python-riippuvuudet
```

Tietomallin keskeiset entiteetit ovat `Auto` ja `Lainaus`. Lainaus liittyy ajoneuvoon Django ORM:n ForeignKey-suhteella.

## Paikallinen asennus

``` bash
git clone https://github.com/CAUCOLabs/autolainausdjango.git
cd autolainausdjango
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

### Ympäristöasetukset

Luo projektin juureen paikallinen `.env`-tiedosto. Luo kehityskäyttöön satunnainen salainen avain esimerkiksi komennolla:

``` bash
python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
```

Lisää tulostettu avain seuraavaan asetuspohjaan:

``` dotenv
SECRET_KEY=korvaa_satunnaisella_avaimella
DEBUG=True
DJANGO_ALLOWED_HOSTS=localhost,127.0.0.1
```

Älä tallenna oikeita salaisia avaimia Git-versionhallintaan. `.env` ja paikallinen SQLite-tietokanta on rajattu versionhallinnan ulkopuolelle.

### macOS ja WeasyPrint

WeasyPrint tarvitsee natiivikirjastoja. Jos GLib ja Pango puuttuvat Homebrew-ympäristöstä, asenna ne:

``` bash
brew install glib pango
```

Apple Silicon -Macissa testattu kirjastopolun asetus:

``` bash
export DYLD_FALLBACK_LIBRARY_PATH="/opt/homebrew/lib${DYLD_FALLBACK_LIBRARY_PATH:+:$DYLD_FALLBACK_LIBRARY_PATH}"
python -c "from weasyprint import HTML; print('WeasyPrint OK')"
```

Asetus koskee nykyistä terminaali-istuntoa. Muilla alustoilla kirjastojen asennustapa ja polku voivat poiketa. Katso [WeasyPrintin asennusohje](https://doc.courtbouillon.org/weasyprint/stable/first_steps.html#installation).

### Käynnistäminen

``` bash
python -m pip check
python manage.py check
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver 127.0.0.1:8000
```

Avaa selaimessa http://127.0.0.1:8000/ ja kirjaudu luomallasi käyttäjätunnuksella.

## Toiminnallinen testaus

Paikallinen manuaalinen testaus 27.11.2026: macOS Apple Silicon, Python 3.11.16 ja SQLite.

-   Django system check: 0 havaittua ongelmaa.
-   pip check: ei rikkinäisiä riippuvuuksia.
-   Kirjautuminen ja ajoneuvon tallennus onnistuvat.
-   Lainaus ja PDF-tositteen muodostaminen viivakoodeineen onnistuvat.
-   Manuaalinen palautus sulkee lainauksen (`palautettu=True`) ja päivittää palautusajan, kilometrilukeman ja kuntohuomiot tietokantaan.

Testissä käytettiin kuvitteellisia tietoja. Kilometrilukeman muutos 45 000 kilometristä 45 120 kilometriin vahvistettiin suoraan tietokannasta.

## Rajaukset ja tietosuoja

Tämä on opinto- ja portfoliohanke, ei tuotantovalmiiksi auditoitu järjestelmä. Fyysistä viivakoodinlukijaa, kaikkia virhetilanteita, samanaikaisia palautuksia tai kattavaa tietoturvaa ei ole testattu. Palautusaikakenttä sisältää ennen palautusta sovitun ajan ja palautuksen jälkeen toteutuneen ajan; erillistä historiakenttää ei ole.

Sovellus käsittelee henkilötunnuksia ja ajokorttitietoja. Käytä esittelyssä vain kuvitteellisia tietoja. Ennen tuotantokäyttöä tarvitaan tietosuojan, käyttöoikeuksien, syötteiden validoinnin ja riippuvuuksien tietoturvan arviointi sekä tuotantoasetukset.

Tämän repositorion tietokanta on SQLite. PostgreSQL- tai React-integraatiota ei ole vahvistettu tässä versiossa.

## Tekijä ja tausta

Claudio Valenzuela / CAUCOLabs. Rasekon ohjelmistokehityksen opintoprojekti. Alkuperäistä sovellusta on myöhemmin ylläpidetty paikallisen asennettavuuden ja manuaalisen palautuksen toimivuuden parantamiseksi.
