# 🎵 Jam4All – Système d’Authentification

## 1. Vue d’ensemble

Le système d’authentification de Jam4All repose sur une séparation claire entre :

- l’identité interne (User)
- les connexions aux plateformes externes (PlatformAccount)

Le workflow se déroule en trois étapes principales.

---

## 2. Étape A : Authentification Jam4All

L’utilisateur se connecte via un système classique.

**Technologies :**

- Spring Security
- JWT

**Résultat :**

- génération d’un Access Token Jam4All
- accès sécurisé aux endpoints backend

---

## 3. Étape B : Autorisation OAuth2

L’utilisateur connecte une plateforme externe (ex: Spotify).

**Processus :**

1. redirection vers la plateforme
2. acceptation des permissions (scopes)
3. retour avec un authorization code

---

## 4. Étape C : Échange et persistance

Le backend :

1. échange le code contre :
   - access_token
   - refresh_token

2. identifie l’utilisateur via le JWT

3. crée ou met à jour un PlatformAccount

---

## 5. Modèle de données

### User

```text
User
- id (UUID)
- email
- password (BCrypt)
- created_at
```
User 1 ──── N PlatformAccount