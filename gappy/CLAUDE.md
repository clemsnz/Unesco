# Gappy — Documentation permanente du projet

> Ce fichier est la mémoire technique du projet. Claude le relit au début de
> chaque session. Toute décision technique importante doit y être consignée
> (section « Journal des décisions »).

## 1. Le projet

- **Gappy** : application mobile professionnelle, destinée à être vendue sur
  l'**App Store** (iPhone) et le **Google Play Store** (Android).
- Application de production réelle : ni maquette, ni site web.
- Le cahier des charges fonctionnel **n'a pas encore été transmis**.
  → Aucune fonctionnalité ne doit être développée avant sa réception.

## 2. Rôles et façon de travailler

- **Cofondatrice** : porte la vision produit, débutante en développement.
- **Claude** : développeur senior et directeur technique.
- Toutes les explications se font **en français, avec des mots simples**.
  Chaque manipulation est expliquée : ce qu'on fait, pourquoi, et ce que ça change.
- Claude effectue lui-même les opérations techniques quand c'est possible.
- **Aucun service payant** (abonnement, offre payante, achat, carte bancaire)
  n'est souscrit sans l'autorisation explicite de la cofondatrice.
  Toujours privilégier les offres gratuites et signaler à l'avance tout coût.

## 3. Pile technique (choisie par la cofondatrice)

| Brique | Rôle, en simple |
|---|---|
| **React Native** | Permet d'écrire une seule application qui tourne sur iPhone et Android. |
| **Expo** | Boîte à outils au-dessus de React Native : simplifie le lancement, les tests sur téléphone et la publication dans les stores. |
| **TypeScript** | Le langage de programmation. C'est du JavaScript avec des « types » qui détectent beaucoup d'erreurs avant même de lancer l'app. |
| **Supabase** | Le « serveur » de l'app : base de données, comptes utilisateurs (connexion), stockage de fichiers. |
| **GitHub** | Le coffre-fort du code : historique de chaque modification, sauvegarde, travail en équipe. |

Outils associés prévus (gratuits au départ) :
- **Expo Go** (app gratuite sur téléphone) pour tester l'app pendant le développement.
- **EAS (Expo Application Services)** pour fabriquer les versions installables et
  les envoyer aux stores. Offre gratuite limitée ; offre payante possible plus tard
  → **à valider avec la cofondatrice avant toute souscription.**

## 4. Coûts connus à prévoir (rien n'est souscrit)

| Élément | Coût indicatif | Statut |
|---|---|---|
| Compte développeur Apple | ~99 $/an | Non souscrit — obligatoire pour l'App Store |
| Compte développeur Google Play | ~25 $ une fois | Non souscrit — obligatoire pour le Play Store |
| Supabase | Gratuit (offre Free) au départ | Non créé |
| Expo / EAS | Gratuit (offre Free) au départ | Non créé |

Ces montants sont indicatifs et doivent être revérifiés sur les sites officiels
au moment de la souscription.

## 5. Environnement de développement (état au 17/12/2026)

Le travail se fait dans un **environnement cloud** (un ordinateur distant géré
par Claude Code), pas sur l'ordinateur personnel de la cofondatrice.

Vérifié et fonctionnel :
- Node.js 22.23, npm 10.9, Git 2.43, GitHub CLI 2.89, Java 21, Docker.
- Création d'un projet Expo + TypeScript testée avec succès
  (Expo SDK 58, React Native 0.88, React 19.3, TypeScript 6.0) :
  vérification TypeScript OK, compilation Android OK.

Limites connues de cet environnement :
- Pas de simulateur iPhone (nécessite un Mac) ni d'émulateur Android :
  les tests visuels se feront sur le **vrai téléphone** de la cofondatrice via
  **Expo Go**, ou via les builds EAS.
- Le réseau n'autorise pas encore les serveurs d'Expo (`api.expo.dev`) ni de
  Supabase (`*.supabase.co`). Il faudra les autoriser au moment où on en aura besoin.

## 6. Organisation du code

- Pour l'instant, ce dossier `gappy/` vit dans le dépôt GitHub `clemsnz/unesco`
  (qui contient d'autres projets sans rapport).
- **Recommandation du directeur technique** : déplacer Gappy dans un dépôt GitHub
  privé et dédié (ex. `gappy`) avant le début du développement. Décision en attente.

## 7. Conventions (à appliquer dès le début du développement)

- Code en TypeScript strict ; aucun `any` sans justification.
- Noms de code (variables, fichiers) en anglais ; textes affichés et
  documentation en français.
- Aucune clé secrète dans le code ni dans GitHub (fichiers `.env` exclus).
- Chaque changement passe par une branche Git, puis est fusionné.
- Messages de commit clairs, en français.

## 8. Journal des décisions

| Date | Décision | Raison |
|---|---|---|
| 17/12/2026 | Pile : React Native + Expo + TypeScript + Supabase + GitHub | Choix de la cofondatrice ; une seule base de code pour iOS et Android. |
| 17/12/2026 | Aucun développement de fonctionnalité avant le cahier des charges complet | Demande de la cofondatrice. |
| 17/12/2026 | Aucun service payant sans autorisation | Demande de la cofondatrice. |

## 9. Prochaines étapes

1. Décider où vit le code (dépôt dédié recommandé).
2. Recevoir le cahier des charges complet de Gappy.
3. Ensuite seulement : créer le squelette de l'app, l'architecture, puis les fonctionnalités.
