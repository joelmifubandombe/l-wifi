<p align="center"><a href="https://congoleseyouth.cd/public/services/wifi-public" target="_blank"><img src="https://l-wifibok-admin.congoleseyouth.cd/images/wifi_logo.png" width="400" alt="L-WIFI Logo"></a></p>


# 📡 L-WIFI

## Système Professionnel de Gestion & Vente de Tickets

![Laravel](https://img.shields.io/badge/Laravel-10.x-red)
![React](https://img.shields.io/badge/React-18.x-blue)
![Inertia](https://img.shields.io/badge/Inertia.js-SPA-purple)
![Vite](https://img.shields.io/badge/Vite-Bundler-yellow)
![MySQL](https://img.shields.io/badge/MySQL-Database-orange)
![License](https://img.shields.io/badge/License-Private-lightgrey)

------------------------------------------------------------------------

# 📑 Table des matières

-   [Présentation](#présentation)
-   [Architecture](#architecture)
-   [Pourquoi cette architecture ?](#pourquoi-cette-architecture-)
-   [Fonctionnalités](#fonctionnalités)
-   [Structure du projet](#structure-du-projet)
-   [Installation](#installation)
-   [Déploiement](#déploiement)
-   [Roadmap](#roadmap)
-   [Auteur](#auteur)

------------------------------------------------------------------------

# Présentation

**L-WIFI** est une application web moderne développée avec **Laravel
(backend)** et **React via Inertia.js (frontend)**.

Elle permet la gestion complète : - Vente de tickets Wi-Fi - Gestion des
vendeurs - Suivi comptable - Reporting et statistiques

Le projet adopte une architecture hybride SPA permettant performance,
sécurité et maintenabilité.

------------------------------------------------------------------------

# Architecture

## Backend

-   PHP 8+
-   Laravel 10+
-   MVC Architecture
-   Eloquent ORM
-   Middleware & Validation
-   Sécurité CSRF & Auth intégrée

## Frontend

-   React 18
-   Inertia.js
-   Vite
-   TailwindCSS
-   JavaScript ES6+

## Base de données

-   MySQL
-   Migrations versionnées
-   Seeders

------------------------------------------------------------------------

# 🔍 Pourquoi cette architecture ?

L'utilisation de **Laravel + Inertia + React** permet :

✔ Éviter une API REST séparée\
✔ Garder le routing sécurisé Laravel\
✔ Obtenir une expérience SPA fluide\
✔ Simplifier la maintenance\
✔ Améliorer la productivité

Flux de requête :

Client (React) ↓ Inertia Request ↓ Route Laravel ↓ Controller ↓ Response
Inertia ↓ Props envoyées à React ↓ Rendu dynamique sans reload

------------------------------------------------------------------------

# Fonctionnalités

## 🎟 Gestion des Tickets

-   Création de types de tickets
-   Vente enregistrée automatiquement
-   Historique filtrable

## 👥 Gestion des Vendeurs

-   CRUD complet
-   Attribution des ventes
-   Suivi performance

## 📊 Reporting

-   Total par période
-   Statistiques consolidées
-   Vue synthétique

## 🔐 Sécurité

-   Authentification Laravel
-   Middleware
-   Rôles et permissions

------------------------------------------------------------------------

# Structure du projet

L-WIFI/ 
├── app/ (Logique métier Laravel) 
├── app_backend/ 
├── resources/ 
│ ├── js/ 
│ │ ├── Pages/ (Composants React Inertia) 
│ │ ├── Components/ 
│ │ └── app.jsx 
│ └── views/ 
├── routes/ 
├── database/ 
├── public/ 
├── config/ 
├── tests/ 
├── composer.json 
├── package.json 
└── vite.config.js

------------------------------------------------------------------------

# Installation

## Clonage

git clone https://github.com/Bar-dev12/L-WIFI.git cd L-WIFI

## Backend

composer install

## Frontend

npm install npm run dev

## Configuration

cp .env.example .env php artisan key:generate

Configurer la base de données dans .env

## Migration

php artisan migrate

## Lancement

php artisan serve

------------------------------------------------------------------------

# Déploiement

composer install --optimize-autoloader --no-dev npm run build php
artisan migrate --force php artisan optimize

Serveur configuré vers le dossier /public

------------------------------------------------------------------------

# Roadmap

-   Dashboard analytique avancé
-   Export PDF automatisé
-   Gestion multi-agences
-   Permissions granulaires
-   Module monitoring réseau

------------------------------------------------------------------------

# Auteur

Développé par Bar-dev12\
Projet professionnel -- L-WIFI System

------------------------------------------------------------------------

© 2026 L-WIFI -- Tous droits réservés