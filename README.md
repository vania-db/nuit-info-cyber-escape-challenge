# 🔐 Cyber Escape Challenge — Nuit de l'Info (Défi AMAN Technologies)

![Status](https://img.shields.io/badge/Status-En_développement-blue)
![Formation](https://img.shields.io/badge/BTS_SIO-Option_SLAM_2ème_année-success)
![Theme](https://img.shields.io/badge/Thème-Cybersécurité_%26_Web-red)

## 📋 Présentation du Projet

Ce projet a été développé dans le cadre de **La Nuit de l'Info** en réponse au défi **« Cyber Escape Challenge »** proposé par **AMAN Technologies** (via le hub *Institut Supérieur du Numérique - SupNum*).

L'objectif est d'intégrer nativement un **mini-jeu d'évasion numérique (type Capture The Flag / Escape Game)** au sein d'une application web principale. Le joueur incarne un auditeur en cybersécurité (approche *DevSecOps* & *Zero Trust*) chargé de sécuriser la plateforme en résolvant **3 énigmes techniques** liées au contexte de l'application.

---

## 🎯 Objectifs Pédagogiques & Compétences BTS SIO (SLAM)

Ce dépôt fait partie de mon **portfolio professionnel (BTS SIO 2ème année - Option SLAM)** et met en œuvre les blocs de compétences suivants :

* **Bloc 1 — Support et mise à disposition de services informatiques :**
  * Gestion de version avec Git et GitHub (architecture claire, documentation).
  * Déploiement d'une solution web accessible et responsive.
* **Bloc 2 — Conception et développement d'applications (SLAM) :**
  * Architecture logicielle modulaire (séparation des responsabilités : moteur de jeu, validation, énigmes).
  * Manipulation dynamique du DOM, gestion d'états et interactions visuelles en 2D.
* **Bloc 3 — Cybersécurité des services informatiques :**
  * Sensibilisation et mise en pratique des vulnérabilités web courantes (OWASP).
  * Implémentation de mécanismes de vérification par empreinte cryptographique (**SHA-256** via l'API Web Crypto) afin d'éviter l'exposition des réponses en clair dans le code source.
  * Analyse de journaux d'événements (*Digital Forensics* / *Network Security*).

---

## 🧩 Scénario et Énigmes Intégrées

Le mini-jeu est directement relié au thème de l'application principale et s'articule autour de **3 épreuves** :

1. **Épreuve 1 — Web Security (Inspection & Exposition de données) :**
   * *Objectif :* Identifier une faille de configuration côté client (commentaires oubliés, stockage local ou en-têtes simulés) pour récupérer un jeton d'accès.
2. **Épreuve 2 — Cryptography (Déchiffrement) :**
   * *Objectif :* Décoder et déchiffrer une communication interceptée (encodage Base64 + chiffrement par substitution) afin de restaurer l'intégrité d'un identifiant système.
3. **Épreuve 3 — Digital Forensics & Network Security :**
   * *Objectif :* Analyser un extrait de logs réseau (`server-logs.txt`) pour détecter une adresse IP malveillante et l'endpoint ciblé lors d'une tentative d'intrusion.

---

## 🛠️ Stack Technique

* **Frontend :** HTML5 sémantique, CSS3 (Animations 2D, interface style terminal/cyber), JavaScript Vanilla (ES6+ Modules).
* **Sécurité :** Web Crypto API (`SubtleCrypto` pour la validation SHA-256 des flags).
* **Outils :** Git, GitHub.

---

## 🚀 Installation et Lancement en Local

1. Cloner le dépôt :
   ```bash
   git clone [https://github.com/VOTRE_UTILISATEUR/nuit-info-cyber-escape-challenge.git](https://github.com/VOTRE_UTILISATEUR/nuit-info-cyber-escape-challenge.git)
