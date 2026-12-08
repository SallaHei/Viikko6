# Viikko6
Linux Administrator course

Tässä tehtävässä asensin Docker-konttialustan Pouta-virtuaalikoneelle (Ubuntu), käynnistin SearXNG-metahakukoneen kontissa ja ohjasin liikenteen siihen nginx-reverse proxyn kautta.

Linkit

SearXNG reverse proxyn kautta: http://193.166.24.7/salainenhakukone/
Kuvakaappaukset pdf tiedostoon tallennettuna (docker ps ja docker stats) web-palvelimella: http://193.166.24.7/viikko6/
Kuvakaappaukset myös tässä repossa PDF-tiedostoina

1. Dockerin asennus

Asensin Dockerin Dockerin virallisen apt-repositorion kautta.

Vaiheet pääpiirteissään:

Asennettiin tarvittavat työkalut: sudo apt install ca-certificates curl
Luotiin avainhakemisto: sudo install -m 0755 -d /etc/apt/keyrings
Ladattiin Dockerin GPG-avain tiedostoon /etc/apt/keyrings/docker.asc
Lisättiin repositorio tiedostoon /etc/apt/sources.list.d/docker.sources
sudo apt update ja Docker-pakettien asennus (docker-ce, docker-ce-cli, containerd.io, docker-buildx-plugin, docker-compose-plugin)
Testattiin: sudo docker run hello-world

Virheitä matkan varrella. Ensimmäisellä yrityksellä curl osoitti hakemistoon (.../linux/ubuntu) eikä tiedostoon (.../linux/ubuntu/gpg), eikä tulostetta tallennettu tiedostoon (-o). Siksi chmod valitti, ettei tiedostoa ole. Toisella kerralla komento toimi. Toinen virhe oli kirjoitusvirhe imagen nimessä (hello-word), jolloin Docker ei löytänyt imagea.

2. SearXNG-kontti

Imagen lataus:

bash
sudo docker pull docker.io/searxng/searxng:latest

Kontin käynnistys:

bash
cd ~/searxng
sudo docker run --name searxng -d \
  -p 127.0.0.1:8080:8080 \
  -v "$(pwd)/config/:/etc/searxng/" \
  -v "$(pwd)/data/:/var/cache/searxng/" \
  docker.io/searxng/searxng:latest

Valitsimet:

--name searxng antaa kontille nimen, jotta sitä on helppo hallita.
-d ajaa kontin taustalla.
-p 127.0.0.1:8080:8080 julkaisee kontin portin 8080 isäntäkoneen portissa 8080. Osoite 127.0.0.1 rajaa portin vain koneen sisäiseen käyttöön, joten kontti ei ole suoraan internetistä tavoitettavissa. Ainoa sisäänkäynti on nginx. Portin välityksestä vastaa Dockerin docker-proxy-prosessi, jonka näkee komennolla sudo ss -tlnp | grep 8080.
-v liittää isäntäkoneen hakemistot konttiin, jolloin asetukset ja välimuisti säilyvät, vaikka kontti poistettaisiin.
Käynnistyminen uudelleenkäynnistyksessä

Oletuksena kontin restart-sääntö on no, jolloin kontti ei käynnisty koneen käynnistyessä. Muutin säännön:

bash
sudo docker update --restart=always searxng

Tarkistus: sudo docker inspect searxng --format '{{.HostConfig.RestartPolicy.Name}}' tulostaa always. Testasin vielä sudo systemctl restart docker, ja kontti palasi itsestään. Myös nginx ja docker ovat enabled systemd:ssä.

3. Konttien tutkiminen
bash
sudo docker ps
sudo docker stats --no-stream
docker ps näyttää käynnissä olevat kontit, niiden imagen, tilan ja portit. Vanhat, lopettaneet kontit näkyvät vasta valitsimella -a.
docker stats näyttää kontin resurssinkäytön (CPU, muisti, verkko). --no-stream tulostaa yhden hetkellisen tilannekuvan, koska muuten komento päivittyy jatkuvasti.

Kuvakaappaukset ovat tässä repossa ja palvelimella osoitteessa http://193.166.24.7/viikko6/.

4. nginx reverse proxy

Lisäsin nginxin server-lohkoon (/etc/nginx/sites-available/default) seuraavan location-lohkon:

nginx
location /salainenhakukone/ {
    proxy_pass http://127.0.0.1:8080/;

    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Scheme $scheme;
    proxy_set_header X-Script-Name /salainenhakukone;
}

Muutokset testataan ennen käyttöönottoa:

bash
sudo nginx -t
sudo systemctl reload nginx
Mitä opin reverse proxysta
Kauttaviiva proxy_pass:ssa. Kun proxy_pass-rivillä on polkuosa (tässä pelkkä /), nginx korvaa location-polun alun sillä. Pyyntö /salainenhakukone/sivu saapuu kontille polkuna /sivu. Ilman polkuosaa nginx välittää koko polun sellaisenaan, ja SearXNG vastasi 404:llä.
/salainenhakukone ilman loppukauttaviivaa ohjautuu nginxin automaattisella 301-uudelleenohjauksella osoitteeseen /salainenhakukone/.
X-Script-Name. Ilman tätä otsikkoa SearXNG ei tiennyt olevansa alipolussa ja kirjoitti HTML:ään linkit muodossa /static/.... Selain haki tyylit ja skriptit palvelimen juuresta, ja nginx vastasi niihin 404:llä. Otsikko kertoo sovellukselle polun, jolloin linkit muodostuvat oikein (/salainenhakukone/static/...).
X-Real-IP ja X-Forwarded-For. Ilman näitä kontti näkisi kaikkien pyyntöjen tulevan osoitteesta 127.0.0.1, koska TCP-yhteyden muodostaa nginx eikä käyttäjä.
Selainvirhe. Konsolissa näkynyt virhe A listener indicated an asynchronous response... oli selaimen laajennuksen aiheuttama. Se katosi yksityisessä ikkunassa.
5. Tulos
http://193.166.24.7/salainenhakukone/ näyttää SearXNG:n, ja haku toimii.
Kontti, nginx ja Docker käynnistyvät automaattisesti koneen käynnistyessä.

Tehtävä B: DNS-nimi, HTTPS ja kaksi virtuaalista web-palvelinta

Tässä osassa liitin palvelimen DNS-nimeen, otin käyttöön HTTPS:n wildcard-varmenteella ja tein nginxiin kaksi virtual hostia, joilla on eri nimi, eri root-hakemisto ja eri sisältö.

Osoitteet

https://srv016.dyn.oulu.net
http://srv016.dyn.oulu.net
http://fip-193-166-24-7.kaj.poutavm.fi

Kummassakin sivustossa on linkki viikon 1 sivulle osoitteessa http://193.166.24.7/.

1. DNS-nimi

Varasin nimen srv016.dyn.oulu.net kurssin listalta ja yhdistin sen palvelimen julkiseen IP-osoitteeseen (193.166.24.7). 


Palvelin vastasi good 193.166.24.7, eli päivitys onnistui. Tarkistin nimen:

bash
getent hosts srv016.dyn.oulu.net
curl -I http://srv016.dyn.oulu.net

Toinen nimi on CSC:n valmiiksi antama fip-193-166-24-7.kaj.poutavm.fi. Sen sai komennolla getent hosts 193.166.24.7.

2. Wildcard-varmenne

Latasin kurssin wildcard-varmenteen, joka kattaa nimet *.dyn.oulu.net:

bash
curl -O https://tl.oamk.fi/cdos/dl/dyn.oulu.net-wildcard-cert.tar.gz
mkdir ~/cert
tar -xzf dyn.oulu.net-wildcard-cert.tar.gz -C ~/cert

Arkiston certs-hakemistossa oli kaksi tiedostoa:

dyn.oulu.net.pem sisältää varmenneketjun (4 varmennetta: palvelimen varmenne ja välivarmenteet). Nginx hyväksyy ketjun sellaisenaan, kunhan palvelimen oma varmenne on ensimmäisenä.
dyn.oulu.net.key on yksityinen avain.

Kopioin tiedostot hakemistoon /etc/nginx/ssl/ ja rajasin oikeudet:

bash
sudo mkdir -p /etc/nginx/ssl
sudo cp ~/cert/certs/* /etc/nginx/ssl/
sudo chown root:root /etc/nginx/ssl/dyn.oulu.net.*
sudo chmod 600 /etc/nginx/ssl/dyn.oulu.net.key
sudo chmod 644 /etc/nginx/ssl/dyn.oulu.net.pem


Varmistin, että avain ja varmenne kuuluvat yhteen, vertaamalla niiden julkisten avainten tiivisteitä (openssl ... | sha256sum). Tiivisteet olivat samat. Varmenne on voimassa 23.2.2027 asti. Poistin lopuksi väliaikaiset kopiot kotihakemistosta. Yksityinen avain ei ole tässä repossa.

3. Kaksi virtual hostia nginxissä

Tein kummallekin sivustolle oman hakemiston ja oman HTML-sivun:

bash
sudo mkdir -p /var/www/srv016 /var/www/fip

Sitten kaksi konfiguraatiotiedostoa hakemistoon /etc/nginx/sites-available/.

srv016 (HTTPS-sivusto, kuuntelee portteja 80 ja 443):

nginx
server {
    listen 80;
    listen 443 ssl;
    server_name srv016.dyn.oulu.net;

    ssl_certificate     /etc/nginx/ssl/dyn.oulu.net.pem;
    ssl_certificate_key /etc/nginx/ssl/dyn.oulu.net.key;

    root /var/www/srv016;
    index index.html;
}

fip (HTTP-sivusto, vain portti 80):

nginx
server {
    listen 80;
    server_name fip-193-166-24-7.kaj.poutavm.fi;

    root /var/www/fip;
    index index.html;
}

Otin lohkot käyttöön symbolisilla linkeillä ja lataasin asetukset:

bash
sudo ln -s /etc/nginx/sites-available/srv016 /etc/nginx/sites-enabled/
sudo ln -s /etc/nginx/sites-available/fip /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx

4. Palomuuri

Portti 443 piti avata kahdessa paikassa:

Poutan Security Group (default): ryhmässä oli valmiina säännöt porteille 80 ja 22. Lisäsin säännön, joka sallii saapuvan TCP-liikenteen porttiin 443 kaikista IPv4-osoitteista (0.0.0.0/0).
Koneen oma palomuuri (ufw): se on pois päältä (Status: inactive), joten siellä ei tarvinnut tehdä muutoksia.

Security Group suodattaa liikenteen pilvipalvelun puolella ennen kuin se pääsee koneelle, ja ufw suodattaa sen koneen sisällä. Liikenteen pitää päästä läpi kummastakin, jos molemmat ovat käytössä.

5. Testaus

Testasin omalta koneeltani:

bash
curl -I https://srv016.dyn.oulu.net            # 200 OK
curl http://srv016.dyn.oulu.net                # HTTPS-sivun HTML
curl http://fip-193-166-24-7.kaj.poutavm.fi    # HTTP-sivun HTML

HTTPS toimii ilman varmennevaroitusta, ja kummallakin nimellä näkyy eri sivu.

6. Palvelut pysyvät käynnissä

Nginx ja Docker ovat enabled systemd:ssä, ja SearXNG-kontin restart-sääntö on always. Käynnistin koneen uudelleen ja tarkistin, että kontti, nginx ja kaikki osoitteet toimivat sen jälkeen.

7. Tekoälyn käyttö

Jouduin tarkastamaan osan koodista clauden avulla, kun muutamaa kohtaa en saanut suoraan toimimaan. Käytin "opettavaa" moodia, niin etten saanut suoraa vastausta vaan opettavan tavan itse huomata virheet koodissa.
