# Cling

> Gestion de budget mensuel en temps réel — simple à alimenter, claire à lire.

Cling est une application web mono-fichier (HTML, CSS et JavaScript, sans dépendance à installer) pour suivre un budget mensuel par catégories. Elle est pensée pour ne pas être abandonnée au bout d'une semaine : saisir une dépense prend quelques secondes, et l'application te dit à tout moment où tu en es et où tu vas finir le mois.

Design épuré inspiré d'iOS, couleur d'accent orange `#FF8000`, mode sombre automatique, pensé d'abord pour le mobile.

---

## Sommaire

- [Fonctionnalités](#fonctionnalités)
- [Démarrage rapide](#démarrage-rapide)
- [Déploiement sur GitHub Pages](#déploiement-sur-github-pages)
- [Sauvegarde Google Drive](#sauvegarde-google-drive)
- [Import et export](#import-et-export)
- [Comment ça calcule](#comment-ça-calcule)
- [Données et confidentialité](#données-et-confidentialité)
- [Structure du projet](#structure-du-projet)
- [Limites connues](#limites-connues)
- [Pistes d'évolution](#pistes-dévolution)

---

## Fonctionnalités

### Saisie rapide

- Bouton **+** accessible depuis tous les écrans.
- Pavé numérique intégré, catégories en un tap (les plus utilisées apparaissent en premier), date préremplie, commentaire optionnel.
- **Récents** : rejoue une dépense habituelle en un tap.
- Saisie au clavier sur ordinateur (chiffres, virgule, Entrée, Échap).
- **Remboursements** : se soustraient de la catégorie concernée.
- Bouton **Annuler** après chaque ajout ; suppression annulable.

### Suivi et projection

- **Aperçu** : reste à vivre, anneau de consommation du budget variable, six KPIs (dépensé, reste, conseillé par jour, projection, charges fixes, épargne).
- **Projection de fin de mois** avec fourchette (rythme du mois vs. 14 derniers jours), globale et par catégorie.
- Graphiques : courbe cumulée avec trajectoire idéale et projection, répartition par catégorie, budget vs. réel, rythme quotidien, historique sur 6 mois.
- **Navigation entre mois** et comparaison avec le mois précédent à la même date.

### Alertes

- Seuils réglables (75 % attention, 100 % dépassement par défaut).
- Alerte de **projection** : « à ce rythme, tu dépasseras X de Y € ».
- Message immédiat à la saisie lorsqu'un seuil est franchi.
- Alertes regroupées pour les charges fixes à confirmer et les prélèvements des 7 prochains jours.

### Charges fixes récurrentes

- Montant, jour de prélèvement, fréquence (mensuelle, trimestrielle, annuelle), date de début et de fin.
- Calendrier des échéances du mois, y compris pour les mois futurs.
- **Confirmation en un tap** ; pour les montants estimés (électricité, eau…), saisie du montant réel au moment de confirmer.
- **Remboursement récurrent** associé à une charge (ex. loyer partagé).
- Changement de montant à partir d'un mois donné, sans modifier l'historique.
- Pause, arrêt, suppression.

### Rappels

- Bandeau de rappel quotidien après l'heure choisie si rien n'a été saisi.
- Résumé hebdomadaire (affiché automatiquement le lundi, ou via le bouton « Résumé de la semaine »).
- Notifications du navigateur optionnelles (fonctionnent onglet ouvert).

### Sauvegarde et synchronisation

- Stockage local dans le navigateur.
- **Synchronisation Google Drive** automatique, fusion entre appareils, 10 sauvegardes quotidiennes avec restauration.
- Import / export CSV, import XLSX, sauvegarde JSON.

---

## Démarrage rapide

Cling tient dans un seul fichier. Pour l'essayer :

1. Télécharge `index.html` (ou `cling.html`).
2. Ouvre-le dans ton navigateur (de préférence en vue mobile : `F12` puis mode appareil).

Au premier lancement, l'application démarre **vide**, avec la date du jour, tes catégories par défaut et des charges fixes préconfigurées.

Pour explorer avec des données d'exemple : **Budget › Données › Recharger la démo**. La démo est figée au 25 août 2026 et désactive la synchronisation Google. Pour la quitter : **Repartir de zéro**.

> Pour utiliser la sauvegarde Google, le fichier doit être servi en HTTPS (ou depuis `localhost`). Voir [Déploiement](#déploiement-sur-github-pages).

### Lancer en local avec un serveur

```bash
# Python
python3 -m http.server 8080
# puis ouvrir http://localhost:8080/index.html
```

---

## Déploiement sur GitHub Pages

1. Crée un dépôt et ajoute le fichier sous le nom **`index.html`** à la racine.
2. Dans **Settings › Pages**, choisis la branche (`main`) et le dossier `/ (root)`.
3. Ton application est disponible à l'adresse `https://<utilisateur>.github.io/<dépôt>/`.

Pense à installer la page sur l'écran d'accueil de ton téléphone (« Ajouter à l'écran d'accueil ») pour un accès direct.

Alternatives équivalentes : Netlify, Cloudflare Pages, Vercel (déploiement d'un simple dossier statique).

---

## Sauvegarde Google Drive

Cling utilise Google Identity Services pour obtenir un jeton d'accès directement dans le navigateur, puis l'API Drive pour lire et écrire dans le **dossier de données d'application** de ton Drive. Ce dossier est caché et n'est accessible qu'à Cling ; seule la permission `drive.appdata` est demandée. Aucun serveur n'est nécessaire.

### Configuration (une seule fois)

1. Ouvre la [console Google Cloud](https://console.cloud.google.com/) et crée (ou choisis) un projet.
2. **API et services › Bibliothèque** : active **Google Drive API**.
3. **Écran de consentement OAuth** : type « Externe », mode **Test**, ajoute ton adresse Google comme **utilisateur test**. Ajoute le scope `https://www.googleapis.com/auth/drive.appdata`.
4. **Identifiants › Créer des identifiants › ID client OAuth** : type **Application Web**. Dans **Origines JavaScript autorisées**, ajoute l'adresse exacte de ton application, par exemple :
   - `https://<utilisateur>.github.io`
   - `http://localhost:8080` (pour les tests locaux)
5. Copie l'ID client (`xxxx.apps.googleusercontent.com`).
6. Dans Cling : **Budget › Sauvegarde Google**, colle l'ID client, puis **Se connecter avec Google**.

Tu peux aussi renseigner l'ID directement dans le code, via la constante `GOOGLE_CLIENT_ID`.

### Fonctionnement

| Élément | Détail |
|---|---|
| Déclenchement | Environ 3 secondes après chaque modification, au retour sur l'onglet, puis toutes les 5 minutes |
| Fusion | Opération par opération (identifiant + horodatage). La version la plus récente l'emporte ; les suppressions sont propagées |
| Fichier principal | `cling-data.json` dans le dossier d'application |
| Historique | `cling-backup-AAAA-MM-JJ.json`, une par jour, 10 conservées |
| Restauration | **Budget › Sauvegarde Google › Versions** |
| Démo | La synchronisation est suspendue tant que la démo est active |

### Reconnexion

Sans serveur, Google fournit des jetons d'accès d'environ une heure. Quand la session expire, la pastille en haut de l'écran passe à **Reconnecter** : un tap rouvre la fenêtre Google et la synchronisation reprend. Les modifications faites entre-temps restent enregistrées localement et sont envoyées à la reconnexion.

---

## Import et export

### Export

- **CSV** : séparateur `;`, encodage UTF-8 avec BOM (s'ouvre directement dans Excel en français).
- **JSON** : sauvegarde complète (opérations, catégories, charges récurrentes, confirmations, réglages).

### Import

**CSV et XLSX** — colonnes reconnues (insensibles à la casse et aux accents) :

| Colonne | Obligatoire | Exemple |
|---|---|---|
| `Date` | oui | `2026-12-02` ou `02/12/2026` |
| `Catégorie` | oui | `Courses alimentaires` |
| `Montant` | oui | `12,50` (négatif = remboursement) |
| `Commentaire` | non | `Marché` |
| `Type` | non | `Remboursement` |

- Les catégories inconnues sont créées en variable, à budget 0.
- Les doublons (même date, catégorie, montant et commentaire) sont ignorés.
- Pour un fichier XLSX, la feuille « Suivi… » est utilisée si elle existe, sinon la première feuille.
- L'import XLSX charge la bibliothèque [SheetJS](https://sheetjs.com/) depuis un CDN : une connexion Internet est nécessaire pour ce format.

**JSON** — restaure une sauvegarde complète.

---

## Comment ça calcule

- **Budget variable** : somme des budgets des catégories variables. Chaque catégorie affiche son pourcentage consommé, avec l'état vert, jaune ou rouge selon les seuils.
- **Reste à vivre** = revenu du mois − épargne − charges fixes (le plus élevé entre prévu et réel) − dépenses variables du mois.
- **Épargne** : montant viré le 1er du mois, déduit avant tout le reste.
- **Projection variable** = dépenses du mois ÷ jours écoulés × jours du mois. La fourchette utilise aussi le rythme des 14 derniers jours.
- **Conseillé par jour** = budget variable restant ÷ jours restants.
- **Charges fixes** : le budget d'une catégorie fixe est la somme de ses échéances du mois, nette des remboursements récurrents. Une échéance est *payée* si elle a été confirmée, ou si une opération existante de la catégorie atteint au moins la moitié du montant prévu.

---

## Données et confidentialité

- Les données restent **dans le navigateur** de chaque appareil (`localStorage`, clés `cling.v1` et `cling.sync`).
- Sans connexion Google, rien ne quitte ton appareil.
- Avec la synchronisation, les données sont écrites dans le dossier d'application caché de **ton** Drive. Cling n'a accès à aucun autre fichier.
- Le jeton d'accès Google est conservé localement (clé `cling.sync`) jusqu'à son expiration. Ne partage pas l'ordinateur ou le profil de navigateur utilisé.
- **Se déconnecter** révoque le jeton ; les sauvegardes déjà présentes sur Drive sont conservées.
- Vider les données du navigateur efface la copie locale : pense à exporter une sauvegarde JSON ou à activer la synchronisation.

---

## Structure du projet

```text
.
├── index.html     # toute l'application (HTML + CSS + JS)
└── README.md
```

Aperçu du code (dans la balise `<script>` de `index.html`) :

| Bloc | Rôle |
|---|---|
| `stats(ym)` | Calcule tous les indicateurs d'un mois (budgets, projection, alertes) |
| `occurrences(ym)` | Génère les échéances de charges fixes et leur statut |
| `lineChart`, `donut`, `hbars`, `dailyBars`, `histChart` | Graphiques SVG sans bibliothèque |
| `viewHome`, `viewCats`, `viewFixed`, `viewTx`, `viewBudget` | Écrans |
| `drawAdd`, `doSave` | Feuille de saisie rapide |
| `syncNow`, `mergeData`, `gfetch` | Synchronisation Google Drive |
| `ingest`, `parseCSV`, `expCSV` | Import / export |

### Modèle de données (simplifié)

```jsonc
{
  "settings": { "income": 3541.01, "savings": 500, "warn": 75, "danger": 100, "reminderHour": 20, "u": 0 },
  "cats":  [{ "id": "c13", "name": "Courses alimentaires", "type": "variable", "budget": 300, "icon": "🛒", "u": 0 }],
  "tx":    [{ "id": "k3f9a2", "date": "2026-12-02", "cat": "c13", "amount": 12.5, "note": "Marché", "u": 1764690000000 }],
  "rec":   [{ "id": "rc1", "cat": "c1", "name": "Loyer", "amount": 1260, "day": 1, "freq": "monthly",
              "start": "2026-12", "end": null, "estimated": false, "paused": false,
              "refund": { "amount": 420, "day": 4 }, "changes": [] }],
  "conf":  { "rc1|2026-12": { "tx": ["k3f9a2"], "net": 840 } },
  "del":   { "t:k3f9a2": 1764690000000 }
}
```

- `u` : horodatage de dernière modification (sert à la fusion).
- `del` : suppressions horodatées (préfixes `t:` opération, `c:` catégorie, `r:` charge).
- Montant négatif dans `tx` : remboursement.

---

## Limites connues

- **Reconnexion Google** environ toutes les heures (voir plus haut).
- La détection d'une charge fixe « payée » par opération existante est une approximation (seuil de 50 % du montant prévu).
- Les notifications du navigateur ne se déclenchent que si l'onglet est ouvert.
- Pas encore de mode « installable » hors ligne complet (service worker) : l'application fonctionne hors ligne une fois chargée, mais seulement tant que la page reste ouverte ou en cache du navigateur.
- Une seule devise (euro) et un seul utilisateur par jeu de données.
- Le CDN SheetJS (import XLSX) et Google Identity Services nécessitent une connexion Internet.

---

## Pistes d'évolution

- Service worker et manifest pour une vraie installation PWA hors ligne.
- Petit serveur d'authentification pour une session Google longue durée.
- Budgets par mois (modèles et exceptions), catégories personnalisées plus riches.
- Étiquettes, pièces jointes de tickets, recherche avancée.
- Objectifs d'épargne multiples, suivi du patrimoine.
- Budget partagé à plusieurs.

---

## Contribuer

Les suggestions et corrections sont bienvenues : ouvre une *issue* ou une *pull request*. Le projet étant un fichier unique, toute modification se teste simplement en ouvrant `index.html` dans un navigateur.

## Licence

À définir par l'auteur (par exemple MIT). Ajoute un fichier `LICENSE` à la racine du dépôt.
