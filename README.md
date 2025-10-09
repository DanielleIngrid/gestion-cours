
# Projet PID – Gestion des Étudiants, Réussites et Inscriptions


## 🚀 Introduction

Ce projet a été développé dans le cadre du cours PID (Projet d’Intégration et Développement)** à l’ISFCE.  
Il s’agit d’une application web de gestion académique permettant :  
- La gestion des étudiants  
- L’encodage des réussites aux cours  
- L’inscription des étudiants aux modules  
- Une gestion des droits et rôles grâce à Spring Security  

Ce projet démontre l’utilisation des bonnes pratiques de développement en Spring Boot, avec un respect de l’architecture MVC, l’intégration de tests unitaires et une interface utilisateur en Thymeleaf.

---

## 🎯 Fonctionnalités principales

- **Étudiants**
  - Ajouter un étudiant
  - Modifier email et téléphone
  - Afficher le détail d’un étudiant (via un record)
  - Lister les étudiants

- **Réussites**
  - Ajouter une réussite (cours + pourcentage + école)
  - Lister les réussites d’un étudiant
  - Afficher toutes les réussites (admin/prof)

- **Inscriptions**
  - Inscrire un étudiant à un module d’une section
  - Lister les inscriptions d’un étudiant
  - Lister les inscriptions à un module

- **Gestion des droits**
  - Étudiant → accès uniquement à ses propres données
  - Professeur → accès à la liste et au détail des étudiants
  - Administrateur → accès complet

---

## 🏗️ Architecture technique

- **Langage** : Java 17+  
- **Framework** : Spring Boot 3.x  
- **Base de données** : H2 (mémoire)  
- **Frontend** : Thymeleaf  
- **Sécurité** : Spring Security avec gestion des rôles  
- **Tests** : JUnit 5  
- **Gestion de version** : Git/GitLab/GitHub  

Structure MVC adoptée :  
- **Controller** → gestion des requêtes HTTP  
- **Service** → logique métier  
- **DAO/Repository** → accès aux données via JPA  
- **Model** → classes métiers et entités JPA  
- **View** → pages Thymeleaf  

---

## 📊 Conception

### Entités principales
- **Etudiant**
  - id, username, nom, prenom, email, tel
- **Cours**
  - id, code, libellé
- **Reussite** (classe association entre Étudiant et Cours)
  - pourcentage (NUMERIC(4,2))
  - école
- **Module**
  - id, code, libellé, section
- **Inscription**
  - relation plusieurs-à-plusieurs entre Étudiant et Module

### Relations
- Étudiant ⬌ Reussite ⬌ Cours  
- Étudiant ⬌ Module (via Inscription)  

---

## 💻 Implémentation

- **DAO** : Interfaces JPA (ex: `IEtudiantJpaDao`) avec méthodes personnalisées (`findEtudiantByUsername`, `getListeEtudiants`, etc.)  
- **Services** : Contiennent la logique métier, validation et règles d’accès  
- **Contrôleurs** : Gèrent les routes comme `/etudiant/add`, `/reussite/liste/{id}`, `/inscription/add/{etudiant}/{section}`  
- **Vues** : Développées avec Thymeleaf (formulaires, listes, détails)  
- **Sécurité** : Configurée dans `SecurityConfig`, avec gestion des rôles ADMIN, PROF, ETUDIANT, SECRETARIAT  


## 📚 Compétences démontrées

- Développement d’une application web en **Spring Boot**  
- Utilisation de **JPA/Hibernate** pour la persistance des données  
- Implémentation de **tests unitaires** avec JUnit  
- Mise en place d’une **sécurité basée sur les rôles** avec Spring Security  
- Développement d’**interfaces Thymeleaf** et logique MVC  
- Collaboration et gestion de versions avec **Git/GitHub**  

---


Projet réalisé par GOUDJI Danielle dans le cadre du cours PID à l’ISFCE.  

---

## 📜 Licence

Projet académique – usage éducatif uniquement.  
