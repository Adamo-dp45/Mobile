### Mobile

- On.. le logiciel `Android Studio` pour le mobile
    > Va.. 2 parties
        > La partie visuel pour les applications `android`, utilise le `xml` qui permet de structurer les données via des balises du genre `html`
        > !! logique via des langages comme `java` ou `kotlin`
    > Lors de création d'un projet on.. utiliser un `Minimum SDK` minime pour plus de support
- Le `Android SDK` pour avoir les ressources nécessaire pour développer sous `android`
- Le `Activity` est un morceau de l'application qui a une interface pour l'utilisateur
    > Activity Name, `MainActivity` recommandé
        > Generate Layout file, coché par défaut

- **Android Jetpack Compose** : Pur créer des interfaces graphiques sur `android` pour se passer du `xml` via `kotlin`
    > Vu qu'avant l'on créait des balises via `xml` pour avoir une interface à utiliser dans le code `kotlin` pour intéragir avec l'interface graphique mais avec `Jetpack..` on écrit que du code `koltin` pour tout faire



On a 2 manières pour développer des applications Android :
- Développement mobile natif :
    - Android : Java(Kotlin), Android SDK, Android Studio, Google Play
    - IOS : Objective C (Swift), IOS SDK, XCode, Apple App Store
    - Windows Phone : C#, Windows Phone SDK, Visual Studio, Microsoft Maketplace
- !! mobile Cross Platform :
    - Hybride : 
        - HTML, CSS, JavaScript pour la partie IHM
        - Apache CORDOVA pour la partie native
        - Platformes : Adobe PhoneGap, IBM MobileFirst, IONIC
    - Native Cross Platform :
        - React Native : JavaScript avec le Framework ReactJS
        - Xamarin : C# avec le Framework .Net
        - Flutter : Dart, Flutter Framework

- Hybride Approach (ICONIC, PhoneGap, Mobile First) :
    - Utilise le moteur de rendu HTML, CSS du Web View pour la logique présentation
    - Utilise du JavaScript pour exécuter les traitements
    - Pour accéder aux fonctionnalités natives de l'appareil mobile, il utilise Bridge(Plugings CORDOVA)
- Native Cross Platform (React Native, Xamarin) :
    - Utilise ses propres composants pour la logique de présentation, qui seront mappé en composant OEM Natif de l'appareil Mobile
    - Utilise JavaScript pour les traitements avec React JS comme Framework
    - Utilise un Brige JavaScript pour accéder aux fonctionnalités Natives
- Flutter Approach (Fluuter) :
    - Utilise ses propres composants pour la logique de présentation, Flutter utilise son propre moteur de rendu SKIA pour dessiner les éléments de l'interface
    - Utilise Native ARM Binary Code pour la logique applicative
    - Utilise un Channel pour la transmission de message aux fonctionnalités natives






Gérez les cas réels : absence de réseau, erreurs, chargements.
Préparez l'icône, les captures d'écran, la description et la politique de confidentialité.
Respectez le RGPD si vous visez l'Europe, et prévoyez la suppression du compte dans l'application.




Comment on gère le versionnèrent d'une application mobile


Versionner une application mobile, c'est gérer quatre choses : le numéro public, le numéro de build, l'historique Git et la compatibilité avec l'API.

## 1. Les deux numéros

| | Rôle | iOS | Android |
|---|---|---|---|
| **Version** | Visible par l'utilisateur (`1.2.0`) | `CFBundleShortVersionString` | `versionName` |
| **Build** | Identifie chaque envoi au store | `CFBundleVersion` | `versionCode` (entier) |

Le numéro de build doit augmenter à chaque envoi, même si la version publique ne change pas. Sur Android, un `versionCode` déjà utilisé est refusé.

Pour la version publique, on suit en général le format **MAJEUR.MINEUR.CORRECTIF** :
- `1.0.0` → `1.0.1` : correction de bug
- `1.0.1` → `1.1.0` : nouvelle fonctionnalité, comme les commentaires
- `1.1.0` → `2.0.0` : refonte ou changement important

## 2. Dans votre projet Expo

Dans `app.json` :

```json
{
  "expo": {
    "version": "1.1.0",
    "ios": { "buildNumber": "5" },
    "android": { "versionCode": 5 }
  }
}
```

Si vous compilez avec EAS, il peut gérer les numéros de build à votre place, dans `eas.json` :

```json
{
  "cli": { "appVersionSource": "remote" },
  "build": { "production": { "autoIncrement": true } }
}
```

Vous ne modifiez alors plus que `version` à la main.

## 3. Avec Git

Gardez `main` toujours publiable, créez une branche par fonctionnalité, puis marquez chaque version publiée d'un tag :

```bash
git switch -c feature/commentaires
# ... développement, commits, fusion dans main ...
git switch main
git tag -a v1.1.0 -m "Ajout des commentaires"
git push origin main --tags
```

Le tag permet de retrouver le code exact d'une version si un utilisateur signale un bug. Tenez aussi un fichier `CHANGELOG.md`, utile pour rédiger les notes de version.

## 4. Avec l'API : le point le plus important

Contrairement à un site web, **les anciennes versions restent installées** chez certains utilisateurs. Si vous modifiez l'API sans précaution, leur application casse.

- Versionnez l'API dans l'URL : `/api/v1/posts`, puis `/api/v2/posts`.
- Ajouter un champ est généralement sans risque. Pour en supprimer ou en renommer un, créez une `v2`.
- Gardez la `v1` active tant qu'elle est utilisée.
- Dès la première version, prévoyez un appel qui renvoie la version minimale acceptée, pour afficher « Veuillez mettre à jour l'application » si nécessaire.

## 5. Publier sans risque
- Passez par une bêta (TestFlight, tests Google Play), puis un déploiement progressif.
- On ne peut pas vraiment revenir en arrière sur un téléphone : pour corriger, on publie une version supérieure, par exemple `1.1.1`.
- **EAS Update** permet d'envoyer un correctif JavaScript sans nouveau build. Un changement de code natif exige toujours un nouveau build.

Pour votre blog, commencez en `1.0.0`, avec des tags Git, l'incrémentation automatique d'EAS et une API sous `/api/v1`.










Oui, le principe est le même : version publique, numéro de build croissant, tags Git et API versionnée. Ces règles viennent des stores et des bonnes pratiques, pas du framework. Seul **l'endroit où l'on écrit les numéros** change.

| Technologie | Fichier | Exemple |
|---|---|---|
| **Expo** | `app.json` | `"version": "1.1.0"` et `"versionCode": 5` |
| **Flutter** | `pubspec.yaml` | `version: 1.1.0+5` |
| **Kotlin (Android)** | `app/build.gradle.kts` | `versionName` et `versionCode` |
| **Swift (iOS)** | Réglages de la cible dans Xcode | Version `1.1.0`, Build `5` |

## Flutter
Une seule ligne suffit pour les deux plateformes : la version publique avant le `+`, le numéro de build après.

```yaml
version: 1.1.0+5
```

On peut aussi fixer ces valeurs au moment de compiler :

```bash
flutter build appbundle --build-name=1.1.0 --build-number=5
```

## Kotlin (Android)

```kotlin
android {
    defaultConfig {
        versionCode = 5
        versionName = "1.1.0"
    }
}
```

Si vous faites aussi une application iOS native en Swift, chaque projet a ses propres numéros. Essayez de garder la même version publique sur les deux ; les numéros de build peuvent différer.

## Les vraies différences
- **Correctifs sans passer par le store :** EAS Update le permet avec Expo. Flutter ne l'offre pas nativement, mais un service tiers comme Shorebird le propose. En Kotlin ou Swift, il faut en général publier une nouvelle version.
- **Incrémentation automatique :** EAS la gère pour Expo. Ailleurs, on utilise plutôt Fastlane, Codemagic ou GitHub Actions.

Pour votre blog, le versionnement ne doit donc pas peser dans le choix de la technologie. Fiez-vous plutôt au langage que vous connaissez et aux plateformes visées : Kotlin seul convient si vous ne ciblez qu'Android, Flutter ou Expo si vous voulez aussi iOS.