<p align="center"><img src="assets/icon.svg" width="96" height="96" alt="Yük Portföyü"></p>

[English](README.md) · **Français** · [Español](README.es.md) · [Deutsch](README.de.md)

# Yük Portföyü Legal

Pages juridiques de Yük Portföyü, une application mobile de calculs de cargaison, de navire et de voyage, publiées avec GitHub Pages.

**Site en ligne:** https://blgymtr.github.io/yukportfoyu-legal/

## Pourquoi ce projet

Le transport maritime demande beaucoup de petits calculs (poids et volumes de cargaison, fret, arrimage, estimations de voyage) et des documents comme les chartes-parties. Yük Portföyü est une app mobile pour ces tâches ; comme elle traite des données de navires et de cargaisons, une politique de confidentialité publiée est nécessaire. Ce dépôt héberge cette politique.

## Ce que ça fait

- Publie la politique de confidentialité de l'app dans `index.md`, mise à jour le 5 mai 2026.
- Décrit les données traitées : cargaison, navires, calculs et documents, préférences, ainsi que des informations d'usage anonymes et d'appareil pour les rapports de plantage.
- Indique que les données sont stockées localement dans SQLite, sans synchronisation cloud, et que les exports PDF ne sont partagés que si l'utilisateur le choisit.
- Liste les services tiers utilisés : RevenueCat, l'Apple App Store et Expo/EAS.
- Explique la suppression (enregistrements individuels, ou Réglages, Reset All Data) et les droits de l'utilisateur.

## À quoi ça sert

- Fournir l'URL de confidentialité pour la fiche de l'app sur la boutique.
- Les professionnels du maritime qui veulent savoir ce que deviennent les données de navires et de cargaisons saisies.
- Les relecteurs qui vérifient que l'app déclare ses pratiques de données.
- Garder la politique sous gestion de versions : chaque révision est visible dans l'historique git.

## Pistes d'amélioration

- Ajouter une version turque de la politique, puisque l'app et son rapport d'analyse de faisabilité (« Uyumluluk Raporu ») utilisent des noms turcs.
- Mettre `index.md` en forme avec de vrais titres et listes Markdown ; la source est surtout faite de lignes simples.
- Ajouter une page d'assistance à côté de la politique.
- Ajouter une page de conditions d'utilisation, puisque l'app propose des abonnements via RevenueCat.
- Nommer le service de rapports de plantage et d'usage, que la politique ne décrit qu'en termes généraux.
- Ajouter un vérificateur de liens pour les URL externes et une note expliquant comment demander la suppression des données.

## Captures d'écran

![Page de politique de confidentialité de Yük Portföyü](docs/images/privacy-page.png)

*Le haut de la politique de confidentialité : introduction et données fournies par l'utilisateur, comme la cargaison, les navires et les calculs.*

## Pages

- `index.md`: Politique de confidentialité
