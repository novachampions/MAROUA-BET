MAROUA BET V9.2 — MODULE POUTRE

INSTALLATION
1) Décompressez le ZIP.
2) Remplacez les fichiers du dépôt GitHub Pages par index.html, manifest.webmanifest et sw.js.
3) Publiez les changements puis rechargez le site. Si l’ancienne version reste affichée, fermez puis rouvrez le site après actualisation.

NOUVEAUTÉS V9.2 — POUTRE
- Conservation des trois types d’appui : simplement appuyée, continue et console.
- Moments automatiques conservés pour les cas simples et console sous charge uniformément répartie.
- Pour poutre continue : saisie manuelle de MEd et VEd issus d’une analyse structurelle adaptée.
- Utilisation de b et d pour calculer la contrainte moyenne de cisaillement demandée vEd = VEd/(b·d).
- Ajout de repères indicatifs As,min (à partir de fck/fctm) et As,max (4 % Ac), ainsi que du taux géométrique ρ.
- Conservation des modules et fonctions existants, dont Dalle V8.4, projets, volume béton, métré, devis, rapport et sauvegarde JSON.

LIMITES IMPORTANTES
V9.2 reste un prototype de pré-estimation pédagogique. Les expressions d’As,min et As,max sont des repères inspirés des expressions usuelles EC2 et doivent être confirmées selon la version normative, l’annexe nationale et les dispositions applicables. La contrainte vEd est uniquement une demande moyenne : aucune résistance VRd,c / VRd,s ni aucun dimensionnement des étriers n’est calculé.
Aucun contrôle complet de flèche, fissuration, ancrages/recouvrements, dispositions constructives, feu ou séisme n’est réalisé. Pour une poutre continue, MEd et VEd doivent provenir d’une analyse adaptée, avec vérification des sections critiques et des moments positifs et négatifs. Ne pas utiliser pour l’exécution sans étude et validation par un ingénieur structure qualifié selon les règles et annexes nationales applicables.

Les projets restent enregistrés localement sur l’appareil et ne sont pas synchronisés dans le cloud.
