# Coupures et sécurité

## Pendant une coupure

Les mesures et les événements attendent en mémoire vive, avec leur heure, jusqu'à ce que Kiwibi confirme qu'il les a rangés. Les 60 derniers envois sont gardés, soit une heure à un envoi par minute. Un redémarrage de la carte les efface.

Un envoi reçu deux fois ne compte qu'une fois, et un ordre déjà exécuté n'est pas recommencé (les 16 derniers sont retenus, jusqu'au redémarrage).

**Les photos font exception** : trop grosses pour attendre en mémoire vive, elles ne sont pas gardées par le composant. Gardez-les sur la carte, par exemple sur une microSD, et renvoyez-les avec le même `id` tant que `OnPhotoAnswered` n'a pas donné de réponse. Envoyez-en une seule à la fois.

## Kiwibi reste facultatif

Sans code de connexion, n'appelez pas `Start` : la carte ne contacte aucun serveur et fait tout le reste. Gardez cette règle dans vos programmes, et proposez un moyen d'oublier la liaison.

## Sécurité

- La liaison est chiffrée (TLS) et le certificat du serveur vérifié. Une adresse non chiffrée, `mqtt://`, est refusée.
- Chaque message est **aussi** chiffré avec un secret propre à la carte (AES-256-GCM). Le serveur MQTT et une éventuelle passerelle le transportent sans pouvoir le lire ni le modifier.
- **Le code de connexion contient la clé de la carte.** Ne l'écrivez ni dans un journal, ni dans un dépôt Git. Le mieux est de le saisir dans la page de réglages de la carte et de le garder en mémoire permanente (NVS).
- Sans chiffrement de la mémoire flash, une personne qui a la carte en main peut lire ce code. Si une carte est perdue, changez sa clé dans Kiwibi.
