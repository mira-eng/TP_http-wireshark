# Compte rendu de TP : Observer HTTP, du navigateur à Wireshark

**Auteur :** Bayo Madoussou Habiba
**Date :** 02/12/2026
**Matière :** Architectures et applications web

> Dans toutes les captures d'écran de ce document, les éléments demandés par le TP sont **entourés en vert**.

## Objectif

Observer le même échange HTTP à deux niveaux : dans le navigateur, qui montre les requêtes déjà décodées (onglet Réseau), puis dans Wireshark, qui montre les paquets circulant sur le réseau, couche par couche. Les échanges sont réalisés sur le serveur local `http://localhost`, en HTTP sans chiffrement, afin de les observer en clair. La dernière étape montre ce que change HTTPS.

## Environnement

| Élément | Valeur |
| --- | --- |
| Système | Windows 10 |
| Serveur web | Apache/2.4.58 (Win64) OpenSSL/3.1.3 PHP/8.2.12 (relevé dans l'en-tête `Server`) |
| Navigateur | Microsoft Edge 159 (outils de développement, onglet Réseau) |
| Éditeur | Visual Studio Code |
| Wireshark | Avec Npcap, capture sur l'interface *Adapter for loopback traffic capture* (boucle locale) |

## 0. Préparation des pages de test

Deux pages ont été créées dans le dossier `mondossier` du serveur local :

- `form.php` (équivalent du `formulaire.php` du TP) : page qui affiche un nom reçu en GET ou en POST, avec un formulaire pour chaque méthode ;
- `redirige.php` : page qui renvoie immédiatement vers `form.php` avec un en-tête `Location`.

Ces pages sont simples et écrites par nous-mêmes : on sait exactement ce qu'elles doivent produire, donc tout écart observé vient du réseau ou du serveur.

---

# Partie 1 : Observation dans le navigateur (onglet Réseau)

Les outils de développement (F12) sont ouverts sur l'onglet **Réseau**, avec **Conserver le journal** et **Désactiver le cache** cochés (visibles sur les captures).

## Étape 1 : une requête simple

![Requête GET simple de form.php](captures/01-etape1-get-simple.png)

*Figure 1 : requête `GET http://localhost/mondossier/form.php`, en-têtes généraux et en-têtes de réponse.*

**Tableau 1 : relevé de la requête simple**

| Élément à relever | Où le trouver | Valeur observée |
| --- | --- | --- |
| Méthode | En-têtes, ligne de requête | `GET` |
| URL complète | En-têtes | `http://localhost/mondossier/form.php` |
| Code de statut | En-têtes, ligne de statut | `200 OK` |
| Version de HTTP | En-têtes | `HTTP/1.1` (vu dans Wireshark : `GET /mondossier/form.php HTTP/1.1`) |
| `Host` | En-têtes de requête | `localhost` |
| `User-Agent` | En-têtes de requête | `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36 Edg/159.0.0.0` |
| `Content-Type` | En-têtes de réponse | `text/html; charset=UTF-8` |
| `Content-Length` | En-têtes de réponse | `385` |
| `Server` | En-têtes de réponse | `Apache/2.4.58 (Win64) OpenSSL/3.1.3 PHP/8.2.12` |
| Durée totale | Onglet Délais | `9 ms` |

*`Host` et `User-Agent` ont été relevés dans le flux TCP de Wireshark (étape 6 de la partie 3), le navigateur étant le même.*

**Interprétation :** la requête est traitée en 9 ms au total : le serveur est sur la même machine, il n'y a donc pas de latence réseau. La réponse fait 385 octets de HTML, annoncés par `Content-Length`. Le `Content-Type` indique au navigateur qu'il doit interpréter le contenu comme du HTML en UTF-8. L'en-tête `Server` révèle les versions d'Apache, d'OpenSSL et de PHP : en production, on masque cette information utile à un attaquant.

## Étape 2 : envoi en GET

Le nom `bayo` a été saisi dans le premier formulaire. La barre d'adresse devient `http://localhost/mondossier/form.php?nom=bayo` (visible sur la figure 2) : en GET, la donnée voyage **dans l'URL**, et arrive en PHP dans `$_GET['nom']`. La requête apparaît dans la liste sous le nom `form.php?nom=bayo`.

Conséquence : une URL est enregistrée dans l'historique, les favoris et les journaux du serveur, et peut être partagée. GET ne convient donc ni aux mots de passe ni aux données personnelles.

## Étape 3 : envoi en POST

Le nom `habiba` a été saisi dans le second formulaire (celui en POST).

![Requête POST : informations générales et en-têtes de réponse](captures/02-etape3-post-general.png)

*Figure 2 : requête POST, informations générales et en-têtes de réponse.*

![Requête POST : en-têtes de requête](captures/03-etape3-post-requete.png)

*Figure 3 : en-têtes de la requête POST.*

| Élément | Valeur observée |
| --- | --- |
| Méthode de requête | `POST` |
| URL de la demande | `http://localhost/mondossier/form.php?nom=bayo` |
| Code de statut | `200 OK` |
| Adresse distante | `[::1]:80` (IPv6 de la boucle locale, port 80) |
| `Content-Type` de la requête | `application/x-www-form-urlencoded` |
| `Content-Length` de la requête | `10` |
| `Host` | `localhost` |
| `Origin` | `http://localhost` |
| `Referer` | `http://localhost/mondossier/form.php?nom=bayo` |
| `Content-Type` de la réponse | `text/html; charset=UTF-8` |
| `Content-Length` de la réponse | `391` |

**Observations :**

- La méthode affichée est bien **POST** et le nom saisi (`habiba`) n'apparaît **pas** dans l'URL.
- L'URL contient pourtant `?nom=bayo`. Ce n'est pas le nom du POST : c'est le reste de l'envoi GET précédent. Le formulaire POST n'a pas d'attribut `action`, il envoie donc ses données vers l'adresse courante, paramètres compris.
- La page affiche « Bonjour habiba » et non « Bonjour bayo » : le code PHP lit `$_POST` avant `$_GET`, donc la valeur du corps de la requête l'emporte sur celle de l'URL.
- Le `Content-Length` de la requête vaut 10, ce qui correspond à la chaîne `nom=habiba` (10 caractères) : les données sont envoyées dans le **corps** de la requête, encodées en `application/x-www-form-urlencoded`.
- Au passage, l'en-tête `Referer` recopie l'URL précédente avec `?nom=bayo` : une donnée passée en GET fuit aussi par cet en-tête.

## Étape 4 : une erreur 404

![Erreur 404 sur absent.php](captures/04-etape4-erreur-404.png)

*Figure 4 : réponse 404 pour `http://localhost/mondossier/absent.php`.*

| Élément | Valeur observée |
| --- | --- |
| Méthode | `GET` |
| Code de statut | `404 Not Found` |
| `Content-Type` | `text/html; charset=iso-8859-1` |
| `Content-Length` | `295` |

- Le navigateur affiche « Not Found – The requested URL was not found on this server », suivi de la signature du serveur (`Apache/2.4.58 (Win64) OpenSSL/3.1.3 PHP/8.2.12 Server at localhost Port 80`).
- La console signale l'erreur : `GET http://localhost/mondossier/absent.php 404 (Not Found)`.
- Le `Content-Type` est en `iso-8859-1` alors que nos pages PHP sont en `UTF-8` : cette page d'erreur n'a pas été produite par notre code PHP mais par Apache lui-même.
- Un 404 signifie que le serveur fonctionne mais que la ressource demandée n'existe pas (faute dans le chemin ou fichier absent).

## Étape 5 : une redirection

![Première requête de la redirection : 302 Found](captures/05-etape5-redirection-302.png)

*Figure 5 : la requête vers `redirige.php` reçoit un code 302, suivie d'une seconde requête vers `form.php`.*

![En-tête Location de la réponse 302](captures/06-etape5-redirection-location.png)

*Figure 6 : l'en-tête `Location` de la réponse 302.*

| Élément | Valeur observée |
| --- | --- |
| Première requête | `GET http://localhost/mondossier/redirige.php` |
| Code de statut | `302 Found` |
| `Location` | `form.php` |
| `Content-Length` | `0` (aucun contenu dans la réponse) |
| Seconde requête | `GET form.php`, qui renvoie la page « Bonjour » avec les deux formulaires |

*Remarque : l'adresse saisie contenait un point final (`redirige.php.`), visible dans la liste des requêtes ; la redirection a fonctionné malgré cela.*

**Explication :** le serveur n'a pas renvoyé de page. Il a répondu 302 avec l'en-tête `Location: form.php`, ce qui signifie « va voir à cette adresse ». Le navigateur a alors effectué de lui-même une **nouvelle requête** vers `form.php`. Une redirection correspond donc à deux allers-retours, que l'on ne voit pas sans l'outil Réseau : l'utilisateur ne voit que la page finale.

## Étape 6 : le cache

![favicon.ico servi depuis le cache de disque](captures/07-etape6-cache-disque.png)

*Figure 7 : `favicon.ico` après avoir décoché « Désactiver le cache ».*

| Élément | Valeur observée |
| --- | --- |
| Case « Désactiver le cache » | Décochée |
| Code de statut | `200 OK (à partir du cache de disque)` |
| `Etag` | `"78ae-51affc7a4c400"` |
| `Last-Modified` | `Thu, 16 Jul 2015 15:32:32 GMT` |
| `Content-Length` | `30894` |

**Observations :** je n'ai pas obtenu de code `304` : le navigateur a servi `favicon.ico` **directement depuis son cache de disque**, sans interroger le serveur. En conséquence, aucun en-tête `If-Modified-Since` ou `If-None-Match` n'a été envoyé à relever. Le `304 Not Modified` n'apparaît que lorsque le navigateur interroge le serveur pour vérifier qu'une copie est encore valable ; ici, le navigateur a considéré sa copie comme utilisable (le fichier n'a pas changé depuis 2015).

Les en-têtes `Last-Modified` et `Etag` envoyés par le serveur (visibles aussi dans Wireshark, figure 21) sont justement ce qui permet cette revalidation. On comprend aussi pourquoi un fichier CSS modifié peut « ne pas changer » dans le navigateur : la copie en cache est réutilisée.

## Étape 7 : un vrai site

Site observé : `https://news.abidjan.net`.

![Site réel : colonne Protocole](captures/08-etape7-site-reel-protocoles.png)

*Figure 8 : onglet Réseau avec la colonne Protocole.*

![Site réel : liste des requêtes](captures/09-etape7-site-reel-requetes.png)

*Figure 9 : autre partie de la liste des requêtes du même site.*

| Mesure | Valeur observée |
| --- | --- |
| Nombre de requêtes | 34 |
| Volume transféré | 207 ko (626 ko de ressources) |
| Temps de chargement complet | `2,63 s` |
| Versions de HTTP | `h2` (majorité des requêtes) et `h3` (certains scripts et requêtes) |

**Observations :**

- Le chargement complet dure 2,63 s, contre 9 ms pour notre page locale : ici, les requêtes passent par Internet et chacune prend de quelques dizaines de millisecondes à plus d'une seconde (par exemple 96 ms, 318 ms, 980 ms ou 1,62 s selon les lignes de la figure 9).
- Une seule page affichée provoque 34 requêtes, contre 1 requête de 385 octets pour notre page locale : images, scripts, requêtes de publicité et de mesure d'audience sont chargés en plus.
- Le site utilise HTTP/2 (`h2`) et HTTP/3 (`h3`), pas HTTP/1.1 : plusieurs ressources circulent en même temps sur une seule connexion.
- Les codes vus sont 200 mais aussi 201 et 204 (« pas de contenu »).
- Deux requêtes `dna` apparaissent en rouge : la console indique `GET https://dnacdn.net/dna net::ERR_NAME_NOT_RESOLVED`. Le nom de domaine n'a pas pu être résolu en adresse IP, ce qui annonce l'étape DNS de la partie 3.

---

# Partie 2 : Installation de Wireshark

Wireshark a été installé avec Npcap, en cochant **Support loopback traffic**, ce qui permet de capturer les échanges avec `localhost` (interface *Adapter for loopback traffic capture*, visible dans le titre des fenêtres).

---

# Partie 3 : Capture et analyse avec Wireshark

## Étape 1 et 2 : interface et capture

L'interface de boucle locale a été choisie : les échanges avec `localhost` ne sortent jamais sur le Wi-Fi, ils passent par cette interface. La capture a été lancée, puis la page `http://localhost/mondossier/form.php` a été rechargée avec Ctrl+F5 (pour forcer une vraie requête sans cache), puis la capture a été arrêtée.

## Étape 3 : filtrer les échanges HTTP

![Filtre http](captures/10-wireshark-filtre-http.png)

*Figure 10 : filtre d'affichage `http` (6 paquets affichés sur 367).*

| N° | Info | Signification |
| --- | --- | --- |
| 201 | `GET /mondossier/form.php HTTP/1.1` | Requête de la page |
| 203 | `HTTP/1.1 200 OK (text/html)` | Réponse du serveur |
| 205 | `GET /favicon.ico HTTP/1.1` | Le navigateur demande l'icône du site |
| 207 | `HTTP/1.1 200 OK (image/x-icon)` | Réponse (31272 octets) |
| 209 | `GET /.well-known/appspecific/com.chrome.devtools.json` | Requête automatique des outils de développement |
| 211 | `HTTP/1.1 404 Not Found (text/html)` | Ce fichier n'existe pas sur le serveur |

Le TP annonce deux lignes (la requête et la réponse de la page). On en voit six car le navigateur envoie aussi deux requêtes automatiques, pour l'icône et pour les outils de développement.

## Étape 4 : lire les couches

Le paquet de la réponse (trame 203) et celui de la requête (trame 201) ont été analysés, couche par couche.

![Couche accès réseau](captures/11-wireshark-couche-acces-reseau.png)

*Figure 11 : couche Null/Loopback, famille IPv6 (24).*

![Couche Internet](captures/12-wireshark-couche-internet.png)

*Figure 12 : couche IPv6, source et destination `::1`.*

![Couche transport](captures/13-wireshark-couche-transport.png)

*Figure 13 : couche TCP, ports, numéros de séquence et drapeaux.*

![En-têtes HTTP de la réponse](captures/14-wireshark-http-en-tetes-reponse.png)

*Figure 14 : couche HTTP, en-têtes de la réponse et informations de liaison avec la requête.*

![Version et statut HTTP](captures/15-wireshark-http-version-statut.png)

*Figure 15 : `HTTP/1.1 200 OK` détaillé (version, code, phrase) et octets correspondants.*

**Tableau 2 : lecture des couches**

| Couche (cours, ch. 1.4) | Ligne dans Wireshark | Information relevée |
| --- | --- | --- |
| Accès réseau | `Null/Loopback` | Trame de type Null/Loopback (pas Ethernet), famille `IPv6 (24)` |
| Internet | `Internet Protocol Version 6` | Adresse source `::1`, adresse destination `::1` (boucle locale IPv6). Next Header : TCP (6), Hop Limit : 128, Payload Length : 660 |
| Transport | `Transmission Control Protocol` | Requête (trame 201) : port source `49951`, port destination `80`. Réponse (trame 203) : port source `80`, port destination `49951`, Seq 1, Ack 769, Len 640, drapeaux PSH, ACK |
| Application | `Hypertext Transfer Protocol` | Requête : `GET /mondossier/form.php HTTP/1.1`, avec les en-têtes `Host: localhost`, etc. Réponse : `HTTP/1.1 200 OK`, `Server: Apache/2.4.58 (Win64) OpenSSL/3.1.3 PHP/8.2.12`, `X-Powered-By: PHP/8.2.12`, `Content-Length: 385`, `Content-Type: text/html; charset=UTF-8` |

**Observations :**

- Chaque couche ajoute son en-tête autour de la précédente : Null/Loopback contient IPv6, qui contient TCP, qui contient HTTP.
- L'adresse est `::1` (IPv6) et non `127.0.0.1` : `localhost` est résolu en IPv6 ici. Cela correspond à l'« adresse distante » `[::1]:80` vue dans le navigateur.
- Le port 80 est celui d'Apache. Le port 49951 est un port temporaire choisi par le navigateur pour cette connexion.
- Wireshark relie la réponse à sa requête : `Request in frame: 201`, `Time since request: 2.555900 milliseconds`, `Full request URI: http://localhost/mondossier/form.php`.

![Octets en hexadécimal](captures/16-wireshark-requete-host-hexa.png)

*Figure 16 : en cliquant sur l'en-tête `Host`, les octets correspondants sont surlignés dans le panneau hexadécimal (octets 99 à 115).*

Le panneau du bas montre les mêmes octets en hexadécimal, avec leur lecture en ASCII à droite : HTTP est un protocole **texte**, que l'on peut lire directement (par exemple `48 54 54 50 2f 31 2e 31` donne `HTTP/1.1`).

## Étape 5 : la connexion TCP

![Poignée de main TCP](captures/17-wireshark-poignee-main-tcp.png)

*Figure 17 : filtre `tcp.port == 80`, trois paquets d'ouverture de connexion `[SYN]`, `[SYN, ACK]`, `[ACK]`.*

![Fermeture de la connexion](captures/18-wireshark-fermeture-fin-ack.png)

*Figure 18 : paquets `[FIN, ACK]` puis `[ACK]` qui ferment la connexion.*

**Schéma de la poignée de main TCP et de l'échange HTTP** (trames de la capture) :

```
   Client (navigateur)                          Serveur (Apache)
   ::1, port 56409                              ::1, port 80
         |                                            |
         |---------- [SYN]  Seq=0 ------------------->|  trame 155   Ouverture
         |<--------- [SYN, ACK]  Seq=0 Ack=1 ---------|  trame 156   de la
         |---------- [ACK]  Seq=1 Ack=1 ------------->|  trame 157   connexion
         |                                            |
         |---- GET /mondossier/form.php HTTP/1.1 ---->|  trame 161   Échange
         |<--------- [ACK]  Ack=769 ------------------|  trame 162   HTTP
         |<--------- HTTP/1.1 200 OK -----------------|  trame 163
         |---------- [ACK]  Ack=641 ----------------->|  trame 164
         |                                            |
         |          (connexion gardée ouverte)        |
         |                                            |
         |<--------- [FIN, ACK] ----------------------|  trame 221   Fermeture
         |---------- [ACK] -------------------------->|  trame 222
```

**Observations :**

- Les trois premiers paquets (`[SYN]`, `[SYN, ACK]`, `[ACK]`, trames 155 à 157) ouvrent la connexion **avant** la requête HTTP (trame 161).
- Le délai entre `[SYN]` et `[SYN, ACK]` est d'environ 0,09 ms : c'est la latence de la boucle locale, quasi nulle.
- Une seconde connexion (port 56410, trames 158 à 160) est ouverte juste après par le navigateur.
- Les `[FIN, ACK]` arrivent environ 5 secondes après le dernier échange (trame 180 à 19,54 s, trame 221 à 24,55 s). Cela correspond à `Keep-Alive: timeout=5` vu dans les en-têtes de réponse : le serveur ferme la connexion restée inactive.
- Grâce au **keep-alive**, la même connexion sert à la page puis à `favicon.ico` : on évite de refaire la poignée de main pour chaque ressource.

## Étape 6 : suivre le flux TCP

![Flux TCP : requête et réponse](captures/19-wireshark-flux-tcp-requete-reponse.png)

*Figure 19 : Clic droit > Suivre > Flux TCP (flux 76). La requête est en rouge, la réponse en bleu.*

![Flux TCP : suite](captures/20-wireshark-flux-tcp-favicon-requete.png)

*Figure 20 : suite du flux, la seconde requête (`GET /favicon.ico`) passe sur la même connexion.*

![Flux TCP : réponse du favicon](captures/21-wireshark-flux-tcp-favicon-reponse.png)

*Figure 21 : réponse du serveur pour `favicon.ico`, avec `Last-Modified`, `ETag` et `Keep-Alive: timeout=5, max=99`.*

**Comparaison avec l'outil Réseau du navigateur :**

| Point | Navigateur (partie 1) | Flux TCP Wireshark |
| --- | --- | --- |
| Statut et en-têtes principaux | `200 OK`, `Content-Type`, `Content-Length: 385`, `Server` | Identiques |
| Contenu de la page | Onglet Réponse, mis en forme | Code HTML brut, octet par octet (`<h1>Bonjour </h1>`, nom vide) |
| En-têtes de requête | Liste choisie par l'outil | Tous les en-têtes réellement envoyés, dans leur ordre, dont `sec-ch-ua`, `Sec-Fetch-*`, `Upgrade-Insecure-Requests` |
| `Cache-Control` / `Pragma` | Visibles avec « Désactiver le cache » | `Pragma: no-cache` et `Cache-Control: no-cache` envoyés dans la requête |
| Keep-alive | Non détaillé | `Keep-Alive: timeout=5, max=100`, puis `max=99` pour la seconde réponse |

Wireshark indique pour ce flux « 3 client pkt(s), 3 server pkt(s), 5 turn(s) » pour une conversation de 34 ko : la même connexion TCP transporte plusieurs requêtes (la page, l'icône, puis la requête automatique des outils de développement). Aucun en-tête `Cookie` n'apparaît dans les requêtes.

## Étape 7 : voir un formulaire passer en POST

![Formulaire POST dans Wireshark](captures/22-wireshark-post-formulaire.png)

*Figure 22 : filtre `http.request.method == "POST"`, section *HTML Form URL Encoded* dépliée.*

| Élément | Valeur observée |
| --- | --- |
| Paquet | Trame 222 : `POST /mondossier/form.php HTTP/1.1 (application/x-www-form-urlencoded)` |
| Ports TCP | Source `58618`, destination `80`, Len 925 |
| Section Wireshark | `HTML Form URL Encoded: application/x-www-form-urlencoded` |
| Donnée transmise | `Form item: "nom" = "bayo"` |

*Remarque : ce POST (nom `bayo`, `Content-Length: 8`) provient d'un essai distinct de celui de la partie 1 (nom `habiba`, `Content-Length: 10`). Les valeurs diffèrent, mais le principe est identique : la donnée est dans le corps de la requête et la longueur annoncée correspond à la chaîne `nom=...`.*

Le nom saisi apparaît **en clair** dans la capture, et le `Content-Length: 8` visible en hexadécimal correspond à `nom=bayo` (8 caractères). Un mot de passe envoyé de cette façon serait lisible par quiconque capture le trafic : c'est la raison d'être de HTTPS.

## Étape 8 : la résolution DNS

Capture réalisée sur l'interface Wi-Fi, sans filtre de capture, pendant la commande `nslookup www.wikipedia.org`.

![Filtre dns dans Wireshark](captures/23-wireshark-dns.png)

*Figure 23 : filtre `dns` (62 paquets affichés sur 1463), requêtes `Standard query` et réponses.*

![Résultat de nslookup](captures/24-nslookup.png)

*Figure 24 : résultat de `nslookup www.wikipedia.org`.*

| Élément | Valeur observée |
| --- | --- |
| Interface de capture | Wi-Fi |
| Machine (source des requêtes) | `192.168.1.20` |
| Serveur DNS interrogé | `192.168.1.254` (c'est aussi le serveur affiché par `nslookup` : `La_Fibre_Orange.Home`) |
| Couches d'une requête (trame 380) | Ethernet II, IPv4, UDP (port source `61359`, port destination `53`), Domain Name System (query) |
| Types de requêtes vus | `A` (adresse IPv4), `AAAA` (adresse IPv6), `HTTPS` |
| Exemple de réponse (trame 492) | `A roxy.azurefd.net CNAME roxy.trafficmanager.net A 104.212.67.120` |
| Résultat de `nslookup` | `dyna.wikimedia.org`, alias `www.wikipedia.org`, adresses `185.15.59.224` (IPv4) et `2a02:ec80:300:ed1a::1` (IPv6) |

**Observations :**

- DNS utilise **UDP sur le port 53**, contrairement à HTTP qui utilise TCP.
- Pour un même nom, la machine envoie deux requêtes, `A` et `AAAA`, ce qui correspond aux deux adresses (IPv4 et IPv6) affichées par `nslookup`.
- `nslookup` indique « Réponse ne faisant pas autorité » : la réponse vient du serveur de la box, qui l'a obtenue ailleurs ou la garde en mémoire.
- `nslookup` a affiché deux messages `DNS request timed out` (délai de 2 secondes) avant la réponse finale.
- La capture montre aussi que le DNS est lisible en clair : n'importe qui sur le réseau voit les noms de domaine demandés.
- *Remarque : la requête précise `Standard query A www.wikipedia.org` n'est pas visible sur la capture jointe, qui montre d'autres requêtes de la machine (Microsoft, Azure, Spotify). La comparaison porte donc sur la structure des requêtes et sur le serveur interrogé.*

## Étape 9 : ce que change HTTPS

![Filtre tls](captures/25-wireshark-tls.png)

*Figure 25 : filtre `tls`, avec des `Client Hello` portant le nom du site (SNI), des `Server Hello` et des `Application Data`.*

![Détail d'un Client Hello](captures/26-wireshark-tls-client-hello.png)

*Figure 26 : détail d'un `Client Hello` (couche Transport Layer Security).*

**Ce qui reste visible :**

- Le **nom du site** dans le `Client Hello` : `Client Hello (SNI=assets.msn.com)` et `Client Hello (SNI=sb.scorecardresearch.com)`.
- Les adresses IP source et destination (en IPv6 ici) et le port TCP 443.
- Les paramètres de la négociation TLS : version (`TLS 1.2 (0x0303)` dans le `Client Hello`, paquets en `TLSv1.3`), identifiant de session, liste de 16 suites de chiffrement, puis `Server Hello` et `Change Cipher Spec`.
- La taille et le moment des paquets (par exemple 1006, 538 ou 465 octets pour des `Application Data`).
- Des paquets `QUIC` (HTTP/3) apparaissent aussi avec le filtre `tls`.

**Ce qui est caché :** les paquets `Application Data` ne montrent que leur taille : le contenu est chiffré et illisible, y compris dans le panneau hexadécimal (octets aléatoires, sans texte lisible, contrairement à HTTP). On ne voit ni l'URL complète, ni les en-têtes, ni les données des formulaires, ni la réponse.

*Remarque : sur la capture jointe, les connexions affichées concernent notamment `assets.msn.com` et `sb.scorecardresearch.com`, et non `fr.wikipedia.org`.*

## Étape 10 : enregistrer la capture

La capture est enregistrée au format `.pcapng` (`captures/tp2-http.pcapng`) et ajoutée au dépôt.

---

# Questions de cours

> Pour chaque question, la **réponse correcte** est repérée par ✅ et, sur la capture associée, la zone qui la prouve est **colorée en vert**.

## Question 1. Pourquoi dit-on que HTTP est sans état ? Qu'est-ce qui permet malgré tout au serveur de reconnaître un visiteur ?

> ✅ **Réponse :** HTTP est sans état car **chaque requête est indépendante** : le serveur ne garde aucune mémoire de la requête précédente. Pour reconnaître un visiteur, on utilise un **cookie de session** : le serveur envoie un identifiant avec `Set-Cookie`, et le navigateur le renvoie à chaque requête dans l'en-tête `Cookie` (par exemple `PHPSESSID` en PHP). Un jeton dans l'en-tête `Authorization` ou dans l'URL permet la même chose.

La requête contient tout ce dont le serveur a besoin (méthode, chemin, `Host`, `User-Agent`...), et réutiliser la même connexion TCP (keep-alive) ne crée pas de mémoire côté HTTP. Dans nos captures, **aucun en-tête `Cookie` n'est envoyé** : le serveur ne peut donc pas reconnaître le visiteur.

![Q1 : requête complète sans en-tête Cookie](captures/q1-sans-etat-aucun-cookie.png)

*Figure Q1 : en vert, tous les en-têtes de la requête (flux TCP) : aucun ne s'appelle `Cookie`.*

## Question 2. Où se trouvent les données d'un formulaire envoyé en GET ? en POST ? L'une des deux est-elle sûre sans HTTPS ?

> ✅ **Réponse :** en **GET**, les données sont **dans l'URL** (`?nom=bayo`). En **POST**, elles sont **dans le corps** de la requête (`application/x-www-form-urlencoded`). **Aucune des deux n'est sûre sans HTTPS** : seul HTTPS chiffre les deux.

- **GET :** l'URL est visible dans la barre d'adresse, l'historique, les journaux du serveur et l'en-tête `Referer` (figures 2 et 3).
- **POST :** le corps est annoncé par `Content-Length: 10` (figure 3). Wireshark le montre **en clair** : `"nom" = "bayo"`.
- POST évite seulement de laisser la donnée dans l'URL, l'historique et les journaux, mais un mot de passe en POST sans HTTPS reste lisible par quiconque capture le trafic.

![Q2 : GET, donnée dans l'URL](captures/q2-get-url.png)

*Figure Q2a : en vert, la donnée `?nom=bayo` dans l'URL (GET).*

![Q2 : POST, donnée dans le corps](captures/q2-post-corps.png)

*Figure Q2b : en vert, la donnée `"nom" = "bayo"` dans le corps de la requête POST, lisible en clair.*

## Question 3. Que contient la réponse à une requête `HEAD` ? (Tester avec `curl -I`.)

> ✅ **Réponse :** la **ligne de statut et les en-têtes**, comme pour un `GET`, mais **sans le corps** de la page.

Elle sert à vérifier qu'une ressource existe, connaître son type, sa taille ou sa date de modification (`Content-Type`, `Content-Length`, `Last-Modified`, `Etag`) sans la télécharger.

**Test réalisé :** `curl.exe -I http://localhost/mondossier/form.php`

![Q3 : réponse à une requête HEAD](captures/q3-head-curl.png)

*Figure Q3 : en vert, la commande `curl -I` (requête `HEAD`) et la réponse : ligne de statut et en-têtes, puis rien (aucun corps).*

**Observations :**

- La réponse contient la ligne `HTTP/1.1 200 OK` et les en-têtes `Date`, `Server`, `X-Powered-By` et `Content-Type: text/html; charset=UTF-8`, puis s'arrête : **aucune page HTML** n'est renvoyée, alors qu'un `GET` renvoie les 385 octets de la page.
- L'en-tête `Content-Length`, présent dans la réponse au `GET` (`385`), n'apparaît pas ici : pour une page générée par PHP, le serveur ne l'annonce pas forcément en réponse à `HEAD`.
- L'option `-I` de `curl` envoie une requête `HEAD` (et non `GET`) et n'affiche que les en-têtes.
- *Remarque : la capture ne montre que la commande réussie ; une première tentative avec une faute de frappe (`rl.exe`) a été écartée de l'image.*

## Question 4. Combien de paquets faut-il pour ouvrir une connexion TCP ? À quoi sert chacun ?

> ✅ **Réponse :** **trois paquets** (poignée de main en trois temps) : `[SYN]` (le client demande l'ouverture), `[SYN, ACK]` (le serveur accepte), `[ACK]` (le client confirme).

1. `[SYN]` : le client demande l'ouverture et propose son numéro de séquence initial (ici `Seq=0`) et des options (`MSS=65475`, `WS=256`, `SACK_PERM`).
2. `[SYN, ACK]` : le serveur accepte, confirme le numéro du client (`Ack=1`) et envoie le sien.
3. `[ACK]` : le client confirme à son tour (`Seq=1 Ack=1`) ; la connexion est établie et HTTP peut commencer.

Ces trois messages synchronisent les numéros de séquence dans les deux sens et vérifient que chaque côté peut émettre et recevoir.

![Q4 : les trois paquets de la poignée de main](captures/q4-poignee-3-paquets.png)

*Figure Q4 : en vert, les trois paquets `[SYN]`, `[SYN, ACK]`, `[ACK]` (trames 155 à 157).*

## Question 5. Quelles informations Wireshark montre-t-il pour un site en HTTPS, et lesquelles cache-t-il ?

> ✅ **Réponse :** Wireshark **montre** les adresses IP, le port 443, la poignée de main TCP, la négociation TLS (dont le **nom du site** dans le `Client Hello`), la taille et le moment des paquets. Il **cache** l'URL complète, les en-têtes (cookies), les données de formulaire et le contenu des réponses, chiffrés dans les paquets `Application Data`.

- **Visible :** `Client Hello (SNI=assets.msn.com)`, `Server Hello`, `Change Cipher Spec`, versions et suites de chiffrement (figures 25 et 26), et les requêtes DNS associées.
- **Caché :** tout le contenu HTTP, qui n'apparaît que comme `Application Data` illisible.

![Q5 : ce que HTTPS montre et cache](captures/q5-https-visible-et-chiffre.png)

*Figure Q5 : en vert en bas, les lignes `Client Hello` / `Server Hello` où le nom du site reste visible (SNI) ; en vert en haut, les paquets `Application Data` dont le contenu est chiffré.*

---

# Synthèse : navigateur et Wireshark

Les deux outils observent le même échange, à deux niveaux différents.

| Aspect | Outil Réseau du navigateur | Wireshark |
| --- | --- | --- |
| Point de vue | Requêtes déjà décodées, une ligne par ressource | Paquets bruts, couche par couche (Null/Loopback, IPv6, TCP, HTTP) |
| Méthode, statut, en-têtes | Lisibles directement (`POST`, `404`, `302`, `Location`) | Les mêmes informations, lues dans le texte de la requête et de la réponse (`GET ... HTTP/1.1`, `HTTP/1.1 200 OK`) |
| Réseau (IP, ports, TCP) | Seulement l'adresse distante (`[::1]:80`) | Adresses `::1`, ports `49951` → `80`, numéros `Seq`/`Ack`, drapeaux, poignée de main et fermeture (`FIN`) |
| Corps d'un POST | Onglet Charge utile, `Content-Length: 10` | Section *HTML Form URL Encoded* : `"nom" = "bayo"`, lisible en clair |
| Cache | Affiche « 200 OK (à partir du cache de disque) » | Ne voit rien passer pour une ressource servie par le cache, puisqu'aucune requête n'est envoyée |
| DNS | Signale seulement l'échec (`ERR_NAME_NOT_RESOLVED` dans la console) | Montre les requêtes UDP port 53 (`A`, `AAAA`) et leurs réponses |
| HTTPS | Montre le contenu déchiffré (statuts, en-têtes, `h2`/`h3`) | Ne montre que la négociation TLS (nom du site en SNI, tailles) ; le contenu reste chiffré |
| Usage | Déboguer l'application : statuts, redirections, cache, nombre de requêtes | Comprendre le réseau : connexions, DNS, TLS, données qui circulent en clair |

---

# Conclusion

Le navigateur et Wireshark montrent le même échange avec des niveaux de détail différents : l'onglet Réseau présente les requêtes décodées et leur effet (statuts, redirection, cache), alors que Wireshark montre les couches et les octets réellement transmis (IPv6, TCP, poignée de main, DNS). Sans chiffrement, tout est lisible, y compris les données d'un formulaire POST. Avec HTTPS, seuls le nom du site, les adresses et les tailles restent visibles : pour déboguer une application en HTTPS, on revient donc aux outils du navigateur.

## Fichiers du dépôt

```bash
git add form.php redirige.php captures/ compte-rendu-monitoring-httpd.md
git commit -m "TP : observation de HTTP (navigateur et Wireshark)"
git push
```

Le dossier `captures/` contient les captures d'écran de ce compte rendu et la capture Wireshark `tp2-http.pcapng`.
