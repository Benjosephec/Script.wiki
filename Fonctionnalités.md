# Fonctionnalités du CSV-Stock Manager

Le **CSV-Stock Manager** est conçu pour faciliter la gestion d'inventaire en ligne de commande avec des fichiers CSV. Ce programme vous permet de charger, rechercher, trier et résumer des données d'inventaire de manière rapide et efficace. Voici les fonctionnalités principales du programme, pensées pour répondre aux besoins courants de gestion d'inventaire, et optimisées pour une utilisation pratique.

## 1. Chargement des fichiers CSV

### Fonctionnalité
Permet de charger plusieurs fichiers CSV dans un même inventaire. Une fois chargés, les fichiers sont fusionnés en une base de données unique. Cette fonctionnalité est spécifique à l'importation des données à partir de fichiers externes.

### Objectif SMART
- **Spécifique** : Fusionner tous les fichiers CSV dans un même inventaire.
- **Mesurable** : Chaque fichier CSV importé est ajouté à l'inventaire de manière transparente.
- **Atteignable** : Permet l’importation simple de données depuis n’importe quel répertoire contenant des fichiers CSV bien structurés.
- **Réaliste** : Compatible avec tous les fichiers CSV ayant des en-têtes correspondants.
- **Temporellement défini** : L’importation d’un fichier ne prend que quelques secondes, en fonction de la taille des fichiers.

## 2. Recherche par produit ou catégorie

### Fonctionnalité
Permet de rechercher rapidement un produit ou une catégorie dans l'inventaire. Les utilisateurs peuvent spécifier un nom de produit ou une catégorie pour obtenir un retour précis.

### Objectif SMART
- **Spécifique** : Recherche instantanée par nom de produit ou par catégorie.
- **Mesurable** : Retourne la ou les correspondances exactes dans l'inventaire en fonction des critères fournis.
- **Atteignable** : Recherche facile grâce à la syntaxe simple de la commande `search`.
- **Réaliste** : Recherche basée sur des critères clairs et précis, sans nécessiter d'algorithmes complexes.
- **Temporellement défini** : La recherche d'un produit se fait en moins d'une seconde, indépendamment de la taille de l'inventaire.

## 3. Affichage des premières lignes de l'inventaire

### Fonctionnalité
Affiche un échantillon des premières lignes de l'inventaire afin de permettre à l'utilisateur de visualiser rapidement les données chargées. Il est possible de spécifier le nombre de lignes à afficher, selon les besoins.

### Objectif SMART
- **Spécifique** : Visualisation rapide des données de l'inventaire.
- **Mesurable** : Affiche le nombre exact de lignes spécifié.
- **Atteignable** : Idéal pour un aperçu rapide sans avoir à ouvrir manuellement le fichier.
- **Réaliste** : Affichage simple en ligne de commande.
- **Temporellement défini** : Affichage des premières lignes en moins d'une seconde.

## 4. Résumé des données par catégorie

### Fonctionnalité
Génère un résumé des données d'inventaire par catégorie, comprenant la quantité totale et le prix moyen des produits. Cette fonctionnalité est idéale pour obtenir une vue d'ensemble rapide de l'inventaire et des stocks disponibles.

### Objectif SMART
- **Spécifique** : Calcul du total des quantités et du prix moyen pour chaque catégorie.
- **Mesurable** : Retourne un résumé clair et précis, avec des valeurs numériques.
- **Atteignable** : Disponible pour toutes les catégories présentes dans l'inventaire, sans limitation.
- **Réaliste** : Résumé effectué à partir des données déjà présentes dans l'inventaire.
- **Temporellement défini** : Génération du résumé en moins de 2 secondes, peu importe la taille de l'inventaire.

## 5. Exportation des données

### Fonctionnalité
Permet d'exporter l'inventaire ou le résumé généré vers un fichier CSV. Cette fonctionnalité est utile pour sauvegarder les données ou pour les utiliser dans d’autres applications externes.

### Objectif SMART
- **Spécifique** : Sauvegarde des données dans un fichier CSV facilement réutilisable.
- **Mesurable** : Le fichier exporté contient exactement les données spécifiées.
- **Atteignable** : Simple à réaliser en utilisant la commande `summary` ou `export`.
- **Réaliste** : Permet de réutiliser facilement les données dans des outils externes (Excel, Google Sheets, etc.).
- **Temporellement défini** : Exportation rapide, généralement en moins de 5 secondes pour un inventaire de taille moyenne.

## 6. Tri des données par colonne

### Fonctionnalité
Offre la possibilité de trier les données de l'inventaire par n'importe quelle colonne (par exemple, prix, quantité, etc.), avec la possibilité d'inverser l'ordre du tri (croissant ou décroissant).

### Objectif SMART
- **Spécifique** : Tri flexible des données selon la colonne choisie.
- **Mesurable** : Le tri est effectué selon l'ordre de votre choix, avec un retour visuel immédiat.
- **Atteignable** : Commande simple à utiliser, compatible avec tous les formats d'inventaire.
- **Réaliste** : Permet de trier des milliers de lignes sans compromettre la performance.
- **Temporellement défini** : Le tri est effectué en quelques secondes, même avec un inventaire de grande taille.

## 7. Commande de fermeture

### Fonctionnalité
Permet de quitter proprement le programme lorsque l’utilisateur a terminé ses opérations. Cette fonctionnalité est cruciale pour garantir que les données ne soient pas perdues et que le programme se termine correctement.

### Objectif SMART
- **Spécifique** : Fermeture propre et sécurisée de l’application.
- **Mesurable** : Aucune donnée n'est perdue au moment de la fermeture.
- **Atteignable** : Commande simple et intuitive.
- **Réaliste** : Ne nécessite aucune configuration particulière.
- **Temporellement défini** : Fermeture du programme en moins d'une seconde.

---

Ces fonctionnalités ont été pensées pour être pratiques, efficaces et adaptées à une gestion rapide des stocks et des inventaires, tout en étant optimisées pour des performances élevées, même avec un grand nombre de données. Chaque fonctionnalité répond à un besoin précis, tout en garantissant que l'utilisateur puisse effectuer ses tâches de manière simple et rapide.

