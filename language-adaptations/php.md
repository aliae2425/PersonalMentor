# 🐘 PHP ADAPTATION - Mentor System

## 🎯 **Adaptations Spécifiques PHP**

### **🛠️ Outils et Environnement**
```bash
# Setup projet Composer
composer init

# Outils essentiels
composer require --dev phpunit/phpunit
composer require --dev squizlabs/php_codesniffer
composer require --dev friendsofphp/php-cs-fixer

# Dépendances courantes
composer require monolog/monolog
composer require vlucas/phpdotenv
composer require guzzlehttp/guzzle
```

### **📋 Template d'Exercice PHP**
```php
<?php
/*
🎯 EXERCICE XX : [CONCEPT] - [TITRE DESCRIPTIF]
===============================================

📚 THÉORIE APPROFONDIE :
[Explication avec focus web/serveur]

⚡ DIFFÉRENCES AVEC CONCEPTS PRÉCÉDENTS :
[Spécificités PHP (variables $, types faibles, web)]

🎯 AVANTAGES PHP :
- Simplicité développement web
- Écosystème mature (Laravel, Symfony)
- Déploiement facile et hébergement accessible

💡 MISSION PRATIQUE : 
[Mission orientée web/API]
1. Objectif 1
2. Objectif 2
3. Objectif 3
4. Objectif 4
5. Objectif 5

🔥 BONUS : [Défi architecture web]
*/

// 🎯 TON CODE ICI - [Instructions PHP]

function main() {
    echo "=== [TITRE PROGRAMME] ===" . PHP_EOL;
    // Structure guidée
}

// Point d'entrée
if (basename(__FILE__) === basename($_SERVER['SCRIPT_NAME'])) {
    main();
}
?>
```

### **🎮 Progression PHP**
- **Ex01-10 :** Bases (variables, tableaux, fonctions)
- **Ex11-20 :** Web (formulaires, sessions, cookies)
- **Ex21-30 :** OOP (classes, namespaces, autoload)
- **Ex31-40 :** Database (PDO, migrations, ORM)
- **Ex41-50 :** Framework (Laravel/Symfony au choix)

### **🔄 Validation PHP**
```bash
# Test unitaire
./vendor/bin/phpunit tests/

# Analyse code
./vendor/bin/phpcs --standard=PSR-12 exXX.php
./vendor/bin/php-cs-fixer fix exXX.php

# Execution
php exXX.php

# Serveur développement
php -S localhost:8000 exXX.php
```

### **🏆 Badges PHP**
- 🐘 **PHP Master** - Syntaxe et bonnes pratiques
- 🌐 **Web Developer** - Applications web
- 🗄️ **Database Pro** - Gestion données
- 🏗️ **Framework Expert** - Laravel/Symfony
- 🔐 **Security Ninja** - Sécurisation applications
- 🚀 **API Architect** - Services REST/GraphQL

### **📁 Projets Fil Rouge**
1. **Blog Personnel** (Ex01-20)
2. **E-commerce Simple** (Ex21-35)
3. **API RESTful Avancée** (Ex36-45)
4. **CMS Multi-tenant** (Ex46-50)

### **🔧 Configuration Spécifique**

#### **composer.json Example**
```json
{
    "name": "mentor/php-exercises",
    "autoload": {
        "psr-4": {
            "Exercises\\": "src/"
        }
    },
    "require-dev": {
        "phpunit/phpunit": "^9.0",
        "squizlabs/php_codesniffer": "*",
        "friendsofphp/php-cs-fixer": "*"
    }
}
```

#### **phpunit.xml**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<phpunit bootstrap="vendor/autoload.php">
    <testsuites>
        <testsuite name="exercises">
            <directory>tests</directory>
        </testsuite>
    </testsuites>
</phpunit>
```

### **📱 Spécificités Web PHP**
- **Sessions :** `session_start()`, `$_SESSION`
- **Formulaires :** `$_POST`, `$_GET`, validation
- **Fichiers :** `$_FILES`, upload sécurisé
- **Headers :** `header()`, redirections
- **Templating :** Twig, Smarty intégration

### **🔒 Sécurité PHP Focus**
- **Validation entrées :** `filter_var()`, sanitization
- **SQL Injection :** PDO prepared statements
- **XSS Protection :** `htmlspecialchars()`, CSP
- **CSRF Tokens :** Protection formulaires
- **Password Hashing :** `password_hash()`, `password_verify()`

### **📊 Testing PHP**
```php
// Test unitaire exemple
class ExXXTest extends PHPUnit\Framework\TestCase
{
    public function testFonctionPrincipale()
    {
        // 🎯 TON CODE TEST ICI
        $this->assertTrue(true);
    }
}
```
