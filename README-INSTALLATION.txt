MAROUA BET V6 — INSTALLATION GITHUB PAGES

1) Décompressez le ZIP.
2) Ouvrez le dépôt GitHub : novachampions/MAROUA-BET.
3) Remplacez les fichiers à la racine par ceux du ZIP :
   - index.html
   - manifest.webmanifest
   - sw.js
4) Validez (Commit changes).
5) Ouvrez https://novachampions.github.io/MAROUA-BET/ et actualisez la page.

IMPORTANT — DONNÉES V5
V6 conserve les clés de stockage local mb_v3_projects et mb_active pour retrouver les projets V5 sur le même navigateur et le même appareil. Ne videz pas les données du site et exportez vos projets JSON avant toute opération importante.

NOUVEAUTÉS V6
- Profil de projet Maroc / France.
- Langue préférée (français, arabe, anglais) enregistrée dans le dossier.
- Devise automatique : MAD pour Maroc, EUR pour France.
- Devis affiché dans la devise du projet.
- Fonctions de V5 conservées : projets, béton, dalle, poutre, métré, devis, rapport PDF et sauvegarde JSON.

LIMITES
Le choix du pays et de la devise ne signifie pas que les calculs sont conformes aux normes marocaines ou françaises. Les modules de calcul restent des estimations simplifiées et préliminaires. Il manque des vérifications complètes (cisaillement, flèche, fissuration, poinçonnement, ancrage, feu, séisme, détails d'armatures, etc.). Validation par un ingénieur qualifié indispensable avant toute utilisation pour construire.
Les projets sont enregistrés localement sur l'appareil et ne sont pas synchronisés dans le cloud.

V7: conserve le design de V6 et ajoute un mode d'estimation des charges G + Q et du moment MEd dans le module Dalle. Le mode manuel de saisie MEd reste disponible.
