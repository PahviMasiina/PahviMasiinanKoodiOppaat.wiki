# Perustietoa ohjelmoinnista
Tässä kerron ohjelmoinnin perusteista, ehkä vähän "mutkat suoraksi"-tyyliin, mutta ei tämä mitään valehtelua ole.
## Mitä tietokone ymmärtää
Tietokone on "tyhmä", tietokone ei tee mitään, jos sille ei anna käskyjä. Mutta mitäs nämä käskyt sitten ovat? No, ne käskyt ovat tietokoneelle annettavia ohjeita, jotka kertovat, että mitä tietokoneen tulisi tehdä. Tietokone ymmärtää vain yksinkertaisia käskyjä, jotka koostuvat vain ykkösistä ja nollista (binääriluvuista), kuten esimerkiksi `0101010`, joka tarkoittaa numeroa 42 (binääriluvut käännetään melkein aina samalla tavalla, joten tuo on lähes laitteesta riippumatta 42), tai sitten se voi tarkoittaa vaikka käskyä "laske yhteen", jolloin tietokone laskee yhteen kaksi lukua muistista, esimerkiksi a ja b.
## Voi ei, tarvitseeko minun naputella ykkösia ja nollia?
Ei. Ei tarvitse. Tietokoneelle on olemassa ohjelmia, jolla esimerkiksi ohjelmointikielellä kirjoitettu ohjelma muutetaan konekieleksi, binääriluvuista koostuvien käskyjen tapaiselle kielelle, joka taasen käännetään binääriluvuiksi ja sitten halutessaan suoritetaan.
## Ohjelmien toiminta yksinkertaistettuna
Tietokone suorittaa käskyjä, jotka sille annetaan. Pseudokielellä seuraava ohjelma voisi olla yksinkertainen hissin ohjelma:`odota_kunnes(nappi_painetu) ==> liikuta(napin_arvo)` Tietokonelle ohjelmien tekeminen on yksinkertaistaen ohjeiden pilkkomista pienemmiksi palasiksi ja näiden ohjeiden syöttämistä tietokoneelle.
## Tietokoneohjelmien kolme "valmistustapaa"
### 1. Kääntäminen
Yleisin ja mielestäni paras suoritustapa on suorittaa ohjelma binääritiedostona. Ohjelma luodaan koodista yksinkertaisesti kääntämällä koodi binääriksi. Koodin kääntäminen binääriksi vie kohtalaisen määrän aikaa, mutta vastapainona suorituskyky on hyvä. Esimerkkikielenä C++.
### 2. Tulkkaaminen
Tulkkaamisessa ajo-ohjelma ajaa koodin rivi kerrallaan, tässä kestää vähemmän kuin kääntämiseseen + suoritukseseen kuluva aika yhteensä, mutta enemmän kuin suorituksessa kuluva aika, joten tämä on hitain tapa suorittaa ohjelma. Esimerkkikielenä Python.
### 3. Virtuaalikoneessa ajaminen
Tässä metodissa koodi käännestään ensin "pseudobinääritiedostoksi", joka sitten ajetaan virtuaalikoneessa, tulkaamisen tavoin. Tämä on hitaampi kuin binääritiedoston suorittaminen, mutta nopeampi kuin tulkkaaminen. Esimerkkikielenä Java.
Seuraava: [==>](https://github.com/PahviMasiina/PahviMasiinanKoodiOppaat/wiki/OhjelmointikieltenVertailu)