# Les fonctions

| Fonction | Rôle |
|---|---|
| `OnOrder(nom, fonction)` | déclare un ordre. Kiwibi ne propose que les ordres déclarés, dans cet ordre |
| `Start(code, version)` | se connecte, puis se reconnecte seul après une coupure. `version` est celle de votre programme, sous la forme `1.2.0` : voir [Les versions](Contrat#les-versions-070) |
| `Stop()` | annonce le départ, puis coupe la liaison. À appeler aussi avant un redémarrage voulu |
| `IsConnected()` | dit si la carte est reliée en ce moment |
| `Measure(valeurs)` | envoie des nombres |
| `Report(nom, données)` | signale un événement ; les données sont facultatives |
| `SendPhoto(id, heure, nom, données, image, taille)` | envoie un événement et sa photo JPEG, de 256 Ko au plus |
| `OnPhotoAnswered(fonction)` | dit si une photo a été rangée ou refusée |
| `SetState(valeurs)` | annonce l'état des actionneurs et des réglages. N'envoie rien si rien n'a changé |
| `Describe(modèle, nom, fabricant)` | publie le [contrat](Contrat) de la carte |
| `SetCategory(catégorie)` | donne le rôle principal de la carte, pour son [icône](Contrat#la-catégorie-060) |
| `SetLanguage(langue)`, `Translate(langue, textes)` | la langue des textes de la carte, et leurs [traductions](Contrat#les-langues-080) |
| `OnOrder(nom, description, fonction)` | déclare un ordre et le décrit à Kiwibi |
| `DescribeMeasure(…)`, `DescribeEvent(…)` | décrit une mesure ou un événement qui n'est pas au catalogue |
| `DescribeElementKind(…)`, `OnElementOrder(…)` | décrit une sorte d'[élément](Contrat#des-objets-derrière-la-carte--les-éléments-050) (une ampoule) et ses ordres |
| `SetElements(liste)` | annonce la liste des éléments et leur état |
| `kiwibi::WatchConnection()` | écoute le Wi-Fi pour savoir [pourquoi la carte ne se connecte pas](Contrat#pourquoi-la-carte-na-pas-pu-se-connecter-0100) ; avant le Wi-Fi |
| `kiwibi::LastConnectionError()` | la dernière erreur de connexion, à montrer sur la carte |
| `Reply(ordre, résultat)` | répond à un ordre d'élément dont la fonction a rendu `Later()` |

### Les noms

Les noms ci-dessous sont ceux du catalogue de Kiwibi, son vocabulaire commun, où chaque grandeur a son unité : elle n'est donc jamais envoyée. Pour tout le reste, la carte [se décrit elle-même](Contrat).

- **Mesures** : `temperature` (°C), `humidity` (%), `pressure` (hPa), `light` (lux), `sound` (dB), `gas_resistance` (Ω), `gas_level` (%), `chip_temperature` (°C), `storage_free` (%), `battery` (%, de 0 à 100), `battery_voltage` (V).
- **Événements** : `motion`, `gas_alarm`, `window_open`, `air_poor`, `moved`, `person`, `snapshot`.
- **Ordres** : `notify`, `drawing`, `switch`, `reboot`, `shutdown`, `ask`, et des réglages comme `volume`, `brightness` ou `alarm`.

Deux capteurs de la même grandeur sur une carte se distinguent par un point : `temperature.outside`. En ajouter au catalogue ne demande pas de modifier ce composant.

Depuis la 0.6.0, `kiwibi/Vocabulary.h` (inclus par `Client.h`) les donne en constantes : `kiwibi::Measure::Temperature`, `kiwibi::Event::Motion`… Une faute de frappe ne compile pas. Un nom ajouté à Kiwibi après cette version s'écrit en toutes lettres.

### Les réglages

Un réglage est un ordre dont la carte annonce la valeur :

- un seul paramètre : la valeur porte le nom de l'ordre, `volume` → `40` ;
- plusieurs : le nom de l'ordre, puis celui du paramètre, `alarm_time` → `07:30`.

Les valeurs sont du texte : `on` ou `off`, un nombre, une heure `07:30`, ou des jours `135` pour lundi, mercredi et vendredi.

Appelez `SetState` aussi quand le réglage change sur la carte elle-même : Kiwibi montre toujours ce que la carte annonce.

### À savoir

- `Start`, `Stop`, `Measure`, `Report` et `SendPhoto` s'appellent depuis une seule et même tâche. `SetState` peut aussi l'être depuis la fonction d'un ordre.
- La fonction d'un ordre s'exécute dans la tâche du client MQTT : elle doit rendre la main vite, et protéger ce qu'elle partage avec le reste du programme.
- Pour `reboot`, notez la demande et redémarrez un peu plus tard, afin que la réponse ait le temps de partir.
- Mettez la carte à l'heure (SNTP) : sinon, Kiwibi prend l'heure de réception, et la carte ne peut pas écarter un ordre trop ancien.
