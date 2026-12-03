MAROUA BET V11.4 — BIM QUANTITIES LINK

Cette version conserve les modules existants et ajoute un premier flux de données entre les calculs, le Métré et le Devis.

Nouveautés V11.4 :
- Nouveau bouton « Importer les quantités calculées » dans le Métré.
- Import des quantités calculées disponibles : béton et acier des poteaux, béton et acier estimatif des poutres, béton, béton de propreté, fouilles, coffrage et remblai de la dernière fondation calculée.
- Les quantités importées restent modifiables dans le Métré ; vérifiez les doublons avant de calculer/enregistrer.
- Les postes du Métré peuvent ensuite être transférés vers le Devis avec la fonction existante « Importer le Métré vers le Devis », puis compléter les prix unitaires.
- Correction du choix de fondation reprise dans le BIM : le dernier type calculé (semelle isolée, semelle filante ou radier) est celui transmis au modèle, au lieu de reprendre systématiquement un ancien calcul.
- Cache du service worker renouvelé pour faciliter la mise à jour.

Installation : remplacer les fichiers de l'ancienne version par ceux de cette archive sur l'hébergement HTTPS. Après remplacement, recharger la page. Si l'ancienne version reste affichée, fermer complètement l'onglet puis le rouvrir ou vider le cache du navigateur.

Le rendu 3D nécessite une connexion Internet pour charger Three.js depuis jsDelivr et un navigateur compatible WebGL.

IMPORTANT : il s'agit d'un premier flux de quantités, pas d'un BIM complet ni d'une synchronisation bidirectionnelle totale. Les quantités importées ne sont que celles calculées dans les modules pris en charge et présentes dans la session courante. Contrôlez les quantités, évitez les doublons et faites valider les calculs, plans et armatures par un ingénieur structure qualifié. Les armatures 3D restent schématiques et ne sont pas exécutables.
