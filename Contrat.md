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

kiwibi.Start(code, "1.0");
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
| `Of(sorte, code)` | une sorte plus récente que ce composant. Un Kiwibi qui ne la connaît pas montre un champ de texte | selon la sorte |

Chaque paramètre accepte `.Named("Heure")`, pour un nom différent de celui de l'ordre, et `.Optional()`.

Un ordre a aussi, dans cet ordre : un **groupe** (les ordres d'un même groupe sont montrés dans une même carte), un **avertissement** à confirmer avant l'envoi, une **durée de validité** en secondes (30 par défaut : une lampe ne doit pas s'allumer une heure après), et le droit d'être **renvoyé** au retour de la carte s'il est resté sans réponse (à ne pas donner à un redémarrage).

### Les règles

- **Les codes** : minuscules sans accent, chiffres et `_`, une lettre d'abord, 40 caractères au plus. Ils ne valent que pour votre carte : deux développeurs peuvent choisir le même sans se gêner.
- **Le vocabulaire commun reste commun.** `temperature`, `humidity`, `motion`… gardent partout le même sens et la même unité : inutile de les décrire, et une description différente est ignorée. Un ordre déclaré sans description (`OnOrder(nom, fonction)`) renvoie lui aussi à ce vocabulaire.
- **Les limites** : 16 Ko pour le contrat, 64 mesures et événements, 64 ordres, 10 paramètres par ordre, noms de 60 caractères sur une ligne, unité de 12 caractères.
- **Un contrat incorrect est refusé en entier**, et Kiwibi garde le précédent. Vérifiez donc les codes et les limites.
- **Un programme sans `Describe`** ne publie pas de contrat : Kiwibi oublie alors celui d'un programme précédent.
- Les noms sont affichés tels quels, dans la langue que vous choisissez.
