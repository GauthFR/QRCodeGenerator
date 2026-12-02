# Habillage GAUTHAM — phase 1

Le kit provient exclusivement de `GauthFR/gautham-site/assets/kit/` : jetons,
Jost auto-hébergée, logos, navigation et panneau d’aide. Les liens `/assets/`
utilisent la même origine que le produit. Aucun kit indépendant ni police CDN.

Pour une revue locale sans déploiement, monter `gautham-site/assets/` à `/assets/`
sur l’origine d’aperçu, et ce produit à son sous-chemin public. Consulter
`gautham-site/docs/design-kit.md` pour le serveur multi-dépôts. Relire et fusionner
la PR du kit avant celle de ce produit. Une prévisualisation isolée doit aussi
monter ces assets : l’existence du kit en production n’est pas présupposée.

Le fonctionnement du produit est conservé. Aucun compte, suivi ou e-mail
ajouté. Le premier contenu d’aide est dans `assets/kit/products.json` du portail ;
aucune annonce n’a été inventée. Les annonces globales sont centralisées.

Publication : autorisation séparée obligatoire, puis mécanisme officiel du
Handbook pour ce produit, contrôle HTTP du sous-chemin et des assets. Rollback :
rétablir seulement la release précédente de ce produit ; garder le kit compatible
tant qu’un consommateur le référence. Aucun changement de Caddy dans cette PR.
