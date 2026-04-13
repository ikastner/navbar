# 🏗️ Architecture des Composants Réutilisables

## ✨ Vue d'ensemble

Vous disposez maintenant de **4 composants réutilisables** pour construire vos pages :

| Composant | Description | Variables | Events |
|-----------|-------------|-----------|--------|
| **navbar** | Sidebar de navigation | logoUrl, navItems, actionItems, activeItemId, theme | onNavItemClick, onActionItemClick |
| **chatbotModal** | Modale assistant chatbot | suggestions, userName | onSuggestionClick |
| **notificationsModal** | Modale notifications | notifications | onNotificationClick |
| **footer** | Footer URSSAF | copyrightText, copyrightSubText | - |

---

## 🏛️ Structure d'une Page Type

Voici la structure HTML recommandée pour assembler ces composants :

```html
<body>
  <!-- 1. TOGGLES CSS (checkboxes cachées) -->
  <input type="checkbox" id="chatbot-toggle" class="chatbot-toggle" />
  <input type="checkbox" id="notifications-toggle" class="notifications-toggle" />
  
  <!-- 2. CONTAINER PRINCIPAL -->
  <div class="app-container">
    
    <!-- 3. NAVBAR (composant) -->
    <espaceunifie_sirh-navbar
      [logoUrl]="'assets/home/logo-urssaf-sidebar.svg'"
      [navItems]="navItemsData"
      [actionItems]="actionItemsData"
      [(activeItemId)]="currentNavId"
      (onNavItemClick)="handleNavClick($event)">
    </espaceunifie_sirh-navbar>
    
    <!-- 4. MODALES (composants) -->
    <espaceunifie_sirh-chatbotModal
      [suggestions]="chatbotSuggestions"
      [userName]="'Romain'"
      (onSuggestionClick)="handleChatbotClick($event)">
    </espaceunifie_sirh-chatbotModal>
    
    <espaceunifie_sirh-notificationsModal
      [notifications]="notificationsData"
      (onNotificationClick)="handleNotifClick($event)">
    </espaceunifie_sirh-notificationsModal>
    
    <!-- 5. VOTRE CONTENU PERSONNALISÉ -->
    <main class="main-content">
      <h1>Mon contenu personnalisé</h1>
      <!-- Vos cartes, formulaires, etc. -->
    </main>
    
  </div>
  
  <!-- 6. FOOTER (composant) -->
  <espaceunifie_sirh-footer
    [copyrightText]="'Espace Unifié version 1.0.2'"
    [copyrightSubText]="'Urssaf Caisse nationale DRH/DAFA-RAD 2025-2026'">
  </espaceunifie_sirh-footer>
</body>
```

---

## 📋 Configuration dans Page.yaml (Convertigo)

### Étape 1 : Ajouter les variables de page

Dans le `scriptContent` de votre page :

```typescript
/*Begin_c8o_PageDeclaration*/
	// Données pour la navbar
	navItemsData = [
		{"id": "home", "icon": "assets/home/icon-nav-home.svg", "alt": "Accueil"}, 
		{"id": "apps", "icon": "assets/home/icon-nav-applications.svg", "alt": "Applications"}, 
		{"id": "demandes", "icon": "assets/home/icon-nav-demandes.svg", "alt": "Demandes"},
		{"id": "settings", "icon": "assets/home/icon-nav-settings.svg", "alt": "Paramètres"}
	];
	
	actionItemsData = []; // Vide car les actions sont dans la navbar directement
	
	currentNavId = 'apps';
	
	// Données pour chatbot
	chatbotSuggestions = [
		"Mes heures supplémentaires",
		"Statut de ma demande de badge",
		"Réserver un parking",
		"Aide et documentation"
	];
	
	// Données pour notifications
	notificationsData = [
		{"title": "Badges", "desc": "John Doe a refusé votre demande", "iconType": "badge"},
		{"title": "Parking", "desc": "John Doe a validé votre demande", "iconType": "parking"},
		{"title": "Heures Supp", "desc": "Vous avez une action à réaliser", "iconType": "heuresup"}
	];
	/*End_c8o_PageDeclaration*/

/*Begin_c8o_PageFunction*/
	handleNavClick(event: any) {
		console.log('Navigation clicked:', event.item);
		this.currentNavId = event.item.id;
		// Ajoutez votre logique de navigation ici
	}
	
	handleChatbotClick(event: any) {
		console.log('Chatbot suggestion:', event.suggestion);
		// Ajoutez votre logique chatbot ici
	}
	
	handleNotifClick(event: any) {
		console.log('Notification clicked:', event.notification);
		// Ajoutez votre logique de notification ici
	}
	/*End_c8o_PageFunction*/
```

---

### Étape 2 : Structure YAML de la page

```yaml
↓PageEvent [ngx.components.UIPageEvent-XXXXX]: 

# 1. TOGGLES CSS
↓chatbotToggle [ngx.components.UIElement-XXXXX]:
  selfClose: true
  tagName: input
  ↓Attr [ngx.components.UIAttribute-XXXXX]:
    attrName: type
    attrValue:
      - xmlizable:
        - ↑classname: com.twinsoft.convertigo.beans.ngx.components.MobileSmartSourceType
        - MobileSmartSourceType: plain:checkbox
  ↓Attr1 [ngx.components.UIAttribute-XXXXX]:
    attrName: id
    attrValue:
      - xmlizable:
        - ↑classname: com.twinsoft.convertigo.beans.ngx.components.MobileSmartSourceType
        - MobileSmartSourceType: plain:chatbot-toggle
  ↓Attr2 [ngx.components.UIAttribute-XXXXX]:
    attrName: class
    attrValue:
      - xmlizable:
        - ↑classname: com.twinsoft.convertigo.beans.ngx.components.MobileSmartSourceType
        - MobileSmartSourceType: plain:chatbot-toggle

↓notifToggle [ngx.components.UIElement-XXXXX]:
  selfClose: true
  tagName: input
  ↓Attr [ngx.components.UIAttribute-XXXXX]:
    attrName: type
    attrValue:
      - xmlizable:
        - ↑classname: com.twinsoft.convertigo.beans.ngx.components.MobileSmartSourceType
        - MobileSmartSourceType: plain:checkbox
  ↓Attr1 [ngx.components.UIAttribute-XXXXX]:
    attrName: id
    attrValue:
      - xmlizable:
        - ↑classname: com.twinsoft.convertigo.beans.ngx.components.MobileSmartSourceType
        - MobileSmartSourceType: plain:notifications-toggle
  ↓Attr2 [ngx.components.UIAttribute-XXXXX]:
    attrName: class
    attrValue:
      - xmlizable:
        - ↑classname: com.twinsoft.convertigo.beans.ngx.components.MobileSmartSourceType
        - MobileSmartSourceType: plain:notifications-toggle

# 2. APP CONTAINER
↓appContainer [ngx.components.UIElement-XXXXX]:
  tagName: div
  ↓Attr [ngx.components.UIAttribute-XXXXX]:
    attrName: class
    attrValue:
      - xmlizable:
        - ↑classname: com.twinsoft.convertigo.beans.ngx.components.MobileSmartSourceType
        - MobileSmartSourceType: plain:app-container
  
  # 3. NAVBAR COMPOSANT
  ↓UseNavbar [ngx.components.UIUseShared-XXXXX]:
    sharedcomponent: EspaceUnifie_SIRH.Application.NgxApp.navbar
    ↓logoUrl [ngx.components.UIUseVariable-XXXXX]:
      varValue:
        - xmlizable:
          - ↑classname: com.twinsoft.convertigo.beans.ngx.components.MobileSmartSourceType
          - MobileSmartSourceType: script:'assets/home/logo-urssaf-sidebar.svg'
    ↓navItems [ngx.components.UIUseVariable-XXXXX]:
      varValue:
        - xmlizable:
          - ↑classname: com.twinsoft.convertigo.beans.ngx.components.MobileSmartSourceType
          - MobileSmartSourceType: script:this.navItemsData
    # ... etc
  
  # 4. CHATBOT MODAL COMPOSANT
  ↓UseChatbot [ngx.components.UIUseShared-XXXXX]:
    sharedcomponent: EspaceUnifie_SIRH.Application.NgxApp.chatbotModal
    ↓suggestions [ngx.components.UIUseVariable-XXXXX]:
      varValue:
        - xmlizable:
          - ↑classname: com.twinsoft.convertigo.beans.ngx.components.MobileSmartSourceType
          - MobileSmartSourceType: script:this.chatbotSuggestions
    ↓userName [ngx.components.UIUseVariable-XXXXX]:
      varValue:
        - xmlizable:
          - ↑classname: com.twinsoft.convertigo.beans.ngx.components.MobileSmartSourceType
          - MobileSmartSourceType: script:'Romain'
  
  # 5. NOTIFICATIONS MODAL COMPOSANT
  ↓UseNotifications [ngx.components.UIUseShared-XXXXX]:
    sharedcomponent: EspaceUnifie_SIRH.Application.NgxApp.notificationsModal
    ↓notifications [ngx.components.UIUseVariable-XXXXX]:
      varValue:
        - xmlizable:
          - ↑classname: com.twinsoft.convertigo.beans.ngx.components.MobileSmartSourceType
          - MobileSmartSourceType: script:this.notificationsData
  
  # 6. VOTRE CONTENU PERSONNALISÉ
  ↓mainContent [ngx.components.UIElement-XXXXX]:
    tagName: main
    ↓Attr [ngx.components.UIAttribute-XXXXX]:
      attrName: class
      attrValue:
        - xmlizable:
          - ↑classname: com.twinsoft.convertigo.beans.ngx.components.MobileSmartSourceType
          - MobileSmartSourceType: plain:main-content
    # ICI : Ajoutez votre contenu personnalisé (cartes, formulaires, etc.)

# 7. FOOTER COMPOSANT
↓UseFooter [ngx.components.UIUseShared-XXXXX]:
  sharedcomponent: EspaceUnifie_SIRH.Application.NgxApp.footer
  ↓copyrightText [ngx.components.UIUseVariable-XXXXX]:
    varValue:
      - xmlizable:
        - ↑classname: com.twinsoft.convertigo.beans.ngx.components.MobileSmartSourceType
        - MobileSmartSourceType: script:'Espace Unifié version 1.0.2'
```

---

## 🎯 CSS Requis

Ajoutez ces styles **globaux** (dans le Style de l'application ou de la page) :

```css
/* Cacher les toggles */
.chatbot-toggle,
.notifications-toggle {
  display: none;
}

/* App container */
.app-container {
  display: flex;
  flex-direction: row;
  gap: 0px;
  align-items: stretch;
  justify-content: flex-start;
  flex: 1;
  position: relative;
  overflow: visible;
}

/* Main content */
.main-content {
  background: #ffffff;
  padding: 32px 24px 24px 32px;
  display: flex;
  flex-direction: column;
  gap: 20px;
  align-items: flex-start;
  justify-content: flex-start;
  position: relative;
  overflow-y: auto;
  flex: 1;
}
```

---

## 🚀 Avantages de cette Architecture

✅ **Composants 100% réutilisables** : Utilisez navbar, footer, modales dans n'importe quelle page  
✅ **Slot de contenu** : `main.main-content` est votre espace personnalisable  
✅ **Modales interactives** : Chatbot et notifications fonctionnent via toggles CSS  
✅ **Navigation dynamique** : Données injectées via variables de page  
✅ **Responsive** : Tous les composants sont déjà responsive  
✅ **Événements personnalisés** : Réagissez aux clics utilisateur  

---

## 📝 Exemple Concret : Page Simple

### Dans Page1.yaml (Convertigo Studio) :

1. **Créez les inputs checkboxes** (chatbot-toggle, notifications-toggle)
2. **Créez un div.app-container**
3. **Ajoutez le composant navbar** dedans (clic droit → Use Shared Component)
4. **Ajoutez les modales** dedans (chatbotModal, notificationsModal)
5. **Ajoutez votre main.main-content** dedans
6. **Ajoutez le composant footer** APRÈS le app-container

### Résultat :

Une page avec sidebar de navigation, modales chatbot/notifications, votre contenu au centre, et footer en bas !

---

## 🎨 Personnalisation

### Changer les icônes de navigation

Modifiez `navItemsData` dans votre page :

```typescript
navItemsData = [
  {"id": "dashboard", "icon": "assets/icons/dashboard.svg", "alt": "Dashboard"},
  {"id": "reports", "icon": "assets/icons/reports.svg", "alt": "Rapports"}
];
```

### Changer les notifications

Modifiez `notificationsData` :

```typescript
notificationsData = [
  {"title": "Nouveau message", "desc": "Vous avez reçu un message", "iconType": "badge"}
];
```

### Changer le footer

Passez vos propres textes au composant :

```yaml
↓copyrightText [ngx.components.UIUseVariable-XXXXX]:
  varValue:
    - xmlizable:
      - ↑classname: com.twinsoft.convertigo.beans.ngx.components.MobileSmartSourceType
      - MobileSmartSourceType: script:'Ma version 2.0.0'
```

---

## 🔥 Fonctionnement des Modales

Les modales utilisent des **toggles CSS purs** (pas de JavaScript) :

1. Clic sur icône chatbot → Active le checkbox `#chatbot-toggle`
2. CSS détecte `:checked` → Affiche la modale (opacity: 1, visibility: visible)
3. Clic en dehors ou sur X → Désactive le checkbox → Cache la modale

**Avantage :** Performances excellentes, pas de gestion d'état complexe !

---

## 💡 Prochaines Étapes

1. ✅ Rechargez votre projet Convertigo
2. ✅ Vérifiez que les 4 composants sont bien chargés
3. 🔧 Créez une nouvelle page de test
4. 🎨 Assemblez les composants selon la structure ci-dessus
5. 🚀 Testez les interactions (clics, modales, navigation)

---

## 🆘 Aide

Si vous voulez que je configure `Page1.yaml` avec tous ces composants assemblés, dites-le-moi ! Je peux créer la structure complète pour vous.

