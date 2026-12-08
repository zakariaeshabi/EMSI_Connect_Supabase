![EMSI Connect](docs/assets/banner.svg)

# EMSI Connect — Flutter et Supabase

Espace étudiant multiplateforme réunissant authentification, profil, cours, multimédia et gestion personnelle des tâches. Cette version prolonge le [prototype Flutter local](https://github.com/zakariaeshabi/Trying_flutter) avec Supabase Auth et une table de tâches suivie en temps réel.

**Flutter · Dart · Material 3 · Supabase Auth · PostgreSQL / Realtime**

## Fonctionnalités

| Domaine | Fonctionnement |
|---|---|
| Authentification | Inscription email/mot de passe, connexion, session et déconnexion |
| Compte | Métadonnées de nom, téléphone et description à l'inscription |
| Tâches | Ajout, consultation, validation et suppression des tâches de l'utilisateur |
| Interface | Accueil, cours, profil, détails et paramètres |
| Multimédia | Sélection d'image, enregistrement et lecture audio |
| Apparence | Thème clair et sombre |

Le profil et certains contenus pédagogiques comportent encore des exemples d'interface. Le flux de session et les tâches utilisent réellement Supabase.

## Architecture

~~~mermaid
flowchart LR
  F[Application Flutter] --> A[Supabase Auth]
  A --> S[Session utilisateur]
  F --> T[Table tasks]
  T --> R[PostgreSQL / politiques RLS]
  T --> RT[Flux Realtime]
  RT --> F
~~~

## Démarrage

Prérequis : Flutter et Dart compatibles avec **^3.13.5**, ainsi qu'un projet Supabase personnel.

~~~bash
git clone https://github.com/zakariaeshabi/EMSI_Connect_Supabase.git
cd EMSI_Connect_Supabase
flutter pub get
~~~

Copier **config/app.example.json** en **config/app.local.json**, puis renseigner SUPABASE_URL et SUPABASE_PUBLISHABLE_KEY. Le fichier local est ignoré par Git.

~~~bash
flutter run --dart-define-from-file=config/app.local.json
~~~

Pour Chrome, ajouter **-d chrome**. La configuration fournit au SDK Supabase Flutter une clé cliente publishable.

### Base de données

Le schéma minimal et les politiques d'appartenance sont fournis dans [database/tasks.sql](database/tasks.sql). L'exécuter dans son propre projet Supabase, puis activer la table tasks pour Realtime depuis le tableau de bord. La table contient id, user_id, title, description, completed et created_at. La confirmation d'email dépend du paramétrage Supabase Auth.

Les politiques RLS limitent lecture et modification à **auth.uid() = user_id**. Le filtre Flutter seul ne remplace pas ces règles. Une clé publishable est destinée au client ; une clé secret ou service_role ne doit jamais être embarquée. Voir la [documentation Supabase sur les clés](https://supabase.com/docs/guides/getting-started/api-keys).

## Structure

~~~text
lib/main.dart                Initialisation Supabase et gestion de session
lib/screens/                 Écrans de l'application
lib/screens/tasks_page.dart  CRUD et flux des tâches
lib/utils/validators.dart    Validation des formulaires
config/app.example.json      Modèle de configuration sans clé
database/tasks.sql           Schéma et politiques RLS
test/                        Tests de widgets hérités du prototype
~~~

## Vérification

~~~bash
flutter analyze
flutter test
~~~

Les tests de widgets hérités du prototype ne constituent pas une validation de l'authentification distante. Vérifier les comptes, la confirmation d'email et l'isolement des tâches avec deux utilisateurs dans son propre environnement Supabase.

## Sécurité et contribution

Consulter [SECURITY.md](SECURITY.md) pour la configuration locale et les signalements. Pour proposer une modification, ouvrir une branche avec une description du problème, les changements et les vérifications effectuées. Utiliser uniquement des données fictives dans les exemples et captures.

## Autres projets

[SmartRecruit IA](https://github.com/zakariaeshabi/SmartRecruitIA) · [SmartParking Android](https://github.com/zakariaeshabi/SmartParking-project) · [API SmartParking](https://github.com/zakariaeshabi/smartparking-backend) · [Med-RDV](https://github.com/zakariaeshabi/Med-RDV) · [EMSI Connect](https://github.com/zakariaeshabi/EMSI_Connect_Supabase) · [Prototype Flutter](https://github.com/zakariaeshabi/Trying_flutter)
