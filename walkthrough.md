# 📚 EpiTrack — Explication détaillée de chaque fichier du projet

> **Projet** : Application mobile Flutter de surveillance intelligente de l'épilepsie tonico-clonique via un brassard connecté (ESP32 + capteurs).
>
> **Architecture** : Flutter (frontend mobile) + Firebase (BaaS) + Node.js Express (backend API) + TensorFlow Lite (ML embarqué)

---

## 📁 Vue d'ensemble de l'architecture du projet

```mermaid
graph TD
    A["📱 App Flutter<br/>(lib/)"] --> B["🔥 Firebase<br/>(Firestore, Auth, Storage)"]
    A --> C["🦾 TFLite<br/>(Détection + Prévention)"]
    A --> D["📡 BLE<br/>(ESP32 Bracelet)"]
    A --> E["🖥️ Backend Node.js<br/>(backend/)"]
    E --> B
    F["☁️ Cloud Functions<br/>(functions/)"] --> B
    
    subgraph "4 Rôles utilisateurs"
        G["👤 Patient"]
        H["👨‍👩‍👧 Famille"]
        I["🩺 Médecin"]
        J["⚙️ Admin"]
    end
```

L'application utilise le **pattern Provider (Riverpod)** pour la gestion d'état, avec une architecture en couches :

| Couche | Dossier | Rôle |
|--------|---------|------|
| **Entrée** | `main.dart`, `app.dart` | Initialisation, thème, routing |
| **Modèles** | `models/` | Classes de données (sérialisation Firestore) |
| **Providers** | `providers/` | Gestion d'état réactive (Riverpod) |
| **Services** | `services/` | Logique métier (BLE, ML, notifications, API) |
| **Core** | `core/` | Constantes, utilitaires, widgets partagés |
| **Features** | `features/` | Écrans UI par rôle utilisateur |
| **Backend** | `backend/` | API REST Node.js Express |
| **Functions** | `functions/` | Firebase Cloud Functions |

---

## 🔵 1. FICHIERS DE CONFIGURATION (Racine)

---

### 📄 `pubspec.yaml`
**Rôle** : Fichier de configuration principal du projet Flutter. Déclare le nom, la version, les dépendances et les assets.

**Contenu clé** :
- **Nom** : `epitrack` — description en français : *« Brassard intelligent de détection d'épilepsie tonico-clonique »*
- **SDK Dart** : `>=3.0.0 <4.0.0`
- **Dépendances principales** :
  - `firebase_core`, `firebase_auth`, `cloud_firestore`, `firebase_database`, `firebase_messaging`, `firebase_storage` → **Suite Firebase complète** pour l'authentification, la base de données temps réel, la messagerie push et le stockage de fichiers
  - `flutter_riverpod` → **Gestion d'état** (pattern Provider amélioré)
  - `go_router` → **Navigation déclarative** avec routes typées
  - `flutter_blue_plus` → **Communication BLE** (Bluetooth Low Energy) avec le bracelet ESP32
  - `tflite_flutter` → **Inférence TensorFlow Lite** embarquée pour la détection/prévention des crises
  - `fl_chart` → **Graphiques** temps réel des signaux vitaux
  - `geolocator` + `flutter_map` + `latlong2` → **Géolocalisation et carte** pour le suivi GPS
  - `pdf` + `printing` → **Génération de rapports PDF** pour le médecin
  - `sqflite` + `shared_preferences` → **Stockage local** (offline)
  - `flutter_local_notifications` → **Notifications locales** d'alerte de crise
  - `http` + `dio` → **Requêtes HTTP** vers le backend Node.js
  - `url_launcher` → **Lancement d'appels/SMS** d'urgence
  - `permission_handler` → **Gestion des permissions** système (BLE, GPS, etc.)
- **Assets** : 4 fichiers dans `assets/models/` — les modèles TFLite et leurs scalers JSON

> **🎯 Question jury** : *« Pourquoi avez-vous choisi Riverpod plutôt que Provider ou BLoC ? »*
> → Riverpod offre la **compilation-time safety**, l'indépendance du BuildContext, et permet de combiner facilement des providers (`.family`, `.autoDispose`) pour les données paramétrées par utilisateur.

---

### 📄 `firebase.json`
**Rôle** : Configuration du projet Firebase pour le CLI. Définit :
- Le fichier de règles Firestore à déployer (`firestore.rules`)
- Le dossier des Cloud Functions (`functions/`) avec le runtime `nodejs18`
- Les configurations multi-plateformes (Android, iOS, Web, Windows) avec leurs `appId` respectifs

---

### 📄 `firestore.rules`
**Rôle** : **Règles de sécurité** de Cloud Firestore. C'est un fichier **critique** qui contrôle qui peut lire/écrire quelles données.

**Fonctions helper** :
- `userRole()` → Lit le rôle de l'utilisateur courant depuis `/users/{uid}.role` de manière sécurisée (retourne `''` si absent)
- `isAuth()` → Vérifie que l'utilisateur est authentifié (`request.auth != null`)
- `isAdmin()`, `isDoctor()`, `isPatient()`, `isFamily()` → Vérifient le rôle
- `isOwner(uid)` → Vérifie que l'utilisateur accède à ses propres données
- `myLinkedPatientId()` → Récupère le `patientId` lié (pour la famille)

**Collections protégées** :

| Collection | Patient | Famille | Médecin | Admin |
|------------|---------|---------|---------|-------|
| `users` | R/W propre doc | R patient lié | R tous | R/W tous |
| `crises` | R/W ses crises | R patient lié | R/W tous | R/W tous |
| `habitudes_patient` | R/W ses habitudes | — | R tous | R/W tous |
| `signaux` | W | — | R | R/W |
| `confirmations_patient` | R/W | — | R | R/W |
| `seizures` | — | — | R | R/W |

> **🎯 Question jury** : *« Comment garantissez-vous la confidentialité des données patients ? »*
> → Les règles Firestore appliquent le **principe du moindre privilège** : un patient ne voit que ses propres données, un membre famille ne voit que celles de son patient lié, un médecin peut lire mais pas modifier les données de tous, et seul l'admin a les pleins droits. La fonction `myLinkedPatientId()` est la clé de ce mécanisme.

---

## 🟢 2. POINT D'ENTRÉE (lib/)

---

### 📄 `lib/main.dart`
**Rôle** : **Point d'entrée** de l'application. C'est le premier fichier exécuté.

**Étapes d'initialisation** (dans `main()`) :
1. `WidgetsFlutterBinding.ensureInitialized()` → S'assure que les bindings Flutter sont prêts avant les appels asynchrones
2. `Firebase.initializeApp()` → Initialise Firebase avec les options de la plateforme courante
3. `initializeDateFormatting('fr')` → Active le formatage de dates en français
4. `_initLocalNotifications()` → Configure les notifications locales (Android + iOS) avec permissions
5. `TfliteUpdateService.checkAndUpdate()` → **Fire-and-forget** : vérifie si un modèle TFLite mis à jour existe sur Firebase Storage et le télécharge en arrière-plan
6. `runApp(ProviderScope(child: EpiTrackApp()))` → Lance l'app dans un `ProviderScope` Riverpod (obligatoire pour que les providers fonctionnent)

> **🎯 Question jury** : *« Que signifie fire-and-forget pour le modèle TFLite ? »*
> → Le `checkAndUpdate()` s'exécute en arrière-plan sans `await`, donc il ne bloque pas le démarrage de l'application. Si le modèle ne peut pas être téléchargé, l'app utilise le modèle existant dans les assets.

---

### 📄 `lib/app.dart` (557 lignes)
**Rôle** : Widget racine de l'application. Contient le **routing**, le **thème** et les **shells de navigation**.

**Composants principaux** :

#### 1. `_RouterNotifier` (lignes 43-71)
- Classe qui écoute les changements d'état d'authentification via `ref.listen<AuthState>(authProvider, ...)`
- Sa méthode `redirect()` est appelée à chaque navigation pour **protéger les routes** :
  - Si l'utilisateur n'est pas connecté → redirige vers `/login`
  - Si connecté et sur `/login` → redirige vers le dashboard de son rôle via `RoleRouter`
  - L'onboarding est accessible sans authentification

#### 2. `_routerProvider` (lignes 74-183)
- Provider `GoRouter` qui définit **toutes les routes** de l'application
- Utilise des `ShellRoute` pour les 4 espaces utilisateur avec barre de navigation inférieure :
  - **Patient** : `/patient/dashboard`, `/patient/signals`, `/patient/history`, `/patient/settings`
  - **Famille** : `/family/dashboard`, `/family/alerts`, `/family/contacts`, `/family/settings`
  - **Médecin** : `/doctor/patients`, `/doctor/alerts`, `/doctor/settings`
  - **Admin** : `/admin/dashboard`, `/admin/accounts`, `/admin/settings`
- Routes hors shell (sans bottom nav) : consent, habits, détail patient, rapports, localisation

#### 3. `EpiTrackApp` (lignes 186-356)
- Widget `ConsumerWidget` qui :
  - Construit le `MaterialApp.router` avec le thème personnalisé
  - Démarre le scheduler de rappels (`reminderProvider`) et la sync BLE→Firestore (`vitalsSyncProvider`)
  - Applique le `ReminderListener` et le `MedicalBackground` comme builders globaux
  - Configure la localisation française

#### 4. `_buildTheme()` (lignes 215-355)
- Construit un `ThemeData` Material 3 complet avec :
  - Police Google Fonts **Inter**
  - ColorScheme basé sur les couleurs `AppColors`
  - Styles personnalisés pour AppBar, Cards, Buttons, Inputs, NavigationBar, Chips, Dialogs, Snackbars, Switches
  - TextTheme avec 8 styles de texte cohérents

#### 5. Shells de navigation (lignes 358-556)
- `_PatientShell`, `_FamilyShell`, `_DoctorShell`, `_AdminShell`
- Chacun est un `StatelessWidget` qui wrap l'enfant dans un `Scaffold` avec `NavigationBar`
- Déterminent l'index sélectionné en comparant la location courante (`GoRouterState.of(context).matchedLocation`)

> **🎯 Question jury** : *« Pourquoi utiliser GoRouter plutôt que Navigator classique ? »*
> → GoRouter offre la **navigation déclarative** basée sur les URLs, avec support natif des redirections conditionnelles (auth guard), des routes imbriquées (`ShellRoute`), et des paramètres de chemin typés. C'est le package de navigation recommandé par l'équipe Flutter.

---

## 🟡 3. MODÈLES DE DONNÉES (lib/models/)

---

### 📄 `user_model.dart`
**Rôle** : Modèle pour les utilisateurs de l'application.

**Attributs** :
- `uid` : identifiant unique Firebase Auth
- `name`, `email` : informations personnelles
- `role` : enum `UserRole` { patient, family, doctor, admin }
- `linkedPatientId` : pour les membres famille → ID du patient suivi
- `doctorId` : pour les patients → ID du médecin traitant
- `disabled` : si le compte est désactivé par l'admin

**Méthodes** :
- `fromFirestore(Map)` → **Désérialisation** depuis un document Firestore
- `toFirestore()` → **Sérialisation** vers Firestore
- `_roleFromString()` → Convertit une chaîne en enum `UserRole`

> **🎯 Question jury** : *« Comment gérez-vous la relation entre les rôles ? »*
> → La relation est stockée dans le champ `linkedPatientId` (famille→patient) et `doctorId` (patient→médecin). Ce n'est pas une relation SQL classique mais un **champ de référence** Firestore, cohérent avec le modèle NoSQL.

---

### 📄 `seizure_model.dart`
**Rôle** : Modèle pour les crises épileptiques détectées.

**Attributs** :
- `id`, `patientId`, `patientName` : identification
- `datetime` : date/heure de la crise
- `durationSeconds` : durée en secondes
- `mlScore` : **score de confiance du modèle ML** (0.0 à 1.0)
- `acknowledged` : si la crise a été traitée/prise en charge
- `mlLabel` : étiquette de classification (0-4)
- `mlLabelName` : nom de la classe (Normal, Pré-ictal, Tonique, Clonique, Post-critique)

**Classification ML** :
```
0 → Normal
1 → Pré-ictal (avant la crise)
2 → Tonique (contraction musculaire)
3 → Clonique (convulsions rythmiques)
4 → Post-critique (après la crise)
```

**Propriétés calculées** :
- `severityLabel` : « Sévère » (≥0.92), « Modérée » (≥0.85), « Légère » (<0.85)
- `isUrgent` : `true` si score ≥ 0.92
- `durationFormatted` : format lisible (ex: « 2min 30s »)

**Parsing robuste** du champ `dateDebut` : gère 3 formats possibles (Timestamp Firestore, String ISO, Map avec `_seconds`/_nanoseconds`)

> **🎯 Question jury** : *« Pourquoi 5 classes et pas juste crise/pas crise ? »*
> → La classification multi-classe (5 phases) permet d'identifier la **phase de la crise** : Normal → Pré-ictal (aura/prodromes) → Tonique → Clonique → Post-critique. Cela donne au médecin des informations cliniques plus précises et permet une intervention graduée.

---

### 📄 `alert_model.dart`
**Rôle** : Modèle pour les alertes envoyées aux proches et médecins.

**Enums** :
- `AlertType` : `seizureDetected`, `sosManual`, `braceletDisconnected`
- `AlertStatus` : `unread`, `read`, `acknowledged`

**Attributs** : id, type, status, patientId, patientName, datetime, mlScore, durationSeconds

**Propriété** : `isUrgent` → `true` si c'est une crise détectée avec score ≥ 0.90

---

### 📄 `reminder_model.dart`
**Rôle** : Modèle pour les rappels de médicaments.

**Attributs** : id, hour, minute, label (nom du rappel), isActive
- `timeLabel` : formatage « 8:30 AM »
- `copyWith()` : pattern d'immutabilité pour modification
- Sérialisation JSON pour `SharedPreferences` (stockage local, pas Firestore)

---

### 📄 `vital_signs_model.dart`
**Rôle** : Modèle pour les **signaux vitaux** reçus du bracelet BLE.

**Attributs** :
- `accelX`, `accelY`, `accelZ` → **Accéléromètre 3 axes** (détection des convulsions)
- `gyroX`, `gyroY`, `gyroZ` → **Gyroscope 3 axes** (orientation des mouvements)
- `heartRate` → **Fréquence cardiaque** (bpm)
- `gsrValue` → **Conductance cutanée** (GSR, indicateur de stress autonome)
- `spo2` → **Saturation en oxygène** (%)
- `timestamp` → Horodatage

**Propriétés calculées** :
- `accelMagnitude` → Norme euclidienne √(x² + y² + z²) — magnitude des mouvements
- `isHeartRateElevated` → `true` si > 100 bpm
- `isGsrElevated` → `true` si > 0.7

**Factory `fromBleBytes()`** : Parse un paquet binaire BLE de 30+ octets en utilisant `ByteData` :
```
Octets 0-11  : accelX/Y/Z (float32 little-endian)
Octets 12-23 : gyroX/Y/Z (float32 little-endian)
Octets 24-25 : heartRate (uint16 little-endian)
Octets 26-29 : gsrValue (float32 little-endian)
Octet 30     : spo2 (uint8, optionnel)
```

> **🎯 Question jury** : *« Pourquoi parser les données BLE en binaire plutôt qu'en JSON ? »*
> → Le BLE a une **MTU limitée** (généralement 20-512 octets). Le format binaire compact permet de transmettre tous les capteurs en un seul paquet (~31 octets) au lieu de ~200+ octets en JSON. C'est crucial pour maintenir une fréquence d'échantillonnage élevée sans perte de paquets.

---

## 🔴 4. PROVIDERS — Gestion d'état (lib/providers/)

---

### 📄 `auth_provider.dart`
**Rôle** : Gestion complète de l'**authentification** (login, register, logout).

**Classes** :
- `AuthStatus` : enum { initial, loading, authenticated, unauthenticated, error }
- `AuthState` : état immutable avec user, status, errorMessage, isNewAccount
- `AuthNotifier` : `StateNotifier<AuthState>` qui gère la logique

**Fonctionnement** :
1. Au démarrage, écoute `_auth.authStateChanges()` (stream Firebase)
2. Si un utilisateur Firebase existe → charge son profil depuis Firestore (`_loadUserFromFirestore`)
3. Vérifie si le compte est `disabled` → si oui, déconnecte l'utilisateur avec message d'erreur
4. `login()` : appelle `signInWithEmailAndPassword` puis charge le profil
5. `register()` : crée le compte Firebase Auth + document Firestore avec les champs (uid, nom, email, role, createdAt, fcmToken)
6. `_authErrorMessage()` : traduit les codes d'erreur Firebase en messages français

**Provider exposé** : `authProvider` = `StateNotifierProvider<AuthNotifier, AuthState>`

> **🎯 Question jury** : *« Comment empêchez-vous un utilisateur désactivé de se reconnecter ? »*
> → À chaque connexion Firebase (via `authStateChanges`), on charge le document Firestore de l'utilisateur et on vérifie le champ `disabled`. Si `true`, on appelle `_auth.signOut()` immédiatement et on met l'état en erreur avec un message explicatif.

---

### 📄 `ble_provider.dart`
**Rôle** : Gestion de la **connexion BLE** et de l'**inférence ML de détection** en temps réel.

**Classes** :
- `BleStatus` : enum { disconnected, scanning, connecting, connected, error }
- `BleState` : état avec status, batteryLevel, latestVitals, seizureDetected, seizureScore, mlLabel, mlLabelName
- `BleNotifier` : `StateNotifier<BleState>`

**Algorithme de détection par fenêtre glissante** :
1. Chaque nouvelle mesure BLE est ajoutée à une **fenêtre** (`_window`)
2. Quand la fenêtre atteint **50 échantillons** → lance `_runDetection()`
3. `_runDetection()` :
   - Charge le modèle TFLite de détection
   - Prépare 3 matrices d'entrée : accel [50×3], gyro [50×3], bio [50×3]
   - Exécute l'inférence TFLite
   - Si le label est ≥ 2 (Tonique ou pire) ET confiance ≥ 0.85 → **alerte crise**
4. Après chaque détection, la fenêtre est **décalée de 25 échantillons** (overlap 50%) pour ne pas rater une crise entre deux fenêtres

> **🎯 Question jury** : *« Pourquoi un overlap de 50% pour la fenêtre glissante ? »*
> → Un overlap de 50% est un compromis classique en traitement du signal : il assure qu'une crise qui démarre entre deux fenêtres ne sera pas manquée (continuité temporelle), tout en limitant le coût de calcul (au lieu de recalculer à chaque nouvel échantillon).

---

### 📄 `seizure_provider.dart`
**Rôle** : Fournit la **liste des crises** d'un patient avec **fallback** multi-source.

**Providers** :
1. `seizureListProvider` (FutureProvider.family) :
   - **Tente d'abord** le backend Node.js (`NodeJsApiService.getPatientSeizures`)
   - **Fallback** vers Firestore direct si le serveur est hors ligne
   - Tri par `dateDebut` descendant (les plus récentes en premier)

2. `latestSeizureProvider` : retourne la dernière crise (ou null)

3. `patientDataProvider` : charge les données d'un patient depuis Firestore

4. `preventionScoreProvider` : stream temps réel du score de prévention depuis `users/{uid}.preventionScore`

> **🎯 Question jury** : *« Pourquoi avoir un fallback Firestore si le backend existe déjà ? »*
> → Le backend Node.js peut être hors ligne (serveur éteint, réseau down). Le fallback Firestore garantit que l'app reste **fonctionnelle même sans backend**, c'est un pattern de **résilience** (graceful degradation).

---

### 📄 `alert_provider.dart`
**Rôle** : Fournit la **liste des alertes** filtrées par rôle.

**Logique** :
- **Famille** : ne voit que les alertes de son patient lié (`linkedPatientId`)
- **Médecin** : ne voit que les alertes de son patient assigné
- **Admin** : voit toutes les alertes (pas de filtre)
- **Résolution de noms** : pour chaque `patientId` trouvé dans les crises, on charge le document `users/{patientId}` pour obtenir le vrai nom (évite les données dénormalisées incorrectes)
- Ignore les crises dont le `patientId` ne correspond pas à un vrai compte patient

**Provider** : `unreadAlertCountProvider` → compte les alertes non lues (pour le badge)

---

### 📄 `vitals_sync_provider.dart`
**Rôle** : **Pipeline central** de synchronisation BLE → Firestore. C'est le **cœur du système en temps réel**.

**Fonctionnement** :
1. Écoute `bleProvider` pour les nouveaux signaux vitaux
2. À chaque nouvelle mesure :
   - **Écrit les vitaux live** dans `users/{uid}.vitals_live` (heartRate, accelMagnitude, gsrValue, spo2)
   - **Met à jour les baselines** patient (voir `PatientBaseline`)
   - **Toutes les 5 min** : calcule le score de prévention via `PreventionService.computeScore()` et l'écrit dans Firestore
3. Quand une crise est détectée (`seizureDetected` passe à `true`) :
   - Met à jour `users/{uid}.seizureDetected` et `riskScore` (pour que la famille voie en temps réel)
   - Crée un document dans la collection `crises` avec tous les détails
4. **Démarre le partage de localisation** GPS en continu (toutes les 30 secondes)

> **🎯 Question jury** : *« Pourquoi un throttle de 5 minutes pour la prévention ? »*
> → Le calcul de prévention implique une inférence TFLite + des lectures Firestore (habitudes). L'exécuter à chaque échantillon BLE (~10/s) serait trop coûteux en CPU et en quota Firestore. 5 minutes est un bon compromis car le score de prévention est un indicateur de **tendance à moyen terme**, pas un signal instantané.

---

### 📄 `reminder_provider.dart`
**Rôle** : Système de **rappels de médicaments** avec persistance locale.

**Fonctionnement** :
- Les rappels sont stockés dans `SharedPreferences` (pas Firestore — offline first)
- Un `Timer.periodic` de 30 secondes vérifie si un rappel doit être déclenché
- Utilise un `Set<String> _firedToday` pour ne pas déclencher 2 fois le même rappel dans la journée
- Le stream `_firedController` notifie l'UI (via `reminderFiredProvider`) quand un rappel se déclenche
- CRUD complet : `add()`, `remove()`, `toggle()` avec persistance immédiate

---

### 📄 `location_provider.dart`
**Rôle** : Gestion du **partage de localisation GPS** patient et affichage pour la famille.

**Classes** :
- `LocationTrigger` : enum { sos, seizure, riskScore, always } — raison du partage
- `LocationData` : lat, lng, updatedAt, isActive
- `LocationSharingNotifier` : gère le partage côté patient
  - `startSharing()` : vérifie les permissions GPS, envoie la position immédiatement, puis toutes les 30 secondes via un `Timer.periodic`
  - `stopSharing()` : arrête le timer, met `isActive: false` dans Firestore

**Providers** :
- `locationSharingProvider` : état du partage (patient)
- `familyLocationProvider` : stream temps réel de la position du patient (famille)
- `patientLocationTriggerProvider` : stream des déclencheurs (seizure, riskScore) pour la localisation automatique

---

### 📄 `admin_provider.dart`
**Rôle** : Fonctions **administrateur** pour la gestion des comptes.

**Fonctions clés** :
- `allUsersProvider` : stream de tous les utilisateurs (temps réel)
- `adminStatsProvider` : statistiques globales (nb patients, médecins, familles, crises, comptes actifs)
- `createUserAsAdmin()` : crée un compte **sans déconnecter l'admin** en utilisant une **instance Firebase secondaire** (`Firebase.initializeApp(name: 'secondary_...')`)
  - Gère automatiquement le type de médecin : le premier = « principal », les suivants = « observateur »
- `setUserDisabled()` : active/désactive un compte
- `deleteUserAccount()` : supprime un compte Firestore
- `updateUserRole()` : change le rôle d'un utilisateur
- `linkPatientToDoctor()` / `linkFamilyToPatient()` : crée les liens entre rôles

> **🎯 Question jury** : *« Comment l'admin crée-t-il un compte sans se déconnecter ? »*
> → Firebase Auth sur Flutter ne permet qu'un seul utilisateur connecté à la fois. On crée une **instance Firebase secondaire** temporaire (`Firebase.initializeApp(name: 'secondary_...')`), on y crée le compte, puis on supprime l'instance. L'admin reste connecté sur l'instance principale.

---

### 📄 `habits_provider.dart`
**Rôle** : Gestion des **habitudes quotidiennes** du patient.

**Données suivies** : stress (slider), sommeil (heures), hydratation (litres), médicaments pris (oui/non), alcool (oui/non), sport (oui/non)

**Sauvegarde** : un document par jour dans la collection `habitudes_patient` avec les champs + `timestamp` (server timestamp)

---

### 📄 `consent_provider.dart`
**Rôle** : Gestion du **consentement RGPD** du patient.

- Stockage local dans `SharedPreferences` avec une clé par UID (`epitrack_consent_uid_{uid}`)
- `checkForUser(uid)` : charge l'état du consentement pour un utilisateur
- `accept()` / `revoke()` : accepte ou révoque le consentement
- Le consentement doit être accepté avant d'accéder au dashboard patient

---

### 📄 `contact_provider.dart`
**Rôle** : Gestion des **contacts d'urgence** du patient.

- Les contacts sont stockés comme un array dans le document Firestore de l'utilisateur (`users/{uid}.contacts`)
- `addContact()` : utilise `FieldValue.arrayUnion` pour ajouter
- `removeContact()` : recharge le document complet, filtre, et réécrit (pas de `arrayRemove` possible car les objets sont des maps)

---

### 📄 `prodrome_provider.dart`
**Rôle** : Gestion des **signes prodromiques** (symptômes avant-coureurs de crise).

- Stockés dans une sous-collection `users/{uid}/prodromes`
- Chaque entrée : id, date, liste de symptômes, note libre
- Tri par date descendante

---

### 📄 `settings_provider.dart`
**Rôle** : **Paramètres utilisateur** (vibration, son, SMS automatique).

- Persistance dans `SharedPreferences`
- 3 booléens : `vibrationEnabled`, `soundEnabled`, `autoSmsEnabled`
- Chargés au constructeur, sauvegardés à chaque modification

---

### 📄 `onboarding_provider.dart`
**Rôle** : Simple booléen indiquant si l'onboarding a déjà été vu. Initialisé à `false` par défaut.

---

### 📄 `rdv_provider.dart`
**Rôle** : Stream temps réel du **prochain rendez-vous** médical (`users/{patientId}.nextRdv`). Retourne `null` si absent.

---

## 🟣 5. SERVICES MÉTIER (lib/services/)

---

### 📄 `ble_service.dart`
**Rôle** : **Communication BLE** avec le bracelet ESP32 EpiTrack.

**Fonctionnement** :
1. `connectToEpiTrack()` :
   - Lance un scan BLE filtré par UUID de service (`BleUuids.service`)
   - Cherche un appareil nommé `EpiTrack-Bracelet`
   - Se connecte avec `autoConnect: true` (reconnexion automatique)
   - S'abonne aux notifications BLE

2. `_subscribeToNotifications()` :
   - Découvre les services GATT du bracelet
   - S'abonne à 3 caractéristiques :
     - **Seizure** : notification quand le bracelet détecte une crise (octet[0]=1 → crise, octets[1-2] → score)
     - **Vitals** : données capteurs en continu (parsées par `VitalSignsModel.fromBleBytes`)
     - **Battery** : niveau de batterie (octet[0] = pourcentage)

3. `_maybeWriteSignal()` : **throttle** de 10 secondes pour écrire les signaux dans Firestore (`signaux` collection) — évite de surcharger le quota Firestore

**Streams exposés** : `vitalsStream`, `seizureStream`, `batteryStream`

> **🎯 Question jury** : *« Pourquoi un throttle de 10 secondes pour l'écriture Firestore des signaux ? »*
> → Le bracelet envoie des données à ~10-50 Hz. Sans throttle, cela représenterait 36 000-180 000 écritures/heure, ce qui dépasse rapidement les quotas Firestore gratuits (50K écritures/jour) et coûterait cher en production. Le throttle de 10s réduit à ~360 écritures/heure.

---

### 📄 `tflite_service.dart` (+ `tflite_service_native.dart` + `tflite_service_stub.dart`)
**Rôle** : **Inférence TensorFlow Lite** embarquée pour la détection et la prévention.

**Pattern Conditional Export** :
```dart
export 'tflite_service_stub.dart'
    if (dart.library.ffi) 'tflite_service_native.dart';
```
- Sur **mobile/desktop** (FFI disponible) → `tflite_service_native.dart` avec vrai TFLite
- Sur **web** (pas de FFI) → `tflite_service_stub.dart` qui retourne des valeurs neutres

**`tflite_service_native.dart`** :

**Modèle de détection** (multi-tenseur) :
- **Entrée** : 3 tenseurs de forme [1, 50, 3] (accel, gyro, bio) — 50 échantillons × 3 axes/features
- **Preprocessing** : StandardScaler (z = (x - mean) / std) chargé depuis `scaler_detection.json`
- **Sortie** : probabilities pour 5 classes
- **Post-processing** : argmax pour le label, max pour la confiance

**Modèle de prévention** :
- **Entrée** : vecteur de 8 features (6 habitudes + 2 bio normalisés)
- **Sortie** : score 0.0-1.0 (probabilité de crise imminente)

> **🎯 Question jury** : *« Pourquoi exécuter le ML sur le téléphone et pas sur un serveur ? »*
> → L'inférence embarquée via TFLite offre : (1) **latence nulle** — pas de round-trip réseau, critique en cas de crise ; (2) **fonctionnement offline** — la détection marche même sans internet ; (3) **confidentialité** — les données capteurs restent sur l'appareil ; (4) **réduction des coûts serveur**.

---

### 📄 `tflite_update_service.dart`
**Rôle** : **Mise à jour OTA** (Over-The-Air) du modèle TFLite de prévention.

**Fonctionnement** :
1. Vérifie les métadonnées du fichier sur Firebase Storage (`models/prevention_model.tflite`)
2. Compare la date `updated` distante avec la dernière mise à jour locale (dans `SharedPreferences`)
3. Si le modèle distant est plus récent → télécharge et sauvegarde localement dans `getApplicationDocumentsDirectory()`
4. Met à jour la date dans SharedPreferences

> **🎯 Question jury** : *« Comment le modèle est-il mis à jour sans republier l'application ? »*
> → Le modèle de prévention peut être re-entraîné et uploadé sur Firebase Storage. Au prochain démarrage, `TfliteUpdateService` détecte la nouvelle version (via les métadonnées) et la télécharge automatiquement. C'est un mécanisme de **déploiement continu du modèle ML**.

---

### 📄 `prevention_service.dart`
**Rôle** : **Calcul du score de prévention** (risque de crise imminente) combinant habitudes et signaux BLE.

**`PatientBaseline`** :
- Stocke les baselines (moyenne et écart-type) de la fréquence cardiaque et du GSR
- Mise à jour en ligne via l'**algorithme de Welford** (calcul incrémental de moyenne/variance)
- Utilise une **exponential moving variance** (alpha=0.05) pour adapter les baselines progressivement

**`computeScore()`** :
1. Charge le scaler RobustScaler depuis `scaler_prevention.json`
2. Normalise les 6 features habitudes : `(x - center) / scale`
3. Normalise FC et GSR avec les **baselines personnalisées** du patient : `(x - baseline) / std`
4. Concatène les 8 features et exécute l'inférence TFLite de prévention
5. Retourne un score 0.0 (faible risque) → 1.0 (risque élevé)

> **🎯 Question jury** : *« Qu'est-ce que l'algorithme de Welford et pourquoi l'utiliser ? »*
> → L'algorithme de Welford permet de calculer la **moyenne et la variance en une seule passe** (online), sans stocker tous les échantillons. C'est idéal pour un appareil mobile avec mémoire limitée : chaque nouvelle mesure BLE met à jour les baselines sans historique.

---

### 📄 `seizure_confirmation_service.dart`
**Rôle** : **Confirmation post-crise** par le patient. Collecte un contexte complet pour l'amélioration du modèle ML.

**Données collectées** :
- FC moyenne + variabilité (écart-type) sur les 30 dernières minutes (depuis `signaux`)
- GSR moyen
- Habitudes du jour (médicaments, alcool, sport, stress, sommeil, hydratation)
- Écriture dans `confirmations_patient` avec `label: 2` (confirmation de crise tonique)

**But** : constituer un **dataset de feedback** pour le réentraînement futur du modèle.

---

### 📄 `nodejs_api_service.dart`
**Rôle** : Client HTTP pour communiquer avec le **backend Node.js Express**.

**Configuration** :
- URL dynamique selon la plateforme : `10.0.2.2:3000` (émulateur Android), `localhost:3000` (iOS/Web/Desktop)
- Timeout de 5 secondes (connexion et réception)
- Client Dio avec JSON headers

**Endpoints** :
1. `checkServerStatus()` → GET `/` — vérifie que le backend est en ligne
2. `getPatientSeizures(patientId)` → GET `/api/patients/{id}/seizures` — liste des crises
3. `predictSeizure(accel, gsr, hr)` → POST `/api/seizures/predict` — prédiction côté serveur
4. `_localFallbackPredict()` → **fallback local** si le serveur est hors ligne (calcul simple basé sur des seuils : maxAccel > 3.5 → +0.50, avgGsr > 0.7 → +0.25, avgHr > 110 → +0.20)

---

### 📄 `fastapi_service.dart`
**Rôle** : **Façade** qui redirige les appels vers `NodeJsApiService`. Historiquement prévu pour une API FastAPI (Python), maintenant consolidé vers Node.js. Conservé pour ne pas casser les imports existants.

---

### 📄 `notification_service.dart`
**Rôle** : **Notifications locales** et **SMS/appels d'urgence**.

**Fonctions** :
- `showSeizureAlert()` : notification urgente avec importance MAX, son, vibration, couleur rouge
- `showInfo()` : notification informative (générale)
- `sendSmsFamilyAlert()` : compose un SMS pré-rempli via `url_launcher` (ouvre l'app SMS native)
- `callEmergencyContact()` : lance un appel téléphonique

---

### 📄 `local_db_service.dart`
**Rôle** : Couche d'abstraction sur `SharedPreferences` pour le **stockage local simple** (booléens, chaînes). Singleton initialisé une fois. Prêt pour une migration vers `sqflite` si besoin de persistance offline plus complexe.

---

## 🟠 6. CORE — Constantes, utilitaires, widgets (lib/core/)

---

### 📄 `core/constants/app_colors.dart`
**Rôle** : **Palette de couleurs** centralisée de l'application.

- **Vert d'eau** (teal pastel) comme couleur principale — évoque le médical et le calme
- Couleurs sémantiques : success (vert), warning (orange), danger (rouge)
- Couleurs par rôle : patient, famille, médecin
- Couleurs de crise/urgence : seizureRed, sosButton
- Couleurs pour les graphiques : accel, heart, gsr, spo2
- Dégradés prédéfinis pour les hero banners de chaque rôle

---

### 📄 `core/constants/app_strings.dart`
**Rôle** : **Chaînes de caractères** de l'interface, toutes en français. Centralisées pour faciliter une éventuelle traduction (i18n).

---

### 📄 `core/constants/ble_uuids.dart`
**Rôle** : **UUIDs BLE** du bracelet ESP32 EpiTrack.

- UUID du service GATT principal
- 4 caractéristiques : seizure (NOTIFY), vitals (NOTIFY), battery (READ), command (WRITE)
- Nom du périphérique BLE : `EpiTrack-Bracelet`
- 3 commandes ESP32 : start monitoring (0x01), stop (0x02), calibrate (0x03)

---

### 📄 `core/utils/date_formatter.dart`
**Rôle** : **Formatage de dates** en français via `intl`.

Formats : `dayMonth` (« 01 juin »), `dayMonthYear` (« 01 juin 2026 »), `timeHHmm` (« 14:30 »), `dayMonthTime` (« 01 juin à 14:30 »), `dateTime` (« 01/06/2026 14:30 »), `relative` (« Il y a 5 min », « Hier »)

---

### 📄 `core/utils/seizure_classifier.dart`
**Rôle** : **Utilitaires de classification** des crises (sévérité, couleur, format durée, estimation locale).

- `severityLabel(score)` → « Sévère » / « Modérée » / « Légère »
- `severityColor(score)` → rouge / orange / teal
- `estimateScore()` → estimation **locale simplifiée** sans ML (seuils sur accel, GSR, HR)

---

### 📄 `core/widgets/epi_app_bar.dart`
**Rôle** : **AppBar personnalisée** avec titre et sous-titre optionnel. Implémente `PreferredSizeWidget`.

---

### 📄 `core/widgets/signal_chart.dart`
**Rôle** : **Graphique en ligne** réutilisable pour afficher les signaux capteurs en temps réel (utilise `fl_chart`).

- Affiche un `LineChart` courbé avec remplissage semi-transparent
- Gère l'état « En attente de données… » quand la liste est vide
- Configurable : couleur, min/max Y, hauteur, label vide

---

### 📄 `core/widgets/sos_button.dart`
**Rôle** : **Bouton SOS** circulaire rouge avec appui long.

**Fonctionnement** :
1. `onLongPress` → déclenche l'alerte
2. Démarre le partage de localisation GPS (trigger SOS)
3. Envoie un SMS d'alerte à la famille
4. Affiche un SnackBar de confirmation
5. Reset visuel après 3 secondes

---

### 📄 `core/services/sound_service.dart` (+ web + stub)
**Rôle** : **Son de rappel** avec conditional export web/native.

- **Web** : génère un triple bip via Web Audio API (oscillateur sinusoïdal à 880, 1047, 1319 Hz)
- **Native** : stub vide (les notifications système gèrent le son)

---

## 🔵 7. FEATURES — Écrans UI (lib/features/)

---

### 📄 `features/auth/login_screen.dart`
**Rôle** : Écran de **connexion** avec formulaire email/mot de passe + lien vers inscription.

### 📄 `features/auth/signup_screen.dart`
**Rôle** : Écran d'**inscription** avec choix du rôle (patient, famille, médecin).

### 📄 `features/auth/role_router.dart`
**Rôle** : Classe utilitaire qui **redirige** un utilisateur vers son dashboard selon son rôle :
- Patient → `/patient/dashboard`
- Famille → `/family/dashboard`
- Médecin → `/doctor/patients`
- Admin → `/admin/dashboard`

---

### 📄 `features/onboarding/onboarding_screen.dart`
**Rôle** : Écran d'**accueil/tutoriel** affiché au premier lancement, présentant les fonctionnalités de l'application.

---

### 📄 `features/patient/` (6 écrans)

| Fichier | Rôle |
|---------|------|
| `dashboard_screen.dart` | Tableau de bord patient : état du bracelet, dernière crise, score de prévention, bouton SOS, vitaux en temps réel |
| `live_signals_screens.dart` | Affichage des **signaux capteurs en temps réel** (graphiques accel, HR, GSR, SpO2) |
| `history_screen.dart` | **Historique des crises** avec filtres et détails |
| `settings_screen.dart` | **Paramètres** patient : rappels médicaments, contacts urgence, vibration/son, déconnexion |
| `consent_screen.dart` | Formulaire de **consentement RGPD** — obligatoire avant utilisation |
| `habits_screen.dart` | Saisie des **habitudes quotidiennes** (sommeil, stress, hydratation, médicaments, alcool, sport) |

---

### 📄 `features/family/` (7 écrans)

| Fichier | Rôle |
|---------|------|
| `family_dashboard_screen.dart` | Dashboard famille : état du patient, dernière crise, vitaux live |
| `family_alerts_screen.dart` | Liste des alertes de crise du patient suivi |
| `family_signals_screen.dart` | Signaux vitaux du patient en temps réel |
| `family_habits_screen.dart` | Consultation des habitudes du patient |
| `family_location_screen.dart` | **Carte GPS** avec position du patient en temps réel |
| `family_settings_screen.dart` | Paramètres famille |
| `emergency_contacts_screen.dart` | Gestion des contacts d'urgence (ajout/suppression, appel/SMS) |

---

### 📄 `features/doctor/` (7 écrans)

| Fichier | Rôle |
|---------|------|
| `patients_list_screen.dart` | Liste de tous les patients du médecin |
| `patient_detail_screen.dart` | **Dossier patient complet** : historique crises, habitudes, prodromes, notes cliniques, prochain RDV |
| `vitals_screen.dart` | Signaux vitaux d'un patient sur 24h |
| `doctor_alerts_screen.dart` | Alertes de crise de tous les patients |
| `report_screen.dart` | **Génération de rapport PDF** avec données patient, graphiques, historique |
| `doctor_settings_screen.dart` | Paramètres médecin |
| `doctor_location_screen.dart` | Localisation GPS d'un patient |

---

### 📄 `features/admin/` (5 écrans)

| Fichier | Rôle |
|---------|------|
| `admin_dashboard_screen.dart` | Tableau de bord admin : statistiques globales (nb patients, médecins, crises) |
| `admin_accounts_screen.dart` | Liste de tous les comptes avec recherche et filtres |
| `admin_create_account_screen.dart` | **Création de compte** (patient, famille, médecin) avec liaison automatique |
| `admin_user_detail_screen.dart` | Détail d'un compte : modifier rôle, désactiver/activer, supprimer, lier patient/médecin |
| `admin_settings_screen.dart` | Paramètres administrateur |

---

### 📄 `features/shared/habits_data.dart`
**Rôle** : Données de référence sur les **habitudes épilepsie-friendly**. Liste de 6 items (`HabitItem`) avec titre, sous-titre, conseil, catégorie et détails :
- Sommeil régulier (7-9h)
- Médicaments (prise à heure fixe)
- Gestion du stress
- Exercice adapté (30 min/jour)
- Hydratation (1,5L/jour)
- Éviter l'alcool

---

## 🟤 8. BACKEND NODE.JS (backend/)

---

### 📄 `backend/package.json`
**Rôle** : Configuration npm du backend.

**Dépendances** : `express` (serveur HTTP), `cors` (cross-origin), `dotenv` (variables d'environnement), `firebase-admin` (SDK Firebase côté serveur)

---

### 📄 `backend/src/config/firebase.js`
**Rôle** : **Initialisation de Firebase Admin** côté serveur.

**Logique** :
1. Cherche un fichier `serviceAccountKey.json` dans le dossier config
2. Si trouvé → initialise avec les credentials du service account
3. Si absent → tente les credentials par défaut (GCP)
4. En cas d'échec → initialisation minimale avec un projectId mock pour ne pas crasher

**Exports** : `db` (Firestore), `auth` (Firebase Auth admin)

---

### 📄 `backend/src/app.js`
**Rôle** : **Serveur Express** avec 3 routes API.

**Routes** :

1. `GET /` → Health check — retourne le statut du serveur
2. `GET /api/patients/:patientId/seizures` → Liste des crises d'un patient depuis Firestore (via Firebase Admin)
3. `POST /api/seizures/predict` → **Prédiction de crise** côté serveur :
   - Reçoit : `accelData`, `gsrData`, `heartRateData`
   - Calcule un score basé sur des seuils (maxAccel > 3.5 → +0.50, avgGsr > 0.7 → +0.25, avgHr > 110 → +0.20)
   - Retourne le score + les analyses

**Port** : 3000 (configurable via `process.env.PORT`)

> **🎯 Question jury** : *« Quel est l'intérêt du backend Node.js si Flutter communique déjà avec Firebase ? »*
> → Le backend offre : (1) **abstraction** — l'app n'a pas besoin de connaître la structure Firestore ; (2) **logique métier centralisée** — les calculs de prédiction peuvent être améliorés côté serveur sans mise à jour de l'app ; (3) **sécurité** — le service account a plus de droits que les règles Firestore client ; (4) **scalabilité** — prépare l'intégration future d'un vrai modèle ML serveur (Python/TensorFlow).

---

## ☁️ 9. CLOUD FUNCTIONS (functions/)

---

### 📄 `functions/index.js`
**Rôle** : **Cloud Function** pour la suppression sécurisée d'un utilisateur Firebase Auth.

**`deleteAuthUser`** (Callable v2) :
- Vérifie que l'appelant est authentifié
- Reçoit un `uid` dans les données
- Supprime l'utilisateur de Firebase Auth via `admin.auth().deleteUser(uid)`
- Nécessaire car le SDK client ne peut pas supprimer d'autres comptes — seul le SDK Admin peut le faire

> **🎯 Question jury** : *« Pourquoi une Cloud Function pour la suppression ? »*
> → Le SDK Firebase client (Flutter) ne permet de supprimer que son propre compte. Pour qu'un admin puisse supprimer un autre utilisateur, il faut le SDK Admin qui s'exécute **côté serveur avec des privilèges élevés**. La Cloud Function est le mécanisme prévu par Firebase pour cela.

---

## 🟢 10. FICHIER GÉNÉRÉ

### 📄 `lib/firebase_options.dart`
**Rôle** : Fichier **auto-généré par FlutterFire CLI**. Contient les options de configuration Firebase (apiKey, appId, projectId, storageBucket) pour chaque plateforme (Android, iOS, Web, macOS, Windows).

---

## ❓ QUESTIONS PROBABLES DU JURY + ÉLÉMENTS DE RÉPONSE

### Architecture & Conception

| Question | Éléments de réponse |
|----------|-------------------|
| *Pourquoi Flutter ?* | Cross-platform (Android + iOS + Web), un seul codebase, performances natives, large communauté, intégration Firebase excellente |
| *Pourquoi Firebase et pas un backend custom complet ?* | BaaS (Backend-as-a-Service) : authentification clé en main, base de données temps réel, règles de sécurité déclaratives, hosting, storage, push notifications — réduit drastiquement le temps de développement |
| *Comment gérez-vous les différents rôles utilisateur ?* | Champ `role` dans Firestore + règles de sécurité côté serveur + redirection côté client via `RoleRouter` + écrans et providers filtrés par rôle |
| *Pourquoi Riverpod et pas Provider/BLoC ?* | Compile-time safety, pas de dépendance au BuildContext, support natif de `.family` (providers paramétrés), `.autoDispose` (nettoyage mémoire), et combinaison facile de providers |

### Machine Learning

| Question | Éléments de réponse |
|----------|-------------------|
| *Décrivez le pipeline ML de détection* | Fenêtre glissante de 50 échantillons → normalisation StandardScaler → 3 tenseurs d'entrée [1,50,3] (accel, gyro, bio) → modèle TFLite multi-input → softmax 5 classes → seuil label≥2 ET confiance≥0.85 |
| *Quelle est la différence entre détection et prévention ?* | **Détection** = temps réel, analyse les signaux capteurs bruts pour identifier une crise **en cours**. **Prévention** = toutes les 5 min, combine habitudes + bio normalisés pour prédire le **risque futur** |
| *Comment le modèle est-il mis à jour ?* | OTA via Firebase Storage : au démarrage, l'app compare la date de dernière modification du modèle distant avec la version locale et télécharge si nécessaire |
| *Qu'est-ce que le StandardScaler / RobustScaler ?* | Techniques de preprocessing ML : StandardScaler normalise par z = (x-μ)/σ, RobustScaler normalise par (x-médiane)/IQR — plus robuste aux outliers |

### BLE & IoT

| Question | Éléments de réponse |
|----------|-------------------|
| *Comment fonctionne la communication avec le bracelet ?* | Protocole BLE GATT : un service avec 4 caractéristiques (vitals NOTIFY, seizure NOTIFY, battery READ, command WRITE). Les données sont envoyées en binaire little-endian pour minimiser la taille des paquets |
| *Que se passe-t-il si le bracelet se déconnecte ?* | `autoConnect: true` pour la reconnexion automatique, alerte `braceletDisconnected` pour la famille/médecin, l'app continue de fonctionner mais sans données capteurs |

### Sécurité & RGPD

| Question | Éléments de réponse |
|----------|-------------------|
| *Comment protégez-vous les données des patients ?* | Règles Firestore (moindre privilège), chiffrement TLS en transit, authentification Firebase, consentement RGPD obligatoire, inférence ML locale (données restent sur l'appareil) |
| *Comment gérez-vous le consentement ?* | Écran dédié (`consent_screen.dart`), stockage local par UID, révocable à tout moment via les paramètres |

### Performance & Résilience

| Question | Éléments de réponse |
|----------|-------------------|
| *Comment gérez-vous le mode offline ?* | Rappels stockés dans SharedPreferences, modèle TFLite embarqué, détection fonctionne sans internet, fallback local pour la prédiction, Firestore avec cache offline natif |
| *Comment évitez-vous de surcharger Firestore ?* | Throttle 10s pour les signaux BLE, throttle 5min pour le score de prévention, pas de stockage de chaque échantillon BLE (seulement les agrégats) |
