# Firebase Analytics (usage anonyme)

Wardrobe envoie des **statistiques d'usage agrégées** via **Firebase Analytics** (gratuit).
Aucune photo, chemin de fichier, nom de profil, marque, recherche ou identifiant personnel
n'est transmis.

## Ce qui est envoyé

| Événement | Exemple de paramètres |
|-----------|----------------------|
| `app_open` | `is_premium`: yes/no |
| `screen_view` | `outfit`, `library`, `paywall`, … |
| `garment_added` | `category`: TOP, ACCESSORIES, … |
| `garment_updated` | `category` |
| `garment_deleted` | `category` |
| `quota_reached` | `quota_kind`: garment / accessory |
| `paywall_purchase_*` | (sans données perso) |

Propriété utilisateur : `premium_tier` = yes/no (segmentation anonyme).

## Ce qui n'est jamais envoyé

- Photos et chemins d'images
- Nom de profil, marque, tags, texte de recherche
- Identifiant publicitaire (AD ID désactivé dans le manifest)
- SSAID (désactivé)

## Configuration (une seule fois)

### 1. Créer le projet Firebase

1. Va sur [console.firebase.google.com](https://console.firebase.google.com)
2. **Ajouter un projet** (ex. `Wardrobe`)
3. Désactive Google Analytics pour le projet Firebase si tu veux seulement Analytics app —
   en pratique **active Google Analytics** (c'est le même produit, gratuit)

### 2. Ajouter l'app Android

1. Firebase > **Ajouter une application** > Android
2. **Nom du package** : `fringetoi.wardrobe` (exact, sans faute)
3. Télécharge **`google-services.json`**
4. Place-le dans : `app/google-services.json` (à côté de `build.gradle.kts` du module app)

> Sans ce fichier, l'app compile et fonctionne, mais **aucune stat n'est envoyée**
> (analytics désactivé silencieusement).

### 3. Vérifier

1. Lance l'app sur un appareil/émulateur avec `google-services.json` en place
2. Firebase Console > **Analytics** > **DebugView**
3. Sur l'appareil (adb) :
   ```cmd
   adb shell setprop debug.firebase.analytics.app fringetoi.wardrobe
   ```
4. Navigue dans l'app : tu dois voir les événements en temps réel

### 4. Play Console — Sécurité des données

Lors du remplissage du formulaire **Sécurité des données** :

- **Collecte** : oui, données d'**analytique** (pas de données personnelles)
- **Partage** : non (Firebase/Google pour toi en tant que développeur uniquement)
- **Chiffrement en transit** : oui
- **Suppression** : l'utilisateur peut désinstaller l'app ; pas de compte à supprimer

Voir aussi [`PRIVACY.md`](../PRIVACY.md) (section Analytics).

## Consulter les stats

- **Firebase Console** > Analytics > Tableau de bord, événements, entonnoirs
- **Play Console** > Statistiques (téléchargements, rétention) — complémentaire

## Fichiers concernés

- `app/google-services.json` — config Firebase (à ne pas commiter si tu préfères ; peut rester local)
- `data/analytics/WardrobeAnalytics.kt` — seul point d'émission d'événements
- `AndroidManifest.xml` — désactivation AD ID / SSAID
