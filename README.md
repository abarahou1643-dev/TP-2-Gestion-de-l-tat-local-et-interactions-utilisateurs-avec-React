
# TP React - Gestion d'État avec useState et useEffect

##  Accès au Projet

### 📎 Lien Google Drive
**[👉 CLIQUEZ ICI POUR ACCÉDER AU PROJET COMPLET SUR GOOGLE DRIVE](https://drive.google.com/file/d/14lYImP2-WIiY0tt-UPeu9usKD6n2mMJW/view?usp=sharing)**

*Le projet est hébergé sur Google Drive en raison de la taille des fichiers node_modules qui dépasse les limites de GitHub.*

---



##  Objectif du Projet
Ce TP vise à consolider les connaissances en React par la mise en œuvre des hooks fondamentaux. À la fin de ce TP, vous serez capable de :

- Gérer l'état local avec useState
- Gérer les événements onClick, onChange et onSubmit
- Créer des formulaires contrôlés
- Utiliser useEffect pour les effets secondaires
- Respecter le flux unidirectionnel des données

##  Fonctionnalités Implémentées

### Composants Créés
1. **Compteur** - Compteur interactif avec useState
2. **MessageBouton** - Changement de message dynamique
3. **FormulaireNom** - Formulaire contrôlé simple
4. **CompteurEffet** - Compteur avec useEffect et logging
5. **AffichageDynamique** - Affichage progressif avec barre
6. **FormulaireInscription** - Formulaire multi-champs complet
7. **CompteurTitre** - Modification du titre du document

### Technologies Utilisées
-  **React** 18.x avec Hooks
-  **CSS-in-JS** pour le stylage moderne
-  **useState** pour la gestion d'état
-  **useEffect** pour les effets secondaires
-  **Gestion d'événements** avancée

##  Structure du Projet

```
tp-state/
├── public/
│   ├── index.html
│   └── favicon.ico
├── src/
│   ├── components/
│   │   ├── Compteur.js
│   │   ├── MessageBouton.js
│   │   ├── FormulaireNom.js
│   │   ├── CompteurEffet.js
│   │   ├── AffichageDynamique.js
│   │   ├── FormulaireInscription.js
│   │   └── CompteurTitre.js
│   ├── App.js
│   ├── App.css
│   ├── index.js
│   └── index.css
├── package.json
└── README.md
```

##  Installation et Exécution

### Prérequis
- Node.js (version 14 ou supérieure)
- npm ou yarn

### Étapes d'installation

1. **Télécharger le projet depuis Google Drive**
   - Accédez au lien Drive ci-dessus
   - Téléchargez le dossier `tp-state` complet

2. **Ouvrir le projet**
   ```bash
   cd tp-state
   ```

3. **Installer les dépendances**
   ```bash
   npm install
   ```

4. **Démarrer l'application**
   ```bash
   npm start
   ```

5. **Ouvrir dans le navigateur**
   ```
   http://localhost:3000
   ```

## Scripts Disponibles

- `npm start` - Lance le serveur de développement
- `npm run build` - Crée une version de production
- `npm test` - Lance les tests
- `npm run eject` - Éjecte la configuration (irréversible)

##  Composants Détaillés

### Compteur
```jsx
const [compte, setCompte] = useState(0);
// Gestion complète : incrément, décrément, reset
```

### MessageBouton
```jsx
const [message, setMessage] = useState('Cliquez sur le bouton');
// Cycle de messages avec historique
```

### FormulaireNom
```jsx
const [nom, setNom] = useState('');
// Formulaire contrôlé avec validation
```

### CompteurEffet
```jsx
useEffect(() => {
  console.log(`Le compteur est à ${compte}`);
}, [compte]);
// Effet avec logging et historique
```

##  Hooks React Maîtrisés

### useState
- Gestion d'état local
- Mise à jour fonctionnelle
- État complexe avec objets

### useEffect
- Effets secondaires
- Nettoyage des ressources
- Dépendances contrôlées

##  Fonctionnalités Avancées

- **Composants réutilisables** avec état local
- **Formulaires contrôlés** avec validation
- **Effets secondaires** bien gérés
- **Stylage moderne** avec dégradés
- **Interface responsive** adaptative
- **Feedback utilisateur** en temps réel

## Design et Interface

L'application utilise un design moderne avec :
- Dégradés de couleurs professionnels
- Cartes avec ombres portées
- Bordures arrondies et animations
- Typographie soignée
- Design responsive

##  Apprentissages Clés

### Concepts React Maîtrisés
1. **Hooks fondamentaux** - useState et useEffect
2. **Gestion d'événements** - clics, saisie, soumission
3. **Formulaires contrôlés** - gestion complète
4. **Effets secondaires** - lifecycle et nettoyage
5. **État local** - gestion optimisée

### Bonnes Pratiques Implémentées
- Séparation des préoccupations
- Composants purs et prévisibles
- Gestion d'état locale
- Effets bien documentés
- Code modulaire et maintenable

##  Dépendances

### Principales
```json
{
  "react": "^18.2.0",
  "react-dom": "^18.2.0",
  "react-scripts": "5.0.1"
}
```

### Développement
```json
{
  "web-vitals": "^2.1.4"
}
```

##  Note Importante

**Pourquoi Google Drive ?**
- Le dossier `node_modules` est très volumineux (~200MB)
- GitHub a des limitations de taille pour les fichiers
- Google Drive permet le partage de projets complets
- 
## Démonstration de l'Application



https://github.com/user-attachments/assets/7e030486-0265-46a9-b6cd-2a349c1149a7

<img width="959" height="484" alt="11" src="https://github.com/user-attachments/assets/81a3eabd-535d-49b3-b06f-3204a4d7dc3e" />




https://github.com/user-attachments/assets/91be20ed-d438-4c78-b7d5-70438c4077e3



https://github.com/user-attachments/assets/9792af76-3351-4c79-a125-0242b465033a




https://github.com/user-attachments/assets/805a34a9-fbb2-4e3b-9df2-cd89aef628a1




https://github.com/user-attachments/assets/da4d76d8-5687-44f0-8048-4d83233b0492




## Conclusion

Ce TP démontre une maîtrise complète des hooks React fondamentaux. L'application implémente avec succès :

- **useState** pour la gestion d'état local
- **useEffect** pour les effets secondaires  
- **Formulaires contrôlés** avec validation
- **Interface moderne** et responsive
- **Architecture modulaire** et maintenable



**📎 Lien Drive : [https://drive.google.com/drive/folders/votre-lien-ici?usp=sharing](https://drive.google.com/file/d/14lYImP2-WIiY0tt-UPeu9usKD6n2mMJW/view?usp=sharing)**

**Développé avec aicha barahou en utilisant React Hooks**


