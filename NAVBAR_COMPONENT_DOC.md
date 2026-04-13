# Composant Navbar - Documentation

## Description

Le composant **navbar** est un SharedComponent réutilisable pour créer une sidebar de navigation verticale dans l'Espace Unifié SIRH. Ce composant offre une navigation moderne, responsive et personnalisable.

## Caractéristiques

- ✅ Logo personnalisable
- ✅ Items de navigation dynamiques avec icônes
- ✅ Gestion des états actifs/hover
- ✅ Badges et compteurs de notifications
- ✅ Actions en bas (notifications, chatbot, profil)
- ✅ Thème light/dark
- ✅ Animation d'entrée optionnelle
- ✅ Design responsive (desktop, tablette, mobile)
- ✅ Événements personnalisables

## Installation

Le composant est déjà référencé dans `mobileNgxApp.yaml`. Il est disponible comme SharedComponent dans le projet EspaceUnifie_SIRH.

## Utilisation

### Exemple basique

```html
<navbar
  [logoSrc]="'./assets/logo-urssaf.svg'"
  [logoAlt]="'Logo URSSAF'"
  [navItems]="navigationItems"
  [actionItems]="actionsItems"
  [theme]="'light'"
  [(activeItemId)]="currentActiveId"
  (onNavItemClick)="handleNavClick($event)"
  (onActionItemClick)="handleActionClick($event)">
</navbar>
```

### Exemple complet avec données

```typescript
// Dans votre composant TypeScript
export class MyPage {
  // Définir les items de navigation
  navigationItems = [
    {
      id: 'home',
      icon: './assets/icons/home.svg',
      alt: 'Accueil',
      isActive: false,
      hasBadge: false
    },
    {
      id: 'applications',
      icon: './assets/icons/apps.svg',
      alt: 'Applications',
      isActive: true,  // Item actif par défaut
      hasBadge: false
    },
    {
      id: 'demandes',
      icon: './assets/icons/forms.svg',
      alt: 'Mes demandes',
      isActive: false,
      hasBadge: true,
      badgeCount: 3  // Affiche un badge avec le nombre "3"
    },
    {
      id: 'favoris',
      icon: './assets/icons/star.svg',
      alt: 'Favoris',
      isActive: false,
      hasBadge: false
    }
  ];

  // Définir les items d'actions (en bas)
  actionsItems = [
    {
      id: 'chatbot',
      icon: './assets/icons/chatbot.svg',
      alt: 'Assistant virtuel',
      hasBadge: false,
      type: 'chatbot'  // Type spécial avec indicateur vert
    },
    {
      id: 'notifications',
      icon: './assets/icons/bell.svg',
      alt: 'Notifications',
      hasBadge: true,
      badgeCount: 5,
      type: 'notification'
    },
    {
      id: 'profile',
      icon: './assets/icons/user-avatar.jpg',  // Image de profil
      alt: 'Mon profil',
      hasBadge: false,
      type: 'profile'  // Type spécial pour afficher l'avatar
    }
  ];

  currentActiveId = 'applications';

  // Gérer les clics sur les items de navigation
  handleNavClick(event: any) {
    console.log('Navigation clicked:', event.item);
    this.currentActiveId = event.item.id;
    
    // Router vers la page correspondante
    switch(event.item.id) {
      case 'home':
        // Navigation vers la home
        break;
      case 'applications':
        // Navigation vers les applications
        break;
      case 'demandes':
        // Navigation vers les demandes
        break;
      case 'favoris':
        // Navigation vers les favoris
        break;
    }
  }

  // Gérer les clics sur les actions
  handleActionClick(event: any) {
    console.log('Action clicked:', event.item);
    
    switch(event.item.id) {
      case 'chatbot':
        // Ouvrir le chatbot
        break;
      case 'notifications':
        // Ouvrir les notifications
        break;
      case 'profile':
        // Ouvrir le profil
        break;
    }
  }
}
```

## Variables d'entrée (Inputs)

| Variable | Type | Défaut | Description |
|----------|------|--------|-------------|
| `logoSrc` | `string` | `'./assets/logo.svg'` | URL du logo affiché en haut |
| `logoAlt` | `string` | `'Logo'` | Texte alternatif du logo |
| `navItems` | `Array<NavItem>` | `[]` | Liste des items de navigation |
| `actionItems` | `Array<ActionItem>` | `[]` | Liste des items d'actions (bas) |
| `theme` | `'light' \| 'dark'` | `'light'` | Thème de la navbar |
| `activeItemId` | `string` | `null` | ID de l'item actuellement actif (two-way binding) |
| `animated` | `boolean` | `false` | Activer l'animation d'entrée |

### Structure NavItem

```typescript
interface NavItem {
  id: string;              // Identifiant unique
  icon: string;            // URL de l'icône
  alt: string;             // Texte alternatif
  isActive?: boolean;      // Item actif (optionnel)
  hasBadge?: boolean;      // Afficher un badge
  badgeCount?: number;     // Nombre à afficher dans le badge
}
```

### Structure ActionItem

```typescript
interface ActionItem {
  id: string;              // Identifiant unique
  icon: string;            // URL de l'icône ou image
  alt: string;             // Texte alternatif
  hasBadge?: boolean;      // Afficher un badge
  badgeCount?: number;     // Nombre à afficher dans le badge
  type?: string;           // Type spécial: 'notification', 'chatbot', 'profile'
}
```

## Événements (Outputs)

| Événement | Payload | Description |
|-----------|---------|-------------|
| `onNavItemClick` | `{ item: NavItem }` | Émis quand un item de navigation est cliqué |
| `onActionItemClick` | `{ item: ActionItem }` | Émis quand un item d'action est cliqué |

## Personnalisation CSS

Le composant utilise des variables CSS pour faciliter la personnalisation :

```css
:root {
  --navbar-width: 80px;                    /* Largeur de la navbar */
  --navbar-bg-color: #ffffff;              /* Couleur de fond */
  --navbar-shadow: 0 2px 8px rgba(0, 0, 0, 0.08); /* Ombre */
  --navbar-item-size: 48px;                /* Taille des items */
  --navbar-item-hover-bg: #f5f5f5;         /* Couleur hover */
  --navbar-item-active-bg: #e3f2fd;        /* Couleur item actif */
  --navbar-item-active-color: #1976d2;     /* Couleur indicateur actif */
  --navbar-logo-height: 60px;              /* Hauteur du logo */
  --navbar-padding: 16px;                  /* Padding interne */
  --navbar-gap: 8px;                       /* Espacement entre items */
  --navbar-badge-size: 8px;                /* Taille du badge */
  --navbar-badge-color: #f44336;           /* Couleur du badge */
  --navbar-transition: all 0.2s ease;      /* Transition */
}
```

### Surcharge des styles

Vous pouvez surcharger les styles dans votre page :

```css
navbar {
  --navbar-width: 100px;
  --navbar-bg-color: #f5f5f5;
  --navbar-item-active-color: #0071ce;
}
```

## Thème sombre

Pour activer le thème sombre :

```html
<navbar
  [theme]="'dark'"
  ...>
</navbar>
```

Le thème sombre modifie automatiquement les couleurs :
- Fond : `#1e1e1e`
- Items hover : `#2d2d2d`
- Items actifs : `#1a3a52`

## Responsive

Le composant s'adapte automatiquement aux différentes tailles d'écran :

### Desktop (> 768px)
- Navbar verticale fixe à gauche
- Largeur : 80px
- Items : 48px

### Tablette (768px - 576px)
- Navbar verticale réduite
- Largeur : 64px
- Items : 40px

### Mobile (< 576px)
- Navbar horizontale fixe en bas
- Hauteur : 64px
- Items en ligne

## Exemple complet d'intégration

```html
<!-- Dans votre page -->
<ion-content>
  <!-- Navbar fixe -->
  <navbar
    [logoSrc]="'./assets/logo-urssaf.svg'"
    [logoAlt]="'Logo URSSAF'"
    [navItems]="navigationItems"
    [actionItems]="actionsItems"
    [theme]="currentTheme"
    [(activeItemId)]="activeNav"
    [animated]="true"
    (onNavItemClick)="onNavClick($event)"
    (onActionItemClick)="onActionClick($event)">
  </navbar>

  <!-- Contenu principal avec padding pour la navbar -->
  <div class="main-content" style="margin-left: 80px;">
    <!-- Votre contenu ici -->
  </div>
</ion-content>
```

## Bonnes pratiques

1. **Icônes** : Utilisez des icônes SVG pour une meilleure qualité
2. **Accessibilité** : Toujours fournir un `alt` descriptif pour chaque item
3. **Performance** : Limitez le nombre d'items de navigation (5-7 max recommandé)
4. **Badges** : Utilisez les badges avec parcimonie pour les notifications importantes
5. **États actifs** : Maintenez toujours un seul item actif à la fois
6. **Responsive** : Testez sur différentes tailles d'écran

## Support

Pour toute question ou problème concernant ce composant :
- Consultez les exemples dans le projet c8oprj-lib-extended-components-ui-ngx
- Vérifiez la console pour les erreurs JavaScript
- Assurez-vous que les chemins des icônes sont corrects

## Changelog

### Version 1.0.0 (Novembre 2025)
- ✅ Création initiale du composant
- ✅ Support des items de navigation dynamiques
- ✅ Gestion des badges et notifications
- ✅ Thème light/dark
- ✅ Design responsive
- ✅ Événements personnalisables
- ✅ Animation d'entrée

