# 📋 Guide d'utilisation du composant navbarV2

## ✨ Fonctionnalités

Le composant `navbarV2` est une **navbar interactive complète** avec :

✅ **Sidebar de navigation** avec logo et items  
✅ **Modale Chatbot** avec suggestions interactives  
✅ **Modale Notifications** avec liste dynamique  
✅ **Badge de notifications** (pastille rouge)  
✅ **Navigation active** (highlight de l'item actif)  
✅ **Événements personnalisés** pour toutes les interactions  

---

## 🔧 Variables d'entrée

### 1. `logoUrl` (string)
URL du logo affiché en haut de la sidebar.

**Valeur par défaut :** `'./DisplayObjects/mobile/assets/logo-urssaf.svg'`

---

### 2. `navItems` (array)
Liste des items de navigation principaux.

**Format :**
```typescript
[
  {
    id: string,        // Identifiant unique
    icon: string,      // Chemin vers l'icône SVG
    alt: string        // Texte alternatif
  }
]
```

**Exemple :**
```typescript
[
  {"id": "home", "icon": "assets/home/icon-nav-home.svg", "alt": "Accueil"},
  {"id": "apps", "icon": "assets/home/icon-nav-applications.svg", "alt": "Applications"},
  {"id": "demandes", "icon": "assets/home/icon-nav-demandes.svg", "alt": "Demandes"},
  {"id": "settings", "icon": "assets/home/icon-nav-settings.svg", "alt": "Paramètres"}
]
```

---

### 3. `actionItems` (array)
Liste des items d'action (en bas de la sidebar).

**Format :**
```typescript
[
  {
    id: string,
    icon: string,
    alt: string,
    badgeCount?: number,
    type?: string
  }
]
```

**Exemple :**
```typescript
[
  {"id": "chatbot", "icon": "assets/home/icon-chatbot.svg", "alt": "Chatbot"},
  {"id": "notif", "icon": "assets/home/icon-nav-notifications.svg", "alt": "Notifications", "badgeCount": 5},
  {"id": "profile", "icon": "assets/icons/user.svg", "alt": "Profil", "type": "profile"}
]
```

---

### 4. `activeItemId` (string | null)
ID de l'item actuellement actif (pour le highlight).

**Two-way binding** : émet automatiquement les changements.

**Exemple :** `'apps'`

---

### 5. `notificationsData` (array)
Liste des notifications à afficher dans la modale.

**Format :**
```typescript
[
  {
    title: string,      // Titre de la notification
    desc: string,       // Description
    iconType: string    // Type d'icône (badge, parking, heuresup, mobilite, mobilier)
  }
]
```

**Exemple :**
```typescript
[
  {"title": "Badges", "desc": "John Doe a refusé votre demande", "iconType": "badge"},
  {"title": "Parking", "desc": "John Doe a validé votre demande", "iconType": "parking"},
  {"title": "Heures Supp", "desc": "Vous avez une action à réaliser", "iconType": "heuresup"}
]
```

---

### 6. `chatbotSuggestions` (array of strings)
Liste des suggestions affichées dans le chatbot.

**Valeur par défaut :**
```typescript
[
  "Mes heures supplémentaires",
  "Statut de ma demande de badge",
  "Réserver un parking",
  "Aide et documentation"
]
```

---

### 7. `showNotificationBadge` (boolean)
Afficher ou masquer le badge rouge sur l'icône notifications.

**Valeur par défaut :** `true`

---

## 📡 Événements

### 1. `onNavItemClick`
Émis quand un item de navigation est cliqué.

**Payload :** `{item: navItem}`

---

### 2. `onActionItemClick`
Émis quand un item d'action est cliqué.

**Payload :** `{item: actionItem}`

---

### 3. `onNotificationClick`
Émis quand une notification est cliquée dans la modale.

**Payload :** `{notification: notificationData}`

---

### 4. `onChatbotSuggestionClick`
Émis quand une suggestion du chatbot est cliquée.

**Payload :** `{suggestion: string}`

---

## 💻 Exemple d'utilisation dans Page1.yaml

### Étape 1 : Ajouter les variables de page

```yaml
scriptContent:
  - xmlizable:
    - ↑classname: com.twinsoft.convertigo.beans.common.FormatedContent
    - com.twinsoft.convertigo.beans.common.FormatedContent:
      →: |
        '/*Begin_c8o_PageDeclaration*/
        	navItemsData = [
        		{"id": "home", "icon": "assets/home/icon-nav-home.svg", "alt": "Accueil"}, 
        		{"id": "apps", "icon": "assets/home/icon-nav-applications.svg", "alt": "Applications"}, 
        		{"id": "demandes", "icon": "assets/home/icon-nav-demandes.svg", "alt": "Demandes"},
        		{"id": "settings", "icon": "assets/home/icon-nav-settings.svg", "alt": "Paramètres"}
        	];
        	
        	actionItemsData = [];
        	
        	currentNavId = ''apps'';
        	
        	notificationsData = [
        		{"title": "Badges", "desc": "John Doe a refusé votre demande", "iconType": "badge"},
        		{"title": "Parking", "desc": "John Doe a validé votre demande", "iconType": "parking"},
        		{"title": "Heures Supp", "desc": "Vous avez une action à réaliser", "iconType": "heuresup"}
        	];
        	/*End_c8o_PageDeclaration*/
        /*Begin_c8o_PageFunction*/
        	handleNavClick(event: any) {
        		console.log('Nav clicked:', event.item);
        		this.currentNavId = event.item.id;
        	}
        	
        	handleNotifClick(event: any) {
        		console.log('Notification clicked:', event.notification);
        	}
        	
        	handleChatbotClick(event: any) {
        		console.log('Chatbot suggestion:', event.suggestion);
        	}
        	/*End_c8o_PageFunction*/
        '
```

---

### Étape 2 : Utiliser le composant

```yaml
↓UseSharedComponentV2 [ngx.components.UIUseShared-XXXXXX]:
  sharedcomponent: EspaceUnifie_SIRH.Application.NgxApp.navbarV2
  ↓logoUrl [ngx.components.UIUseVariable-XXXXXX]:
    varValue:
      - xmlizable:
        - ↑classname: com.twinsoft.convertigo.beans.ngx.components.MobileSmartSourceType
        - MobileSmartSourceType: script:'./DisplayObjects/mobile/assets/logo-urssaf.svg'
  ↓navItems [ngx.components.UIUseVariable-XXXXXX]:
    varValue:
      - xmlizable:
        - ↑classname: com.twinsoft.convertigo.beans.ngx.components.MobileSmartSourceType
        - MobileSmartSourceType: script:this.navItemsData
  ↓actionItems [ngx.components.UIUseVariable-XXXXXX]:
    varValue:
      - xmlizable:
        - ↑classname: com.twinsoft.convertigo.beans.ngx.components.MobileSmartSourceType
        - MobileSmartSourceType: script:this.actionItemsData
  ↓activeItemId [ngx.components.UIUseVariable-XXXXXX]:
    varValue:
      - xmlizable:
        - ↑classname: com.twinsoft.convertigo.beans.ngx.components.MobileSmartSourceType
        - MobileSmartSourceType: script:this.currentNavId
  ↓notificationsData [ngx.components.UIUseVariable-XXXXXX]:
    varValue:
      - xmlizable:
        - ↑classname: com.twinsoft.convertigo.beans.ngx.components.MobileSmartSourceType
        - MobileSmartSourceType: script:this.notificationsData
  ↓chatbotSuggestions [ngx.components.UIUseVariable-XXXXXX]:
    varValue:
      - xmlizable:
        - ↑classname: com.twinsoft.convertigo.beans.ngx.components.MobileSmartSourceType
        - MobileSmartSourceType: script:["Mes heures sup", "Demande badge", "Réserver parking"]
  ↓showNotificationBadge [ngx.components.UIUseVariable-XXXXXX]:
    varValue:
      - xmlizable:
        - ↑classname: com.twinsoft.convertigo.beans.ngx.components.MobileSmartSourceType
        - MobileSmartSourceType: script:true
  ↓Event1 [ngx.components.UIControlEvent-XXXXXX]:
    attrName: (onNavItemClick)
    eventName: onNavItemClick
    # Ajoutez une CustomAction avec : this.handleNavClick($event)
  ↓Event2 [ngx.components.UIControlEvent-XXXXXX]:
    attrName: (onNotificationClick)
    eventName: onNotificationClick
    # Ajoutez une CustomAction avec : this.handleNotifClick($event)
  ↓Event3 [ngx.components.UIControlEvent-XXXXXX]:
    attrName: (onChatbotSuggestionClick)
    eventName: onChatbotSuggestionClick
    # Ajoutez une CustomAction avec : this.handleChatbotClick($event)
```

---

## 🎯 Différences avec `navbar` (v1)

| Fonctionnalité | navbar v1 | navbarV2 |
|----------------|-----------|----------|
| Structure HTML | Simple | Complète avec modales |
| Chatbot | ❌ | ✅ Modale interactive |
| Notifications | ❌ | ✅ Liste dynamique |
| Toggles CSS | ❌ | ✅ Inputs checkbox |
| Suggestions | ❌ | ✅ Chatbot suggestions |
| Badge notifications | Static | ✅ Dynamique |

---

## 🚀 Prochaines étapes

1. **Rechargez le projet** Convertigo
2. **Créez une nouvelle page** de test
3. **Ajoutez le composant** `navbarV2` avec les variables
4. **Testez les interactions** :
   - Clic sur icône chatbot → Modale s'ouvre
   - Clic sur icône notifications → Modale s'ouvre
   - Clic sur suggestions → Événements émis
   - Clic sur notifications → Événements émis

---

## 📝 Notes importantes

⚠️ **Les inputs checkbox doivent être au même niveau que `.app-container`** pour que les toggles CSS fonctionnent.

⚠️ **Les modales sont positionnées en `fixed`** donc elles apparaissent au-dessus du contenu.

⚠️ **Les événements nécessitent des CustomActions** dans la page pour gérer la logique métier.

✅ **Le composant est 100% réutilisable** dans toutes vos pages !

