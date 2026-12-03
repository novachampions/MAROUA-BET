MAROUA BET V9.1 — MODULE POUTRE

INSTALLATION
1) Décompressez le ZIP.
2) Remplacez les fichiers du dépôt GitHub Pages par index.html, manifest.webmanifest et sw.js.
3) Publiez les changements puis rechargez le site. Si l’ancienne version reste affichée, fermez puis rouvrez le site après actualisation.

NOUVEAUTÉS V9.1 — POUTRE
- Trois types d’appui : poutre simplement appuyée, poutre continue et console.
- Pour simplement appuyée sous charge uniformément répartie : estimation M = q × L² / 8.
- Pour console encastrée-libre sous charge uniformément répartie : estimation M = q × L² / 2.
- Pour poutre continue : saisie obligatoire de MEd issu d’une analyse structurelle adaptée ; aucun coefficient automatique générique n’est appliqué.
- Contrôles de cohérence des entrées et présentation du résultat théorique As.
- Conservation des modules et fonctions existants, dont Dalle V8.4, projets, volume béton, métré, devis, rapport et sauvegarde JSON.

LIMITES IMPORTANTES
V9.1 reste un prototype de pré-estimation pédagogique. Les formules automatiques supposent une charge uniformément répartie sur toute la portée et les schémas d’appui indiqués. Le calcul d’As utilise un bras de levier approché z = 0,9d ; il ne constitue pas un dimensionnement EC2/RPS. Pour une poutre continue, MEd doit être obtenu par une analyse tenant compte des travées, appuis, charges et enveloppes de moments ; les moments positifs et négatifs doivent être vérifiés aux sections pertinentes.
Aucun contrôle complet du cisaillement/étriers, flèche, fissuration, armatures minimales/maximales, ancrages/recouvrements, dispositions constructives, feu ou séisme n’est réalisé. La largeur b est affichée mais n’est pas utilisée dans cette estimation simplifiée de l’acier en flexion. Ne pas utiliser pour l’exécution sans étude et validation par un ingénieur structure qualifié selon les règles et annexes nationales applicables.

Les projets restent enregistrés localement sur l’appareil et ne sont pas synchronisés dans le cloud.
