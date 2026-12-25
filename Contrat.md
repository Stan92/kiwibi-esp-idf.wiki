# Décrire sa carte : le contrat

Sans contrat, Kiwibi ne connaît d'une carte que des noms : il faut que leur description soit déjà dans son catalogue. Avec un contrat, **la carte se décrit elle-même**, et Kiwibi construit sa page à partir de cette description : le modèle, les mesures avec leur unité, et pour chaque ordre le bouton, le curseur, la liste ou le formulaire qui convient. Personne n'a rien à ajouter à Kiwibi.

```cpp
// Le modèle. C'est cet appel qui fait publier le contrat.
kiwibi.Describe("desk_lamp", "Lampe de bureau", "Atelier");

// Une mesure et un événement propres à cette carte.
kiwibi.DescribeMeasure({"glow", "Éclat", "lm", 0});          // code, nom, unité, décimales
kiwibi.DescribeEvent({"knocked", "Lampe renversée", true});  // true : montré comme un problème

// Un ordre et sa description : son nom, ses paramètres, son groupe.
kiwibi.OnOrder("glow_level", {"Intensité", {kiwibi::Number("value", 1, 100, "%")}, "Lumière"},
               [](const kiwibi::Fields& data) {
                   lampe.Regler(atoi(data.at("value").c_str()));
                   kiwibi.SetState({{"glow_level", data.at("value")}});   // un réglage : la carte annonce sa valeur
                   return kiwibi::Done();
               });
kiwibi.OnOrder("mood", {"Ambiance", {kiwibi::Choose("value", {{"warm", "Chaude"}, {"cold", "Froide"}})}, "Lumière"}, …);
kiwibi.OnOrder("blink", {"Clignoter", {}, "Lumière", "La lampe va clignoter."}, …);   // sans paramètre : un bouton

kiwibi.Start(code, "1.0.0");
```

Tout se déclare avant `Start`. Le contrat est publié à chaque connexion ; Kiwibi ne le relit que s'il a changé.

### Les paramètres d'un ordre

| Fonction | Ce que Kiwibi affiche | Ce que la carte reçoit |
|---|---|---|
| `Switch(code)` | une bascule | `on` ou `off` |
| `Number(code, min, max, unité)` | un champ borné | un nombre, en texte : `40` |
| `Choose(code, choix)` | des boutons ou une liste, 20 choix au plus | le code du choix |
| `ChooseFrom(code, réglage)` | une liste dont la carte annonce elle-même les choix, un par ligne, dans ce réglage (`SetState`) | le choix |
| `Text(code, longueur)` | un champ de saisie | le texte |
| `Time(code)` | un sélecteur d'heure | `07:30` |
| `Days(code)` | les jours de la semaine | `135` : lundi, mercredi, vendredi |
| `Color(code)` | un rond de couleur et un sélecteur (0.5.0) | `ff8800`, à pleine intensité |
| `Of(sorte, code)` | une sorte plus récente que ce composant. Un Kiwibi qui ne la connaît pas montre un champ de texte | selon la sorte |

Chaque paramètre accepte `.Named("Heure")`, pour un nom différent de celui de l'ordre, `.Optional()`, et `.Confidential()` (voir plus bas).

Un ordre a aussi, dans cet ordre : un **groupe** (les ordres d'un même groupe sont montrés dans une même carte), un **avertissement** à confirmer avant l'envoi, une **durée de validité** en secondes (30 par défaut : une lampe ne doit pas s'allumer une heure après), et le droit d'être **renvoyé** au retour de la carte s'il est resté sans réponse (à ne pas donner à un redémarrage). Sa description, `about`, se remplit à part : `info.about = "…";`.

### Descriptions et données confidentielles (0.4.0)

Kiwibi peut confier les données d'un compte à un service d'IA (son assistant, son bulletin, l'application d'IA que l'utilisateur relie à son compte). Deux champs facultatifs disent à Kiwibi comment traiter celles de votre carte :

```cpp
// « about » : ce qui est mesuré, en une phrase.
kiwibi.DescribeMeasure({"gas", "Gaz", "kΩ", 0, "Résistance du capteur : plus elle est haute, plus l'air est propre."});
// « confidential » : ne va à aucun service d'IA.
kiwibi.DescribeMeasure({"presence_level", "Présence", "%", 0, "", true});
kiwibi.DescribeEvent({"someone", "Quelqu'un", false, "", true});
// Un paramètre d'ordre : sa valeur reste dans Kiwibi.
kiwibi::OrderInfo note{"Message", {kiwibi::Text("text", 80).Confidential()}};
note.about = "Affiche le texte sur l'écran de la carte.";
kiwibi.OnOrder("note", note, …);
```

- **`about`** s'affiche sous la courbe ou sous la commande. **L'assistant de Kiwibi ne la lit qu'après l'accord d'un administrateur du compte**, qui l'a lue d'abord ; si votre programme change le texte, l'accord est à redonner. Une phrase sur une ligne, 120 caractères au plus, sans adresse web, adresse de courrier, balise, accolade ni caractère invisible. Une description qui ne respecte pas ces règles est écartée, sans refuser le reste du contrat ; le composant le signale dans le journal de la carte (`Contrat : description de « gas » ecartee…`).
- **`confidential`** garde la donnée hors des services d'IA : ses valeurs, ses événements, et les alertes qui portent dessus. Un administrateur du compte peut l'ouvrir, appareil par appareil. Elle reste visible dans Kiwibi comme les autres.
- Un Kiwibi plus ancien ignore ces deux champs.

### Des objets derrière la carte : les éléments (0.5.0)

Une passerelle porte d'autres objets derrière elle : des ampoules Zigbee, par exemple. Kiwibi les montre dans une carte à part, une ligne par objet, avec ses commandes sur la ligne. On les appelle des **éléments**.

```cpp
kiwibi.Describe("light_gateway", "Passerelle d'ampoules", "Atelier");

// La sorte d'objet, puis ses ordres. « Ampoules » : le titre de la carte dans Kiwibi.
kiwibi.DescribeElementKind("light", "Ampoule", "Ampoules");
kiwibi::OrderInfo level{"Luminosité", {kiwibi::Number("value", 1, 100, "%")}};
level.lifetimeSeconds = 90;   // sur la radio, une ampoule peut mettre plus d'une minute à répondre
kiwibi.OnElementOrder("light", "brightness", level,
                      [](const std::string& order, const std::string& element, const kiwibi::Fields& data) {
                          zigbee.SetLevel(element, atoi(data.at("value").c_str()), order);   // part sur la radio
                          return kiwibi::Later();   // la réponse viendra plus tard
                      });

// Plus tard, quand l'ampoule a répondu (depuis n'importe quelle tâche) :
kiwibi.Reply(order, kiwibi::Done());                         // ou kiwibi::Refused("ampoule injoignable")

// La liste complète des objets, dans leur état du moment : à chaque changement.
kiwibi.SetElements({{"a4c138963672c25b", "light", "Salon", true, {{"on", "on"}, {"brightness", "80"}, {"white", "2700"}}, std::nullopt}});
```

- **`DescribeElementKind(sorte, nom, groupe)`** et **`OnElementOrder(sorte, code, description, fonction)`** : avant `Start`, après `Describe`. Kiwibi appelle l'ordre `light.brightness` ; la fonction reçoit l'identifiant de l'ordre, celui de l'objet visé, et les paramètres.
- **`Later()`** dit que l'ordre est en route : Kiwibi le montre « Envoyé » jusqu'à la réponse, donnée par **`Reply(ordre, résultat)`** avant la fin de sa validité. Une seule réponse par ordre. `Later()` est réservé aux ordres d'élément.
- **`SetElements(liste)`** : la liste complète. Un objet qui n'y est plus a été retiré. Elle s'appelle depuis n'importe quelle tâche, même avant `Start` ; elle part à la connexion, puis à chaque reconnexion, au plus une fois par seconde, et jamais si elle n'a pas changé. `false` : liste refusée (64 objets et 16 Ko au plus, identifiants uniques).
- **L'identifiant** d'un objet est stable : minuscules, chiffres et `_`, 40 caractères au plus, un chiffre d'abord permis (l'adresse IEEE d'une ampoule convient). Le **nom** peut changer, ou être vide : Kiwibi montre alors la sorte et la fin de l'identifiant, « Ampoule cd12 ».
- **`reachable`** : vide tant que la carte ne le sait pas ; `false` grise la ligne, avec le dernier état connu.
- **L'état** se range par code d'ordre. Pour les ampoules, Kiwibi connaît `on` (`on` ou `off`), `brightness` (1 à 100), `white` (en kelvins) et `color` (`ff8800`, sans intensité) : un seul des deux derniers est en vigueur. Les ordres `name` et `remove` vont dans le menu de la ligne ; donnez à `remove` un avertissement.
- **`Color(code)`** : un paramètre couleur, six chiffres hexadécimaux en minuscules. Kiwibi la ramène à pleine intensité.
- **L'assistant** de Kiwibi lit les noms des objets, mais pas leur état, sauf si un administrateur l'ouvre. Marquez confidentiels le paramètre du nom et l'événement « injoignable ».
- **Les limites** : 8 sortes, 16 ordres par sorte.

### La catégorie (0.6.0)

Le rôle principal de la carte, pour son icône dans Kiwibi. **Une seule par carte**, même si elle fait plusieurs choses : une montre qui joue la radio reste une montre, et sa radio apparaît dans sa page avec ses commandes.

```cpp
kiwibi.Describe("round", "Montre ronde");
kiwibi.SetCategory(kiwibi::Category::Watch);
```

| Code | Constante | Pour |
|---|---|---|
| `sensor` | `Category::Sensor` | capteur : température, humidité, air… |
| `motion` | `Category::Motion` | détecteur de présence |
| `contact` | `Category::Contact` | ouverture d'une porte, d'une fenêtre |
| `camera` | `Category::Camera` | caméra |
| `light` | `Category::Light` | lampe, ampoule |
| `plug` | `Category::Plug` | prise commandée |
| `switch` | `Category::Switch` | interrupteur, relais |
| `climate` | `Category::Climate` | chauffage, climatisation, ventilation |
| `meter` | `Category::Meter` | compteur d'électricité, d'eau |
| `display` | `Category::Display` | écran |
| `watch` | `Category::Watch` | montre, horloge |
| `radio` | `Category::Radio` | radio |
| `speaker` | `Category::Speaker` | enceinte, sonnette |
| `gateway` | `Category::Gateway` | passerelle vers d'autres objets |
| `other` | `Category::Other` | autre |

- **Facultative** : sans elle, Kiwibi devine d'après les mesures, les événements et les ordres. Un administrateur peut aussi la choisir dans Kiwibi ; celle de la carte l'emporte.
- **Une catégorie inconnue** n'empêche rien : Kiwibi l'ignore et accepte le contrat. Le composant la signale dans le journal de la carte (`ContractWarnings`).
- Un Kiwibi qui ne connaît pas encore les catégories ignore ce champ.

### Les versions (0.7.0)

La carte envoie à Kiwibi deux numéros, montrés sur sa fiche : celui de **votre programme**, donné à `Start`, et celui de **ce composant**, ajouté seul.

Donnez à votre programme une version de la forme `1.2.0` (trois nombres), dans le `CMakeLists.txt` du projet, puis passez-la à `Start` :

```cmake
set(PROJECT_VER "1.2.0")
include($ENV{IDF_PATH}/tools/cmake/project.cmake)
```

```cpp
#include "esp_app_desc.h"
kiwibi.Start(code, esp_app_get_description()->version);
```

Sans `PROJECT_VER`, ESP-IDF prend l'identifiant du dernier commit git (`3628ec0-dirty`). Une version d'une autre forme n'est pas refusée : le composant l'écrit dans le journal de la carte, et Kiwibi la montre telle quelle.

### Les langues (0.8.0)

Chaque personne voit Kiwibi dans sa langue (français ou anglais). Les textes de la carte aussi, si elle les traduit : noms, paramètres, choix, avertissements, groupes, sortes d'éléments et descriptions.

```cpp
namespace Key = kiwibi::Key;
kiwibi.SetLanguage("fr");   // la langue des textes écrits plus haut ; le français si on ne dit rien
kiwibi.Translate("en", {{Key::Name(), "Desk lamp"},
                        {Key::Signal("glow"), "Glow"},
                        {Key::About("glow"), "Light given out, measured by the lamp's sensor."},
                        {Key::Group("Lumière"), "Light"},
                        {Key::Order("mood"), "Mood"},
                        {Key::Choice("mood", "value", "warm"), "Warm"}});
```

| Clé | Le texte |
|---|---|
| `Key::Name()` | le nom du modèle (`Describe`) |
| `Key::Signal(code)`, `Key::About(code)` | le nom d'une mesure ou d'un événement, sa description |
| `Key::Order(code)`, `Key::OrderAbout(code)`, `Key::Warning(code)` | le nom d'un ordre, sa description, son avertissement |
| `Key::Parameter(ordre, paramètre)`, `Key::Choice(ordre, paramètre, choix)` | le nom d'un paramètre, d'un choix |
| `Key::Group(nom)` | un groupe d'ordres, d'après son nom dans la langue de la carte |
| `Key::Kind(sorte)`, `Key::Order("light.on")` | une sorte d'éléments, l'un de ses ordres |

- **Facultatif** : ce qui n'est pas traduit reste dans la langue de la carte.
- **Le vocabulaire commun est déjà traduit** par Kiwibi : `temperature`, `reboot`… n'ont rien à traduire.
- Une clé qui ne désigne aucun texte, ou une traduction dans la langue de la carte, est laissée de côté sans refuser le contrat ; le composant le signale dans le journal (`ContractWarnings`).
- Une description traduite suit la même règle que les autres (120 caractères, sans adresse ni balise). Si l'une d'elles change, l'accord donné à l'assistant tombe, comme pour la description d'origine.
- Les traductions comptent dans les 16 Ko du contrat.
- Un Kiwibi plus ancien ignore ces deux champs.

### La santé de la carte (0.9.0)

Rien à écrire : le composant s'en charge, pour que Kiwibi dise si une carte plante ou si son Wi-Fi est faible (page « État du parc »).

- **À chaque démarrage**, l'événement `restarted` (`Event::Restarted`), avec la raison dans `reason` : `power_on` (mise sous tension), `software` (redémarrage voulu), `crash` (plantage), `watchdog` (programme bloqué), `brownout` (tension trop basse), `sleep` (réveil d'un sommeil profond), `button` (bouton de remise à zéro), `unknown`. Il est gardé comme tout événement et part à la première connexion.
- **Dans l'état** (`health`), à la connexion puis toutes les 5 minutes : le signal Wi-Fi en dBm (`wifi`, absent sans Wi-Fi), les secondes depuis le démarrage (`uptime`) et la mémoire libre la plus basse depuis le démarrage, en octets (`lowest_heap`).
- Les exemples Python, .NET et MicroPython n'envoient ni l'un ni l'autre : ces champs sont facultatifs. Un Kiwibi plus ancien les ignore.

### Pourquoi la carte n'a pas pu se connecter (0.10.0)

Quand une carte ne joint pas Kiwibi, Kiwibi ne peut pas savoir pourquoi : elle ne lui parle pas. Le composant garde donc la dernière erreur de connexion et l'envoie à la liaison réussie suivante, une seule fois, dans `health.last_error` : `{"code":"wifi_password","count":37,"at":1798224291}` (`at` : secondes Unix, absent si la carte ne connaissait pas l'heure).

| Code | Ce qui s'est passé |
|---|---|
| `wifi_not_found` | réseau Wi-Fi introuvable (nom, bande 2,4 GHz, distance) |
| `wifi_password` | mot de passe Wi-Fi refusé |
| `no_ip` | reliée au Wi-Fi, mais aucune adresse IP reçue en 30 s |
| `dns` | nom du serveur introuvable |
| `tls` | liaison chiffrée refusée (certificat, heure de la carte) |
| `mqtt_refused` | Kiwibi refuse la clé (carte déliée, nouvelle clé créée) |
| `mqtt_unreachable` | serveur injoignable |

```cpp
nvs_flash_init();
esp_event_loop_create_default();
kiwibi::WatchConnection();   // avant le Wi-Fi : sinon ses erreurs du démarrage ne sont pas vues
// … connecter le Wi-Fi, puis kiwibi.Start(…) …

// Sur la page web ou l'écran de la carte, quand Kiwibi n'est pas joignable :
if (const auto last = kiwibi::LastConnectionError())
{
    printf("%s, %u fois\n", kiwibi::CodeOf(last->error), static_cast<unsigned>(last->count));
}
```

- `Start` appelle aussi `WatchConnection` : sans l'appel avant le Wi-Fi, seules les erreurs qui suivent `Start` sont vues.
- L'erreur est gardée en mémoire permanente (espace `kiwibi` de NVS), même après un redémarrage : écrite à la 1re, 2e, 4e, 8e… répétition, pour ne pas user la mémoire flash. Sans `nvs_flash_init()`, elle reste en mémoire vive.
- Pendant que la carte n'a pas d'adresse IP, les échecs vers le serveur ne sont pas notés : la cause est déjà le Wi-Fi.
- Python, .NET et MicroPython remplissent le même champ avec ce qu'ils savent (`dns`, `tls`, `mqtt_refused`, `mqtt_unreachable`), en mémoire seulement : `last_error` (Python, MicroPython) ou `LastError` (.NET).

### Les règles

- **Les codes** : minuscules sans accent, chiffres et `_`, une lettre d'abord, 40 caractères au plus. Ils ne valent que pour votre carte : deux développeurs peuvent choisir le même sans se gêner.
- **Le vocabulaire commun reste commun.** `temperature`, `humidity`, `motion`… gardent partout le même sens et la même unité : inutile de les décrire, et une description différente est ignorée. Un ordre déclaré sans description (`OnOrder(nom, fonction)`) renvoie lui aussi à ce vocabulaire.
- **Les limites** : 16 Ko pour le contrat, 64 mesures et événements, 64 ordres, 10 paramètres par ordre, noms de 60 caractères sur une ligne, unité de 12 caractères.
- **Un contrat incorrect est refusé en entier**, et Kiwibi garde le précédent. Vérifiez donc les codes et les limites. Au-delà de 16 Ko, le composant ne l'envoie pas et l'écrit dans le journal de la carte.
- **Un programme sans `Describe`** ne publie pas de contrat : Kiwibi oublie alors celui d'un programme précédent.
- Les noms sont affichés tels quels, dans la langue de la carte, sauf s'ils sont [traduits](#les-langues-080).
