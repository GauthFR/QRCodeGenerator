# Recette visuelle — 2 décembre 2026

Dépôt : `GauthFR/QRCodeGenerator`, branche `codex/harmonisation-phase-1`.
Recette locale, aucune fusion, aucun déploiement, aucun accès VPS.

Les captures utilisent un viewport ordinateur 1440 × 900 et iPhone 390 × 844 ;
les pages longues sont capturées en entier. Contrôle supplémentaire à 320 px.
Le calque de diagnostic Next de développement est retiré des captures BIZCO ;
aucun contenu de produit n’est masqué. Les captures « avant » viennent du code
précédant ce lot ; celles des fiches de présentation viennent séparément de la
passation et portent la mention « démonstration ».

| Écran | Ordinateur | iPhone | 320 px |
|---|---|---|---|
| tools-mon-qr-code | [avant](qa/before/tools-mon-qr-code-1440.jpg) · [après](qa/after/tools-mon-qr-code-1440.jpg) | [avant](qa/before/tools-mon-qr-code-390.jpg) · [après](qa/after/tools-mon-qr-code-390.jpg) | [après](qa/after/tools-mon-qr-code-320.jpg) |

## Vérifications réellement effectuées

Page et scripts chargés en HTTP local. Panneau partagé, Échap, restitution du focus et nouvelles globales vérifiés aux trois largeurs. Script de génération QR inchangé. Copie du portail identique à cette source.

Sur chaque consommateur : aide, onglet Nouveautés, lien vers les informations
globales, fermeture avec Échap et retour du focus, à 1440/390/320 px. Aucun
débordement horizontal ni erreur JavaScript sur les écrans d’entrée modifiés.
Les premiers textes d’aide sont à relire ; aucune annonce non confirmée.

## Limites et revue

Les panneaux communs dépendent de la PR du kit de `gautham-site`. Les liens
HTML restent utilisables. Aucune fonction des phases 2/3 ajoutée, aucun suivi,
e-mail ou compte GAUTHAM factice. Formulier est un lien externe uniquement ;
Circuit reste hors catalogue et sa route historique est intacte.

Ces contrôles ne constituent pas une certification complète d’accessibilité
ni une recette exhaustive de tous les niveaux et parcours métier. Les autres
jeux ont reçu un habillage et un contrôle d’entrée/aide, pas une campagne
complète de jeu. Aucun test non réalisé n’est considéré comme validé.

Ordre recommandé : kit/portail, puis sources Relink et QR et les consommateurs.
Relire le portail avec Relink et QR (copies générées), et avec BIZCO. Toute
publication future nécessite son autorisation et la procédure du Handbook.
