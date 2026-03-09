# 🚀 Démarrage du projet L-WIFI

Ce guide permet de lancer le projet après l’avoir récupéré (clone ou téléchargement).

---

## Prérequis

- **PHP 8.2+** (avec extensions : mbstring, xml, pdo, sqlite ou mysql, curl, json, openssl)
- **Composer** ([getcomposer.org](https://getcomposer.org))
- **Node.js 18+** et **npm**
- **MySQL** (ou SQLite pour tester rapidement)

---

## 1. Ouvrir le projet en ligne de commande

```powershell
cd "e:\l-wifi\L-WIFI-main"
```

*(Remplacez par le chemin réel de votre dossier L-WIFI.)*

---

## 2. Installer les dépendances PHP

```powershell
composer install
```

Si `composer` n’est pas reconnu, utilisez le chemin complet de PHP et Composer, par exemple :

```powershell
php "C:\chemin\vers\composer.phar" install
```

---

## 3. Fichier d’environnement (.env)

Créer le fichier `.env` à partir de l’exemple :

```powershell
copy .env.example .env
```

Générer la clé d’application :

```powershell
php artisan key:generate
```

### Base de données

- **Option SQLite (simple pour démarrer)**  
  Dans `.env`, laissez par exemple :
  - `DB_CONNECTION=sqlite`  
  Puis créez le fichier de base si besoin :
  ```powershell
  type nul > database\database.sqlite
  ```

- **Option MySQL**  
  Décommentez et renseignez dans `.env` :
  - `DB_CONNECTION=mysql`
  - `DB_HOST=127.0.0.1`
  - `DB_PORT=3306`
  - `DB_DATABASE=laravel`
  - `DB_USERNAME=root`
  - `DB_PASSWORD=`

---

## 4. Migrations

```powershell
php artisan migrate
```

Répondre `yes` si demandé.

---

## 5. Dépendances frontend (JavaScript / React)

```powershell
npm install
```

---

## 6. Lancer l’application

**Option A – Tout en un (serveur + file d’attente + logs + Vite)**  
*(nécessite `npx` / Node)* reussi a demmarer l'application en

```powershell
composer run dev
```

**Option B – En deux terminaux**

Terminal 1 (backend) :

```powershell
php artisan serve
```

Terminal 2 (frontend avec Vite) :

```powershell
npm run dev
```

L’application sera accessible sur : **http://localhost:8000** (ou l’URL affichée par `php artisan serve`).

---

## 7. FlexPay – Documentation d’intégration

Vous avez mentionné le document **FlexPay_API_Documentation_v1_4** pour l’intégration du paiement.

- Si le fichier (PDF ou autre) est dans le projet, placez-le par exemple dans :
  - `docs/FlexPay_API_Documentation_v1_4.pdf`  
  ou un dossier `docs/` à la racine.
- Il n’a pas été trouvé dans le dépôt actuel. Dès qu’il est ajouté (ou que vous indiquez son emplacement), on pourra détailler l’intégration dans le `PaymentController` et les vues de vente.

Le projet contient déjà un `PaymentController` (backend et app) prêt à être adapté à l’API FlexPay.

---

## Dépannage rapide

| Problème | Action |
|----------|--------|
| `composer` introuvable | Installer Composer ou utiliser `php chemin/composer.phar` |
| Erreur base de données | Vérifier `.env` (DB_*) et que MySQL tourne ou que `database/database.sqlite` existe |
| Erreur après `npm run dev` | Vérifier Node/npm : `node -v` et `npm -v` |
| Page blanche | Vérifier `APP_KEY` dans `.env` et `php artisan config:clear` |

Une fois le projet démarré, vous pourrez enchaîner avec l’intégration FlexPay en suivant la documentation v1.4.
