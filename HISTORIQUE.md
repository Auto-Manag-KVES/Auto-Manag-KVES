# Historique des versions

Les versions d'Auto Manag KVES, de la plus ancienne à la plus récente. La dernière version et ses fichiers sont dans [Releases](https://github.com/Auto-Manag-KVES/Auto-Manag-KVES/releases), créées automatiquement depuis la 2.1.101.

**English:** every version from the oldest to the newest, in French. See [Releases](https://github.com/Auto-Manag-KVES/Auto-Manag-KVES/releases) for the latest one.

<p dir="rtl" lang="ar"><b>العربية:</b> كل الإصدارات من الأقدم إلى الأحدث، بالفرنسية. آخر إصدار في صفحة <a href="https://github.com/Auto-Manag-KVES/Auto-Manag-KVES/releases">Releases</a>.</p>

La date est celle de l'arrivée de la version dans le [dépôt d'origine](https://github.com/DarkAngelDaoud/Auto-Manag-KVES).

## 24 novembre 2026 ou avant

| Version | Changement |
|---|---|
| 1.0.0 | Première version : coffre chiffré (mot de passe + clé de récupération), clients, activités, encaissements avec annulation tracée |
| 1.1.0 | Factures : numérotation automatique AAAA-001, lignes de détail, impression PDF, écran Mon entreprise |

## 24 novembre 2026

| Version | Changement |
|---|---|
| 1.2.0 | Dépenses : saisie, catégories modifiables, annulation tracée, résultat réel (encaissé moins dépensé) |

## 25 novembre 2026

| Version | Changement |
|---|---|
| 1.2.1 | Robustesse : verrou entre fenêtres (aucun écrasement), téléchargement frais des fichiers à l'installation |
| 1.3.0 | Déclarations (à déclarer, déclaré, payé), rappels liés au statut, récapitulatif trimestriel PDF, exports CSV et JSON |
| 1.4.0 | Factures : aperçu avant émission, total en lettres, échéance de paiement, ICE obligatoire |
| 1.4.1 | Mot de passe renforcé : 12 caractères minimum et indicateur de force pour tout nouveau mot de passe |
| 1.5.0 | Langues : français, anglais, arabe (droite à gauche) ; documents légaux toujours en français ; saisie de chiffres arabes acceptée |
| 1.5.1 | Code découpé en fichiers par domaine, sans changement visible |

## 26 novembre 2026

| Version | Changement |
|---|---|
| 1.5.2 | Réinitialiser tout (effacement complet, avec confirmation) |
| 1.5.3 | Verrouillage en arrière-plan (immédiat, 1 min, 5 min) |
| 1.5.4 | Rappel de sauvegarde renforcé (3 jours, 7 jours) |
| 1.6.0 | Sauvegarde vérifiable (aperçu, avertissement si plus ancienne, nom clair) |
| 1.6.1 | Factures en fichier PDF (téléchargement et partage) |
| 1.6.2 | Logo, couleur et nouveau modèle de facture |
| 1.7.0 | Conformité : alertes de radiation et références légales |
| 1.7.1 | Option de déclaration mensuelle ou trimestrielle |

## 27 novembre 2026

| Version | Changement |
|---|---|
| 1.7.2 | Santé du coffre : taille, copie de secours, contrôle d'intégrité |
| 1.7.3 | Règles de retard vérifiées dans le CGI |
| 1.7.4 | Droit complémentaire et cotisation sociale (décret 2-21-928) |
| 1.7.5 | Simulateur impôt + cotisation (estimation) |
| 1.8.0 | Relecture des traductions (fr / en / ar) avec export CSV |
| 1.8.1 | Sécurité : délai après échecs de mot de passe, anti-cadre, rappel iPhone |
| 1.8.2 | Nouveau visuel moderne et aéré |
| 1.8.3 | Politique de sécurité stricte : plus aucun style en ligne |
| 2.0.0 | Signature cryptographique des fichiers (écran Vérifier l'application) |
| 2.0.1 | Signature alignée sur Coach-Mass-KVES |

## 28 novembre 2026

| Version | Changement |
|---|---|
| 2.1.0 | Page Plus en cartes (comme Coach-Mass-KVES) et carte À propos (bannière, logo, signature vérifiée, empreinte, version) |
| 2.1.1 | Carte Légal : avertissement, politique de confidentialité, conditions d'utilisation (fr, en, ar) |
| 2.1.2 | Carte Partager : lien, bouton Partager, QR code hors ligne |

## 30 novembre 2026

| Version | Changement |
|---|---|
| 2.1.3 | Arabe : affichage des montants (122 300 DH) |
| 2.1.4 | Identifiant fiscal (IF) et taxe professionnelle (TP) facultatifs sur les factures |
| 2.1.5 | Mode de règlement choisi par facture (virement, chèque, espèces) |
| 2.1.6 | Prestations enregistrées et client de passage |
| 2.1.7 | Impression et PDF au nom de la société |
| 2.1.8 | Déclarations : choix Trimestrielle / Mensuelle visible |
| 2.1.9 | Logos KVES haute définition, icône d'application |
| 2.1.10 | Simulateur mensuel et bouton logo KVES |
| 2.1.11 | Darija (écrans principaux) |

## 1 décembre 2026

| Version | Changement |
|---|---|
| 2.1.12 | Darija en lettres latines (remplace l'écriture arabe) |
| 2.1.13 | Sécurité des outils de test (Playwright 1.56.1, alerte Dependabot) |
| 2.1.14 | Règles légales : majoration AMO confirmée, précisions ICE et cumul des catégories |
| 2.1.15 | Application neutre pour tous (seuil client = services, logo KVES réservé, nom de document) |
| 2.1.16 | Fiche client : montant facturé en plus de l'encaissé (alerte précoce du seuil client) |
| 2.1.17 | Plafond global facultatif (cumul services + commerce), désactivé par défaut |
| 2.1.18 | Vérification GitHub : outils PDF installés sur le serveur de test |
| 2.1.19 | Vérification GitHub : serveur de test fixé sur Ubuntu 24.04 |
| 2.1.20 | Tests de vérification indépendants de la clé publique du dépôt |

## 2 décembre 2026

| Version | Changement |
|---|---|
| 2.1.21 | Déclaration à zéro : alerte rouge « en retard » même sans chiffre d'affaires |
| 2.1.22 | Impôt exact sans arrondi : calcul en nombres entiers (unité 1e-8 DH) |
| 2.1.23 | À propos : ajout de la mention © 2026 Ernest Stéphane VONDO (KVES Services & Tech) |
| 2.1.24 | Premiers pas : l'ancienne étape 6 (jamais cochée) est remplacée par trois étapes qui se cochent seules |

## 3 décembre 2026

| Version | Changement |
|---|---|
| 2.1.25 | Relance d'impayés : bouton « Relancer le client » dans la fiche d'une facture non soldée |
| 2.1.26 | Dupliquer une facture : bouton dans la fiche facture ; formulaire prérempli |
| 2.1.27 | Factures récurrentes : bouton « Répéter cette facture » (mensuel ou trimestriel) |

## 4 décembre 2026

| Version | Changement |
|---|---|
| 2.1.28 | Guide de démarrage : nouvel écran dans Plus |
| 2.1.29 | Mon année : nouvel écran dans Plus |
| 2.1.30 | Devis : nouvel écran « Mes devis » dans Factures |
| 2.1.31 | Devis : bouton « Transformer en facture » sur un devis accepté |
| 2.1.32 | Avoirs : bouton « Créer un avoir » sur une facture émise |

## 5 décembre 2026

| Version | Changement |
|---|---|
| 2.1.33 | Règles légales : relecture avec les textes de 2026 |
| 2.1.34 | Règles légales : règles de cotisation sociale non confirmables signalées |
| 2.1.35 | Règles légales : la règle « activités admises » s'appuie de nouveau sur le décret 2-15-303 |
| 2.1.36 | Devis : pastille « À relancer » dans Mes devis |
| 2.1.37 | Mon année : carte « Devis de l'année » |
| 2.1.38 | Accueil : carte « Devis à suivre » |
| 2.1.39 | Règles légales : choix « Mon activité principale » et plafond global de cumul |
| 2.1.40 | Devis et listes : « Conditions du devis » |
| 2.1.41 | Retard : estimation des pénalités dans le simulateur |
| 2.1.42 | Retard : pénalités calculées sur les dates réelles |
| 2.1.43 | Accueil : le rappel « déclaration faite, paiement à marquer » indique la date limite de paiement et les jours restants |
| 2.1.44 | Exporter : nouveau fichier CSV « Récapitulatif pour le comptable » (année ou trimestre choisi) |

## 6 décembre 2026

| Version | Changement |
|---|---|
| 2.1.45 | Exporter : « Imprimer le récapitulatif annuel » ouvre une page imprimable (ou PDF) avec l'identité de l'entreprise |
| 2.1.46 | Taux et plafonds par année : les années passées gardent leurs propres taux et plafonds |
| 2.1.47 | Fraîcheur des règles : année de la loi de finances et date de vérification suivies |
| 2.1.48 | Exporter : « Échéances dans mon calendrier (.ics) » génère un fichier calendrier de l'année choisie |
| 2.1.49 | Règles légales : nouvelle section « Revue annuelle » |
| 2.1.50 | Déclarations : l'écran « Déclarer » affiche un contrôle de cohérence de la période |
| 2.1.51 | Échéances : report au premier jour ouvrable qui suit quand la date limite tombe un samedi |
| 2.1.52 | Règles par année dans un fichier signé : regles-2026.js |
| 2.1.53 | Mise à jour fiabilisée : la mise à jour vers la 2.1.52 pouvait être refusée à tort |
| 2.1.54 | Mode d'emploi détaillé : bouton « ? » sur chaque écran qui ouvre l'aide de l'écran (chaque bouton et chaque champ expliqués) |
| 2.1.55 | Menu Plus allégé : la relecture des traductions (outil de contrôle) passe en lien discret dans À propos |

## 7 décembre 2026

| Version | Changement |
|---|---|
| 2.1.56 | Correctif d'affichage : le bouton « ? » ne peut plus provoquer de débordement horizontal sur petit écran |
| 2.1.57 | Le guide de démarrage est intégré au mode d'emploi (section « Guide de démarrage », ouverte depuis l'Accueil) : une seule aide |
| 2.1.58 | Exports plus clairs : les trois exports courants (récapitulatif comptable, récapitulatif annuel, calendrier) en haut |
| 2.1.59 | Menu Plus : « Données d'exemple » passe tout en bas, après Légal |
| 2.1.60 | Règles légales : les écrans « Règles légales » (réglages) et « Références légales » (sources) sont réunis en un seul |
| 2.1.61 | Mode d'emploi relu contre l'appli réelle : libellés des boutons et champs, comportements |
| 2.1.62 | Mode d'emploi traduit en anglais, arabe et darija (la traduction darija est à faire relire par une personne) |
| 2.1.63 | Documentation d'architecture mise à jour ; trois tests rendus moins sensibles à la lenteur de la machine |
| 2.1.64 | Menu Plus : les entrées deviennent des lignes avec flèche, plus lisibles et moins hautes |
| 2.1.65 | Affichage : le bouton « ? » reste à côté des titres longs |
| 2.1.66 | Correctif : l'écran Encaissements débordait en darija sur petit écran (vérification GitHub en échec sur la 2.1.65) |
| 2.1.67 | Affichage : devis et avoirs côte à côte dans Factures, exemples du simulateur plus clairs |
| 2.1.68 | Affichage : le titre de l'écran Simulateur est raccourci pour que le bouton « ? » reste à côté |
| 2.1.69 | Correctif : si la vérification de signature échoue (fichier incomplet ou modifié) |

## 8 décembre 2026

| Version | Changement |
|---|---|
| 2.1.70 | Paysage : sur téléphone tenu à l'horizontale, l'écran de déverrouillage tient en entier |
| 2.1.71 | Icône : nouvelle tuile bleu marine avec le logo sur carte blanche (icônes 192, 512, maskable et iOS) |
| 2.1.72 | Netteté : le logo KVES Services & Tech (2400 px) et le symbole seul (960 px) passent en haute définition |
| 2.1.73 | Allègement des logos HD (461 Ko à 81 Ko), sans perte visible |
| 2.1.74 | QR de partage aux couleurs KVES (marine + vert, logo au centre, correction H), faisceau animé |
| 2.1.75 | Animation d'ouverture identique à Coach-Mass (environ 3 secondes, un toucher la passe) |
| 2.1.76 | Mot de passe facultatif : activable et désactivable dans Plus > Sécurité ; création du coffre possible sans mot de passe |
| 2.1.77 | Sauvegarde en un geste (création du fichier + partage du téléphone), rappel plus précoce sans mot de passe |
| 2.1.78 | Accueil : graphique du CA sur 12 mois, factures en retard avec bouton Relancer |
| 2.1.79 | Textes et aide alignés sur le mot de passe facultatif et les nouveautés 2.1.76 à 2.1.78 (4 langues) |
| 2.1.80 | Darija : 236 textes supplémentaires traduits (lettres latines), à relire par un locuteur natif |
| 2.1.81 | À propos : bouton Découvrir KVES vers le site de présentation (?ref=app) |
| 2.1.82 | Logo KVES vectoriel (net à toute taille) à l'accueil et dans À propos |

## 9 décembre 2026

| Version | Changement |
|---|---|
| 2.1.83 | Audit design (lots 1 et 2) : montants inséparables de DH, bordures de champs contrastées (3:1) |
| 2.1.84 | Correctif : une fonction interne de déchiffrement nommée open masquait window.open |
| 2.1.85 | Audit design (lot 3) : accueil sur 2 colonnes sur ordinateur (1024 px et plus) |

## 10 décembre 2026

| Version | Changement |
|---|---|
| 2.1.86 | Premier lancement sans mot de passe : l'écran d'accueil propose Commencer |

## 11 décembre 2026

| Version | Changement |
|---|---|
| 2.1.87 | Logo du statut auto-entrepreneur (Maroc) en haut à droite de chaque page de tous les PDF (factures, devis, avoirs) |
| 2.1.88 | Protection des données aux mises à jour |
| 2.1.89 | Synchronisation entre deux appareils sans serveur (Plus > Synchroniser avec un autre appareil) |
| 2.1.90 | Règles légales 2027 (loi de finances 2027, projet n° 60-26 voté en décembre 2026) : nouveau fichier signé regles-2027.js |
| 2.1.91 | Confirmation des fichiers créés : après chaque téléchargement |

## 13 décembre 2026

| Version | Changement |
|---|---|
| 2.1.92 | Sécurité de la synchronisation WebRTC entre appareils |
| 2.1.93 | Durcissement préventif suite à l'audit |

## 14 décembre 2026

| Version | Changement |
|---|---|
| 2.1.94 | Relecture darija : 16 corrections linguistiques appliquées dans lang-ary.js suite à la relecture d'un locuteur natif (issue #10) |

## 17 décembre 2026

| Version | Changement |
|---|---|
| 2.1.95 | Aperçu du lien : titre, description et image affichés quand le lien de l'application est partagé |
| 2.1.96 | Thème de fête temporaire sur l'accueil, choisi par la date de l'appareil : neige sur l'Atlas jusqu'au 24/12/2026 |
| 2.1.97 | Thème de base « Tableau clair » : plafond en jauge horizontale (orange dès l'alerte, rouge au-delà du plafond) |

## 18 décembre 2026

| Version | Changement |
|---|---|
| 2.1.98 | Fiche d'installation complète : raccourcis de l'icône (encaissement, facture, échéances) |
| 2.1.99 | Thème de fête étendu aux onglets Clients, Factures, Échéances et Plus : le titre de l'écran prend le décor du moment |
| 2.1.100 | Stockage plein ou bloqué : une fenêtre prévient que la saisie n'est pas encore enregistrée et propose une sauvegarde |
| 2.1.101 | Rappel des échéances par notification, désactivé par défaut |

## 19 décembre 2026

| Version | Changement |
|---|---|
| 2.1.102 | Déménagement guidé vers une adresse réservée à Auto Manag : sauvegarde, restauration, comparaison, confirmation |
| 2.1.103 | Thème clair par défaut, navigation sur le côté sur ordinateur, fichiers terminés par -O (ordinateur) ou -M (mobile) |
| 2.1.104 | Logo propre à Auto Manag, menu Plus en rubriques courtes, navigation à droite sur ordinateur et en bas sur mobile |
