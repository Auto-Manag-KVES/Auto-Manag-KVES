# Sécurité

## Ce que fait ce dépôt

Il publie une copie de l'application, sans jamais la modifier. La publication s'arrête si la signature du propriétaire (Ed25519) n'est pas valide ou si un seul fichier a changé.

- Aucun secret, jeton ni mot de passe n'est utilisé ou conservé ici.
- Le programme de copie peut lire ce dépôt et publier le site, rien d'autre.
- La branche `main` est protégée : pas de suppression, pas de réécriture de l'historique, changements par demande de fusion.
- Les données des utilisateurs restent sur leur appareil. Elles ne passent ni par GitHub ni par KVES.

## Signaler une faille

Ne décris jamais une faille dans une issue publique. Utilise [le signalement privé](https://github.com/Auto-Manag-KVES/Auto-Manag-KVES/security/advisories/new).

N'envoie jamais de données comptables, de sauvegarde `.kves`, de mot de passe ni de clé de récupération.

## Vérifier soi-même

Dans l'application : **Plus > Vérifier l'application**. Le détail de la signature est expliqué dans le [dépôt d'origine](https://github.com/DarkAngelDaoud/Auto-Manag-KVES/blob/main/SECURITY.md).
