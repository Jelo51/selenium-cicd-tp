Le projet est structuré selon l'arborescence suivante  :

src/ : Contient le code source de l'application (HTML, CSS, JS).

tests/ : Contient les scripts de tests automatisés (test_selenium.py) et la configuration pytest.

.github/workflows/ : Contient le fichier de configuration du pipeline CI/CD.

- Automatisation des Tests (Selenium)
Nous avons développé une suite de tests en Python utilisant le framework Pytest et la librairie Selenium .

Scénarios couverts
Le script test_selenium.py valide les fonctionnalités critiques de l'application :


Smoke Test : Vérification que la page se charge et que le titre est correct .

Tests Fonctionnels :

Validation d'une addition standard.

Vérification de la gestion des erreurs (Division par zéro).

Test paramétré couvrant l'ensemble des opérations (+, -, *, /) via une boucle .

Exécution locale
Pour exécuter les tests, nous utilisons la commande suivante qui génère un rapport HTML autonome :

Bash
python -m pytest test_selenium.py -v --html=report.html --self-contained-html
[Référence commande : cite: 197]

- Intégration Continue (CI/CD)
Nous avons configuré un workflow GitHub Actions (ci-cd.yml) pour automatiser le processus de validation et de déploiement.

Structure du Pipeline
Le workflow est déclenché à chaque push sur les branches main ou develop . Il se compose de deux jobs :

Job de Test (test) :

Initialisation d'un environnement Ubuntu avec Python 3.9 et Google Chrome .

Installation des dépendances listées dans requirements.txt.

Exécution des tests Selenium en mode "headless" (sans interface graphique) pour être compatible avec le serveur CI.

Archivage du rapport de test (report.html) via l'action upload-artifact.

Job de Déploiement (deploy) :

Conditionné à la réussite des tests (needs: test).

Déploie automatiquement le contenu du dossier src/ sur GitHub Pages .

- Difficultés Rencontrées et Solutions Apportées
Durant la réalisation du TP, plusieurs obstacles techniques ont été surmontés. Voici les correctifs majeurs appliqués par rapport au sujet initial :

A. Problèmes liés aux Tests (Python/Selenium)
Persistance des données : Les tests échouaient de manière aléatoire car les champs de saisie conservaient les valeurs du test précédent.


Solution : Ajout systématique de la méthode .clear() avant chaque send_keys() pour garantir un état propre.

Conflit de Driver (WinError 193) : Une erreur d'exécution locale liée à webdriver-manager empêchait le lancement de Chrome.

Solution : Nettoyage du cache .wdm et mise à jour de la librairie via pip install --upgrade webdriver-manager.

B. Problèmes liés au Pipeline (GitHub Actions)
Action Obsolète : Le workflow initial échouait car l'action actions/upload-artifact@v3 est désormais dépréciée par GitHub.

Solution : Migration vers la version v4 dans le fichier YAML.

Erreur de Chemin : L'étape d'installation des dépendances échouait car le script cherchait requirements.txt dans le dossier tests/ alors qu'il se trouve à la racine.

Solution : Correction du chemin d'exécution dans le fichier ci-cd.yml.