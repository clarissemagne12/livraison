# A. Guide_installation.md

## Contenu

1. Présentation du projet
2. Prérequis logiciels
3. Installation de Python
4. Création de l'environnement virtuel
5. Installation des bibliothèques
6. Organisation des dossiers
7. Chargement du jeu de données
8. Exécution du notebook
9. Sauvegarde et rechargement du modèle
10. Lancement de l'application
11. Procédure de réentraînement
12. Dépannage

## Exemples de commandes

Création de l'environnement virtuel :

```bash
python -m venv .venv
.venv\Scripts\activate
pip install pandas numpy scikit-learn joblib jupyter streamlit
# A. Guide_installation.md
# B. Model_Card.md
Cette fiche doit présenter :RubriqueContenuNom du modèleSmartDelivery MLVersion1.0AlgorithmeRégression logistiqueTypeClassification binaireDonnéeslivraisons.csvCibleretardEntréesNeuf variables métierSortiesClasse, probabilité, alerteSauvegardepipeline.joblibC. Manuel_utilisateur.pdfLe manuel sera destiné au responsable logistique.ProcédureOuvrir l'application SmartDelivery ML.Renseigner les informations de la commande.Vérifier les valeurs saisies.Cliquer sur « Prédire ».Consulter la classe prédite.Consulter la probabilité de retard.Lire l'alerte.Décider de la conduite à tenir.