# Implémentation du Composant Navbar dans EspaceUnifie_SIRH

## ✅ Ce qui a été créé

### 1. Composant Navbar SharedComponent

**Fichier** : `_c8oProject/mobileSharedComponents/navbar.yaml`

**Caractéristiques** :
- 🎨 Sidebar de navigation verticale fixe
- 📱 Design responsive (desktop, tablette, mobile)
- ✨ Styles CSS intégrés avec variables personnalisables
- 🔄 Gestion des états actifs/hover
- 🔔 Support des badges et notifications
- 🎯 Événements personnalisables

**Variables d'entrée** :
- `logoSrc` : URL du logo
- `logoAlt` : Texte alternatif du logo
- `navItems` : Array des items de navigation
- `actionItems` : Array des items d'actions (bas de la navbar)
- `theme` : 'light' ou 'dark'
- `activeItemId` : ID de l'item actif (two-way binding)

**Événements sortants** :
- `onNavItemClick` : Émis quand un item de navigation est cliqué
- `onActionItemClick` : Émis quand un item d'action est cliqué

### 2. Intégration dans la Page

**Fichier** : `_c8oProject/mobilePages/Page.yaml`

**Variables de page ajoutées** :
- `navItems` : Contient les 4 items de navigation (Home, Applications, Demandes, Favoris)
- `actionItems` : Contient les 3 items d'actions (Chatbot, Notifications, Profil)
- `currentNav` : Stocke l'ID de l'item actif (par défaut: 'applications')

**Méthodes ajoutées** :
- `onNavClick(event)` : Gère les clics sur les items de navigation
- `onActionClick(event)` : Gère les clics sur les items d'actions

**Composant instancié** :
- `navbar_component` : Instance du SharedComponent avec toutes les variables bindées

## 📝 Structure des Données

### Format NavItem

```json
{
  "id": "home",
  "icon": "./assets/icons/home.svg",
  "alt": "Accueil",
  "isActive": false,
  "hasBadge": false,
  "badgeCount": 0  // Optionnel, si hasBadge = true
}
```

### Format ActionItem

```json
{
  "id": "notifications",
  "icon": "./assets/icons/bell.svg",
  "alt": "Notifications",
  "hasBadge": true,
  "badgeCount": 5,
  "type": "notification"  // Types: 'notification', 'chatbot', 'profile'
}
```

## 🎨 Exemple de Page avec Navbar

La navbar est maintenant configurée dans la Page avec :

### Items de Navigation
1. **Home** : Accueil de l'application
2. **Applications** : Liste des applications (actif par défaut)
3. **Mes demandes** : Formulaires et demandes (avec badge : 3)
4. **Favoris** : Applications favorites

### Items d'Actions
1. **Chatbot** : Assistant virtuel (avec indicateur vert)
2. **Notifications** : Centre de notifications (avec badge : 5)
3. **Profil** : Profil utilisateur (avec avatar)

## 🚀 Comment Utiliser

### Dans une Page Convertigo

```yaml
# 1. Définir les variables de page
↓navItems [ngx.components.UIPageVariable]: 
  value: '[{"id": "home", "icon": "...", "alt": "Accueil"}]'

↓actionItems [ngx.components.UIPageVariable]: 
  value: '[{"id": "profile", "icon": "...", "type": "profile"}]'

↓currentNav [ngx.components.UIPageVariable]: 
  value: '''home'''

# 2. Instancier le composant navbar
↓navbar_component [ngx.components.UIUseShared]: 
  sharedcomponent: EspaceUnifie_SIRH.navbar
  ↓logoSrc: plain:./assets/logo.svg
  ↓navItems: script:this.navItems
  ↓actionItems: script:this.actionItems
  ↓activeItemId: script:this.currentNav
  ↓onNavItemClick: 
    ↓CustomAction: this.onNavClick($event)
  ↓onActionItemClick: 
    ↓CustomAction: this.onActionClick($event)
```

### Méthodes de Gestion des Événements

```typescript
// Dans le scriptContent de votre page
onNavClick(event: any): void {
    console.log('Navigation clicked:', event.item);
    this.currentNav = event.item.id;
    
    // Router vers la page correspondante
    switch(event.item.id) {
        case 'home':
            // Navigation vers home
            this.router.c8o.nav.setRoot('HomePage');
            break;
        case 'applications':
            // Navigation vers applications
            this.router.c8o.nav.setRoot('ApplicationsPage');
            break;
        // ... autres cas
    }
}

onActionClick(event: any): void {
    console.log('Action clicked:', event.item);
    
    switch(event.item.id) {
        case 'chatbot':
            // Ouvrir le chatbot
            break;
        case 'notifications':
            // Ouvrir le panneau de notifications
            break;
        case 'profile':
            // Naviguer vers le profil
            break;
    }
}
```

## 🎨 Personnalisation CSS

Le composant utilise des variables CSS personnalisables :

```css
:host {
  --navbar-width: 80px;
  --navbar-bg-color: #ffffff;
  --navbar-item-size: 48px;
  --navbar-item-hover-bg: #f5f5f5;
  --navbar-item-active-bg: #e3f2fd;
  --navbar-item-active-color: #1976d2;
}
```

Pour personnaliser dans votre page, ajoutez un style :

```yaml
↓Style [ngx.components.UIStyle]:
  styleContent: |
    'navbar {
      --navbar-width: 100px;
      --navbar-bg-color: #f5f5f5;
      --navbar-item-active-color: #0071ce;
    }'
```

## 📱 Responsive Design

Le composant s'adapte automatiquement :

- **Desktop (> 768px)** : Sidebar verticale fixe à gauche (80px)
- **Tablette (768px - 576px)** : Sidebar réduite (64px)
- **Mobile (< 576px)** : Navbar horizontale fixe en bas (64px de hauteur)

## 🔍 Tester le Composant

1. **Recharger le projet** dans Convertigo Studio
2. **Lancer l'application** en mode test
3. **Vérifier** :
   - ✅ Le logo s'affiche en haut
   - ✅ Les 4 items de navigation sont visibles
   - ✅ L'item "Applications" est actif par défaut
   - ✅ Le badge "3" apparaît sur "Mes demandes"
   - ✅ Les 3 actions sont en bas (chatbot, notifications, profil)
   - ✅ Le badge "5" apparaît sur les notifications
   - ✅ Les clics déclenchent les événements dans la console

## 📦 Assets Nécessaires

Pour que la navbar s'affiche correctement, vous devez ajouter les icônes dans :

```
DisplayObjects/mobile/assets/
├── logo-urssaf.svg
├── icons/
│   ├── home.svg
│   ├── apps.svg
│   ├── forms.svg
│   ├── star.svg
│   ├── chatbot.svg
│   ├── bell.svg
└── images/
    └── avatar-default.jpg
```

## 🐛 Résolution de Problèmes

### La navbar ne s'affiche pas
- Vérifier que les chemins des icônes sont corrects
- Vérifier que `navItems` et `actionItems` sont bien des arrays JSON
- Vérifier la console pour les erreurs

### Les clics ne fonctionnent pas
- Vérifier que les méthodes `onNavClick` et `onActionClick` sont définies dans la page
- Vérifier que les événements sont bien bindés dans le composant

### Les badges ne s'affichent pas
- Vérifier que `hasBadge: true` est défini
- Vérifier que `badgeCount` contient un nombre

## 📚 Documentation Complète

Voir : `NAVBAR_COMPONENT_DOC.md` pour la documentation détaillée du composant.

## 🎉 Prochaines Étapes

1. **Ajouter les assets** (icônes et logo)
2. **Implémenter la navigation** dans les méthodes de callback
3. **Personnaliser les couleurs** selon votre charte graphique
4. **Ajouter d'autres pages** et lier avec la navbar
5. **Tester sur mobile** pour valider le responsive

## ✨ Exemple Complet en Action

Votre page contient maintenant :
- ✅ Une navbar fonctionnelle avec 4 items de navigation
- ✅ 3 actions en bas (chatbot, notifications, profil)
- ✅ Badges de notifications (3 demandes, 5 notifications)
- ✅ Gestion des clics avec événements
- ✅ État actif sur "Applications"
- ✅ Design responsive automatique

Rechargez le projet et testez ! 🚀

