# EspaceUnifie_SIRH

Projet Convertigo principal servant de shell applicatif pour l'Espace Unifie
SIRH. Il heberge le layout global, la navigation et les modales transverses
utilisees par l'ensemble des modules metier.

## Role et responsabilites

- Point d'entree pour les agents URSSAF (Accueil, Applications, Tableau de bord).
- Gestion du layout : navbar, footer, modales (chatbot, notifications, etc.).
- Orchestration des modules `FRM_DemandeBadge_SIRH`, `FRM_HeuresSupp_SIRH` et
  futurs modules (parking, absences...).
- Integration des composants du design system `lib_component_SIRH`.

## Pages et composants clefs

- Pages Convertigo : `TDB`, `Applications`, `Page`, `Page1`.
- Composants principaux : `navbar`, `footer`, `chatbotModal`, `notificationsModal`,
  `appLayoutComplete`.
- Documentation associee :
  - `ARCHITECTURE_COMPOSANTS.md`
  - `GUIDE_CREATION_PAGE.md`
  - `NAVBAR_COMPONENT_DOC.md`, `NAVBAR_IMPLEMENTATION.md`, `NAVBARV2_USAGE.md`
  - `RECAPITULATIF_COMPOSANTS.md`, `STRUCTURE_PAGE1_COMPLETE.md`

## Integrations

- Consomme `lib_component_SIRH` pour assurer une experience UI homogene.
- Reference `FRM_DemandeBadge_SIRH` et `FRM_HeuresSupp_SIRH` comme modules metier.
- Repose sur les connecteurs SQL et sequences backend a definir dans Convertigo.

## Statut et prochaines etapes

- Structure front complete (layout + navigation) conforme au guide Notion.
- Connexions BDD et auth ANAIS encore a brancher.
- Prochaines actions :
  1. Brancher les sequences backend reelles.
  2. Finaliser l'integration SSO ANAIS.
  3. Ajouter les modules supplementaires (parking, heures sup evoluees, etc.).

Ce README est derive de `PRESENTATION_NOTION_WORKSPACE_SIRH_SAFE.md` afin
de rendre la documentation directement accessible depuis le depot.
