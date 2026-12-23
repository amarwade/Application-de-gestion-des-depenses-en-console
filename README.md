# Gestion de dépenses en console

Application Java en ligne de commande pour suivre ses finances personnelles : on enregistre ses revenus et ses dépenses, on consulte l'historique et on suit son solde. Les transactions sont enregistrées dans un fichier texte et rechargées au démarrage.

Le code suit l'architecture MVC : la vue, le contrôleur et la logique métier sont séparés, et la logique métier accède aux données à travers une interface de dépôt.

## Aperçu

<table>
<tr>
<td width="50%" valign="top"><img src="docs/captures/ajout-depense.webp" alt="Ajout d'une dépense : type, montant, choix de la catégorie et description" width="100%"><br><sub>Ajout d'une dépense, avec le choix de la catégorie</sub></td>
<td width="50%" valign="top"><img src="docs/captures/historique-solde.webp" alt="Liste des transactions enregistrées puis affichage du solde actuel" width="100%"><br><sub>Historique des transactions et solde</sub></td>
</tr>
</table>

## Fonctionnalités

- Ajout d'un revenu (avec sa provenance) ou d'une dépense (avec sa catégorie et une description)
- Refus d'une dépense supérieure au solde disponible et d'un montant nul ou négatif
- Six catégories de dépenses : alimentation, transport, loyer, divertissement, santé, autres
- Historique des transactions, datées automatiquement
- Calcul du solde
- Suppression d'une transaction saisie par erreur
- Sauvegarde dans `transactions.txt` et rechargement au démarrage

## Lancer l'application

Prérequis : un JDK 17 ou plus récent.

Depuis la racine du projet, dans Git Bash, macOS ou Linux :

```bash
javac -encoding UTF-8 -d bin Main.java src/*.java src/*/*.java
java -cp bin Main
```

Dans PowerShell :

```powershell
javac -encoding UTF-8 -d bin (Get-ChildItem -Recurse -Filter *.java).FullName
java -cp bin Main
```

Le fichier `transactions.txt` est créé dans le dossier courant à la première transaction.

## Architecture

| Couche | Classes | Rôle |
| --- | --- | --- |
| Modèle | `Transaction`, `TransactionType`, `Category`, `FinanceManager` | Données d'une transaction et calcul du solde |
| Persistance | `TransactionRepository` (interface), `TransactionRepositoryImpl` | Lecture et écriture du fichier `transactions.txt` |
| Vue | `ConsoleView` | Menus, saisies et affichage dans la console |
| Contrôleur | `FinanceController` | Enchaîne les actions selon le choix de l'utilisateur |
| Point d'entrée | `Main` | Assemble les composants et démarre l'application |

```
├── Main.java
└── src
    ├── TransactionRepositoryImpl.java
    ├── controller/FinanceController.java
    ├── model/
    │   ├── Category.java
    │   ├── FinanceManager.java
    │   ├── Transaction.java
    │   └── TransactionType.java
    ├── repository/TransactionRepository.java
    └── view/ConsoleView.java
```

`FinanceManager` ne connaît que l'interface `TransactionRepository` : on peut remplacer le fichier texte par une base de données sans toucher à la logique métier. De même, seule `ConsoleView` dépend de la console.
