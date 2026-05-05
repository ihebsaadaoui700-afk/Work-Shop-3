# 💡 SuggApp — Workshop n°3 : Routage & Lazy Loading (Angular 16)

Projet de correction du **Workshop n°3** réalisé dans le cadre du cours Angular à ESPRIT (Année Universitaire 2025-2026).

---

## 🚀 Lancer le projet

```bash
# 1. Installer les dépendances
npm install

# 2. Démarrer le serveur de développement
ng serve

# 3. Ouvrir dans le navigateur
# http://localhost:4200
```

---

## 📁 Structure du projet

```
src/app/
├── core/
│   ├── header/          → Barre de navigation (RouterLink, routerLinkActive)
│   ├── home/            → Page d'accueil (route /home)
│   └── notfound/        → Page 404 (route **)
│
├── features/
│   ├── suggestions/     → Module lazy-loaded (route /suggestions)
│   │   ├── suggestion-list/     → Liste des suggestions
│   │   ├── suggestion-details/  → Détail d'une suggestion (/suggestions/:id)
│   │   ├── suggestions.module.ts
│   │   └── suggestions-routing.module.ts
│   │
│   └── users/           → Module lazy-loaded (route /users)
│
├── shared/
│   └── models/
│       └── suggestion.model.ts  → Interface TypeScript
│
├── services/
│   └── suggestion.service.ts    → Service de données
│
├── app-routing.module.ts        → Routes principales + lazy loading
└── app.module.ts
```

---

## 📚 Concepts Angular couverts

### Partie 1 — Routage simple

| Concept | Fichier | Explication |
|---|---|---|
| `RouterModule.forRoot()` | `app-routing.module.ts` | Configure les routes au niveau racine de l'application |
| `redirectTo` | `app-routing.module.ts` | Route par défaut : redirige `''` vers `/home` |
| `path: '**'` | `app-routing.module.ts` | Route wildcard : capture toute URL inconnue → 404 |
| `RouterLink` | `header.component.html` | Directive pour les liens de navigation SPA (sans rechargement) |
| `routerLinkActive` | `header.component.html` | Ajoute une classe CSS sur le lien de la route active |
| `RouterOutlet` | `app.component.html` | Zone d'affichage des composants routés |

### Partie 2 — Lazy Loading

| Concept | Fichier | Explication |
|---|---|---|
| `loadChildren` | `app-routing.module.ts` | Charge le module `SuggestionsModule` à la demande (lazy) |
| `RouterModule.forChild()` | `suggestions-routing.module.ts` | Configure les routes enfants d'un module fonctionnel |
| `ActivatedRoute` | `suggestion-details.component.ts` | Service pour lire les paramètres de l'URL active (`:id`) |
| `Router` | `suggestion-list.component.ts` | Service pour la navigation programmatique |
| Route paramétrée `:id` | `suggestions-routing.module.ts` | Route dynamique : `/suggestions/3` → id = 3 |

---

## 🗺️ Table des routes

| URL | Composant | Module | Type |
|---|---|---|---|
| `/` | — | AppModule | Redirection vers `/home` |
| `/home` | `HomeComponent` | AppModule | Route statique |
| `/suggestions` | `SuggestionListComponent` | SuggestionsModule (lazy) | Route lazy |
| `/suggestions/:id` | `SuggestionDetailsComponent` | SuggestionsModule (lazy) | Route paramétrée |
| `/users` | `UsersComponent` | UsersModule (lazy) | Route lazy |
| `/**` | `NotfoundComponent` | AppModule | Wildcard 404 |

---

## 🔑 Points importants à retenir

1. **`forRoot()` vs `forChild()`** : `forRoot()` s'utilise une seule fois dans `AppModule`. `forChild()` s'utilise dans chaque module fonctionnel.

2. **Lazy Loading** : le module `SuggestionsModule` n'est chargé par le navigateur **que** lorsque l'utilisateur navigue vers `/suggestions`. Cela améliore les performances.

3. **`ActivatedRoute.snapshot.paramMap.get('id')`** : permet de lire le paramètre `:id` depuis l'URL au moment du chargement du composant.

4. **`RouterLink` vs `Router.navigate()`** :
   - `RouterLink` → utilisé dans le **template HTML** (attribut sur `<a>` ou `<button>`)
   - `Router.navigate()` → utilisé dans le **TypeScript** (navigation programmatique)
