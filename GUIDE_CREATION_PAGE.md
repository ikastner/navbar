# 🚀 Guide : Créer une Nouvelle Page avec Layout Complet

## ✨ Vous voulez créer une nouvelle page avec navbar + modales + footer ?

Suivez ces **4 étapes simples** !

---

## 📋 Étape 1 : Créer une nouvelle page dans Convertigo Studio

1. Clic droit sur `NgxApp` → **New** → **Page Component**
2. Nommez votre page (ex: `PageApplications`)
3. Configurez le segment (ex: `path-to-applications`)

---

## 📋 Étape 2 : Copier le scriptContent de Page1

Dans le **TypeScript** de votre nouvelle page, copiez cette structure :

```typescript
'/*Begin_c8o_PageImport*/
/*End_c8o_PageImport*/
/*Begin_c8o_PageDeclaration*/
	// Données pour la navbar
	navItemsData = [
		{"id": "home", "icon": "assets/home/icon-nav-home.svg", "alt": "Accueil"}, 
		{"id": "apps", "icon": "assets/home/icon-nav-applications.svg", "alt": "Applications"}, 
		{"id": "demandes", "icon": "assets/home/icon-nav-demandes.svg", "alt": "Demandes"},
		{"id": "settings", "icon": "assets/home/icon-nav-settings.svg", "alt": "Paramètres"}
	];
	
	actionItemsData = [];
	currentNavId = 'apps'; // Item actif par défaut
	
	// Données pour les notifications (à personnaliser)
	notificationsData = [
		{"title": "Notification 1", "desc": "Description...", "iconType": "badge"}
	];
	
	// Suggestions du chatbot (à personnaliser)
	chatbotSuggestions = [
		"Suggestion 1",
		"Suggestion 2",
		"Suggestion 3"
	];
	
	/*End_c8o_PageDeclaration*/
/*Begin_c8o_PageConstructor*/
		/*End_c8o_PageConstructor*/
/*Begin_c8o_PageFunction*/
	handleNavClick(event: any) {
		console.log('Navigation clicked:', event.item);
		this.currentNavId = event.item.id;
		// Ajoutez votre logique de navigation
	}
	
	handleNotifClick(event: any) {
		console.log('Notification clicked:', event.notification);
		// Ajoutez votre logique de notification
	}
	
	handleChatbotClick(event: any) {
		console.log('Chatbot suggestion:', event.suggestion);
		// Ajoutez votre logique chatbot
	}
	/*End_c8o_PageFunction*/
'
```

---

## 📋 Étape 3 : Ajouter les éléments UI

Dans l'**arbre UI** de votre page, ajoutez dans cet ordre :

### 3.1 Les Toggles CSS (2 inputs checkbox)

**Toggle Chatbot :**
- Type: `UIElement`
- Tag: `input`
- Attributes:
  - `type` = `checkbox`
  - `id` = `chatbot-toggle`
  - `class` = `chatbot-toggle`
  - `selfClose` = `true`

**Toggle Notifications :**
- Type: `UIElement`
- Tag: `input`
- Attributes:
  - `type` = `checkbox`
  - `id` = `notifications-toggle`
  - `class` = `notifications-toggle`
  - `selfClose` = `true`

---

### 3.2 Le Container Principal

**App Container :**
- Type: `UIElement`
- Tag: `div`
- Attribute `class` = `app-container`

**DANS ce div, ajoutez :**

---

### 3.3 Le Composant Navbar

- Type: `UIUseShared`
- Shared Component: `EspaceUnifie_SIRH.Application.NgxApp.navbar`
- Variables:
  - `logoUrl` = `'assets/home/logo-urssaf-sidebar.svg'`
  - `navItems` = `this.navItemsData`
  - `actionItems` = `this.actionItemsData`
  - `activeItemId` = `this.currentNavId`
  - `theme` = `'light'`
- Events:
  - `onNavItemClick` → CustomAction : `this.handleNavClick($event);`

---

### 3.4 Le Composant Chatbot Modal

- Type: `UIUseShared`
- Shared Component: `EspaceUnifie_SIRH.Application.NgxApp.chatbotModal`
- Variables:
  - `suggestions` = `this.chatbotSuggestions`
  - `userName` = `'VotreNom'`
- Events:
  - `onSuggestionClick` → CustomAction : `this.handleChatbotClick($event);`

---

### 3.5 Le Composant Notifications Modal

- Type: `UIUseShared`
- Shared Component: `EspaceUnifie_SIRH.Application.NgxApp.notificationsModal`
- Variables:
  - `notifications` = `this.notificationsData`
- Events:
  - `onNotificationClick` → CustomAction : `this.handleNotifClick($event);`

---

### 3.6 Le Contenu Principal (Main)

- Type: `UIElement`
- Tag: `main`
- Attribute `class` = `main-content`

**DANS ce main, ajoutez votre contenu personnalisé :**
- Headers (`h1`, `h2`)
- Cartes d'applications
- Formulaires
- Tableaux AgGrid
- Etc.

---

### 3.7 Le Composant Footer (APRÈS app-container)

- Type: `UIUseShared`
- Shared Component: `EspaceUnifie_SIRH.Application.NgxApp.footer`
- Variables:
  - `copyrightText` = `'Votre texte de copyright'`
  - `copyrightSubText` = `'Sous-texte'`

---

## 📋 Étape 4 : Ajouter les Styles CSS

Dans le `Style` de votre page, ajoutez :

```css
.chatbot-toggle,
.notifications-toggle {
  display: none;
}

.app-container {
  display: flex;
  flex-direction: row;
  gap: 0px;
  align-items: stretch;
  justify-content: flex-start;
  flex: 1;
  position: relative;
  min-height: calc(100vh - 100px);
  overflow: visible;
}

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

.page-title {
  color: #1a428a;
  font-family: "Montserrat", sans-serif;
  font-size: 32px;
  font-weight: 700;
  line-height: 1.3;
}
```

---

## ✅ Checklist Finale

Avant de tester votre page :

- [ ] TypeScript scriptContent ajouté avec variables et fonctions
- [ ] 2 inputs checkbox (chatbot-toggle, notifications-toggle) créés
- [ ] div.app-container créé
- [ ] Composant navbar ajouté dans app-container
- [ ] Composant chatbotModal ajouté dans app-container
- [ ] Composant notificationsModal ajouté dans app-container
- [ ] Element main.main-content créé dans app-container
- [ ] Composant footer ajouté APRÈS app-container
- [ ] Styles CSS ajoutés

---

## 🎯 Résultat Attendu

Une fois ces étapes complétées, vous aurez une page professionnelle avec :

✨ Sidebar de navigation fixe à gauche  
💬 Chatbot accessible par clic  
🔔 Notifications accessibles par clic  
📄 Contenu personnalisable au centre  
🏢 Footer URSSAF en bas  

---

## 🔄 Pour les Pages Suivantes

Pour créer d'autres pages, **copiez simplement Page1.yaml** et :
1. Changez le `segment` et le `title`
2. Modifiez le contenu du `main`
3. Ajustez les données (navItems, notifications, etc.)

**Tous vos composants sont réutilisables !** 🎉

---

## 🆘 Besoin d'Aide ?

Si vous voulez que je crée une autre page exemple ou que j'ajoute du contenu spécifique dans le main de Page1, dites-le-moi !

