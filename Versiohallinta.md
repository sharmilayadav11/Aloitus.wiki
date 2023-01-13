# Verdiohallinnan Käsitteet
Git-versiohallinnasto ei ole verallisia suomenkielisiä termejä. Seuraavassa taulukossa on keskeiset termit ja niiden selitykset.
| Termi | Selitys|
|---|---|
Git | Versiohallinta ohjelmisto, jonka komentoihin Github:n toiminta perustuu
Repository | Paikka, johon ohjelmakoodi on tallennettu ja joka tukee versiohallintaa -> Repository
Local repository | Omassa koneessa olveva kansio, jonka sisällöstä tehdään versioita
Remote repository | Pilvipalveluun, esim. Github-sivustoon, luotu etärepositorio
Origin | Etärepository, josta ohjelmakoodi on alunperin kopioitu-> Github
Stage | Siirtää ohjelmakoodia Versionhallintaan
Commit | Vahvistaa koodiin tehdyt muutokset uudeksi versioksi
Push | Siirtää vahvistetut muutokset etärepositorioon
Fetch | Selvittää onko etärepositorioon tehty muutoksia
Pull | Tallentaa etärepositorion muutokset paikalliseen repositorioon
Branch | Haara, esim. master (valmis koodi), development (työstettävä koodi)
Merge | Haaran koodin lisääminen tiseen haaraan
Clone | Kloonous, tehdään etärepositoriosta paikallinen repositorio
Fork | Toisen omistajan repositoriosta omaan käyttöön tehty klooni

1. Avaa tiedoston katselua varten
2. Kumoa tiedostoon tehdyt muutokset
3. Lisää tietosto versiohallintaan (ei tee vielä uutta versiota)
4. Muutoksen typpi: Mitä teidostolle on tapahtunut
5. Puunäkymä:mitkätiedosto ja missä
6. Uuden version luominen : _commit_ vaatii selityksen kirjoittamisen
7. Päivitys: Tarkistaa muutokset _fetch 
6. Yhteenvetoteksti versiosta: ** Pakollinen** tietoo uuta versiota luotaessa!
9. Commit- painike, toimii kuten 6



![Periaatekaavio versiohallintaan](https://github.com/sharmilayadav11/Aloitus/blob/main/Docs/Pictures/Versiohallinta.drawio.png)

![image](https://user-images.githubusercontent.com/122268263/212317770-7c214660-49a9-4eab-8960-0e8001927c8e.png)


1. Tiedostohallinta: tiedostojen ja kansioiden lisääminen. Normaali koodin editointi tehdään täällä.
2. Versiohallinta: Tiedostojen siirto versiohallintaan ja uusien versioiden luonti.
3. Debuggaustila: Virheiden haku ja muuttujien valvonta
4. Laajennusten hallinta: Lisääminen, konfigurointi ja päivittäminen
5. Laajennusten hallinta: Lisäosien lisääminen, konfigurointi ja päivittäminen.
6. Testaustila: Testien suorittaminen ja testitulosten katselu.
7. 6 Talllentamattoman muutoksen symboli, 'ctrl' + 's' tallentaa muutoksen, 'cltr' +'k'+'s' kaikki muuttuneet tiedostot
7. Ohjelman suoritus: Suorittaa aktiivisessa ikkunanssa olevan ohjelmakoodin
8. Ikkunann jako: Tekee uusia


#
9.Commit-
### Muutoksen tyypit
Edellisen kuvan kohdassa 4 näkyy kirjain , jonka perusteella nähdään, mitä tiedostolle on tapahtunut. kirjaintenselitykset ilmenevät seuraavasta tauluksota

| Kirjain | Merkitys|
|---|---|
U | Untracked uusi tiedosto, jota ei ole vielä viety versiohallintaan
A | Added uusi tiedosto, jola on viety versiohallintaaan
M | Modified tiedostoa on muokattu edellisen tallennuksen jälkeen
D | Delete, teidosto on poistettu version tallennuksen jälkeen
