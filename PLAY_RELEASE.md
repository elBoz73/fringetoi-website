# Publier Wardrobe sur la Play Console

Guide complet pour signer, configurer la facturation, publier en **test interne** puis en
production. Deux options d'upload : **manuel** (Play Console) ou **automatisé** (fastlane).

> Important : l'agent IA ne peut pas pousser à ta place (pas d'accès réseau Google, pas
> d'exécution de scripts). Toutes les commandes ci-dessous sont à lancer toi-même.

---

## 0. Prérequis

- Compte **Google Play Console** (frais d'inscription unique de 25 $).
- **JDK 17** et le SDK Android (déjà requis par le projet).
- Pour l'option automatisée : **Ruby + fastlane** (`gem install fastlane`).

---

## 1. Créer la clé de signature (keystore)

Une seule fois, puis garde le fichier et les mots de passe précieusement.

```cmd
keytool -genkey -v -keystore wardrobe.jks -keyalg RSA -keysize 2048 -validity 10000 -alias wardrobe
```

Crée ensuite `keystore.properties` à la racine (copie de `keystore.properties.sample`) :

```properties
storeFile=C:/chemin/vers/wardrobe.jks
storePassword=...
keyAlias=wardrobe
keyPassword=...
playPublicKey=
```

`playPublicKey` sera rempli à l'étape 4. Ces fichiers sont ignorés par Git.

---

## 2. Créer l'application dans la Play Console

1. Play Console > **Créer une application**.
2. Nom : *Wardrobe - Ma garde-robe*, langue par défaut **français (France)**, type **Application**, **Gratuite**.
3. Renseigne les déclarations obligatoires (contenu, public cible, etc.).
4. Active **Play App Signing** (recommandé) : Google détient la clé finale ; ta clé
   `wardrobe.jks` devient la **clé d'upload**.

---

## 3. Politique de confidentialité

Google exige une URL publique. Héberge [`PRIVACY.md`](../PRIVACY.md), par exemple via
**GitHub Pages** :

1. Pousse le dépôt sur GitHub (déjà fait).
2. Repo > Settings > Pages > déploie depuis la branche `main`.
3. Renseigne l'URL obtenue dans Play Console > *Contenu de l'application > Politique de confidentialité*.

---

## 4. Configurer la facturation (achat unique)

### 4.1 Créer le produit in-app

Play Console > **Monétisation > Produits > Produits intégrés à l'application** > **Créer** :

- **ID produit** : `premium_unlock` (doit correspondre à `FreemiumPolicy.PREMIUM_PRODUCT_ID`).
- **Type** : produit géré / **non consommable** (achat unique, à vie).
- Nom, description et **prix** (ex. 4,99 €).
- **Activer** le produit.

> Le produit n'est testable qu'une fois une version (au moins en test interne) **publiée**
> et l'app **téléchargée via Play** (pas via `installDebug`).

### 4.2 Récupérer la clé publique RSA (vérification locale)

Play Console > **Monétisation > Configuration de la monétisation** (ou
*Paramètres > Licences*). Copie la **clé publique RSA en base64** (une seule ligne) dans
`keystore.properties` :

```properties
playPublicKey=MIIBIjANBgkqhkiG9w0BAQ...
```

Elle est injectée dans `BuildConfig.PLAY_PUBLIC_KEY` et utilisée par
`Security.verifyPurchase` pour valider la signature des achats sans serveur.

---

## 5. Générer l'AAB signé

```powershell
.\scripts\build-release.ps1            # AAB (Play Store)
# ou pour tester en local :
.\scripts\build-release.ps1 -Type apk  # APK installable directement
```

Sortie AAB : `app/build/outputs/bundle/release/app-release.aab`.

> Vérifie que le build est bien signé avec ta clé release (présence de `keystore.properties`),
> sinon Play refusera l'upload (clé debug).

---

## 6A. Upload manuel (sans fastlane)

1. Play Console > **Tests > Test interne** > **Créer une version**.
2. Téléverse `app-release.aab`.
3. Remplis les notes de version (voir `fastlane/metadata/android/fr-FR/changelogs/1.txt`).
4. Onglet **Fiche du store principale** : titre, descriptions
   (`fastlane/metadata/android/fr-FR/*.txt`), **icône 512** et **feature graphic**
   (`fastlane/metadata/android/fr-FR/images/`), et **2 à 8 captures** (à fournir dans
   `images/phoneScreenshots/`).
5. **Examiner** puis **Lancer la version en test interne**.

---

## 6B. Upload automatisé (fastlane)

### 6B.1 Service account Google

1. **Google Cloud Console** (projet lié à la Play Console) > **IAM & Admin > Comptes de service** > créer un compte de service.
2. Crée une **clé JSON** et enregistre-la sous `fastlane/play-service-account.json`
   (ignoré par Git).
3. **Play Console > Utilisateurs et autorisations** > inviter l'e-mail du compte de service
   avec les droits de publication (au moins : gérer les versions, modifier la fiche).

### 6B.2 Lancer la publication

```bash
# Build + upload vers la piste de test interne (en brouillon)
fastlane internal

# Mettre à jour uniquement la fiche (textes + images)
fastlane metadata_only

# Promouvoir la version interne vers la production
fastlane promote_to_production
```

> `release_status: "draft"` est utilisé pour le premier envoi : finalise/valide ensuite
> la version dans la Play Console.

---

## 7. Phase de test interne

1. Play Console > **Tests > Test interne > Testeurs** : crée une liste et ajoute les
   e-mails Google des testeurs.
2. Partage le **lien d'inscription** aux testeurs ; ils acceptent puis installent via Play.
3. Pour tester l'achat : ajoute les testeurs dans **Paramètres > Tests de licence** pour des
   achats sans frais réels (achats de test).

---

## 8. Checklist avant soumission

- [ ] `versionCode`/`versionName` corrects dans `app/build.gradle.kts`.
- [ ] AAB signé avec la clé release (pas debug).
- [ ] `playPublicKey` renseignée (sinon les achats ne se valideront pas).
- [ ] Produit `premium_unlock` créé et **activé**.
- [ ] Fiche complète : titre, descriptions, icône 512, feature graphic, 2-8 captures.
- [ ] URL de politique de confidentialité renseignée.
- [ ] Déclarations Play (contenu, public cible, sécurité des données) remplies.
- [ ] Section **Sécurité des données** : déclarer l'**analytique** anonyme (Firebase), pas de données perso ni photos — voir [`docs/FIREBASE_ANALYTICS.md`](FIREBASE_ANALYTICS.md)
- [ ] `google-services.json` placé dans `app/` (Firebase Console, package `fringetoi.wardrobe`)

---

## 9. Notes

- **Mises à jour** : incrémente `versionCode` à chaque nouvel upload.
- **Sécurité des achats** : sans backend, la validation repose sur Google Play + la
  vérification de signature locale. Robuste pour la majorité des cas ; un appareil modifié
  reste théoriquement contournable (un backend serait nécessaire pour une garantie forte).
