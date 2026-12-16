# Intrusion Detection

Gestion de la detection d'intrusion sur un reseau local. ENSAK (S5), Equipe 3.
Application Streamlit + MySQL (XAMPP). Les donnees sont deja dans le fichier SQL ; on peut en ajouter depuis l'application.

## Structure
```
Home.py                 point d'entree : connexion + menu par sections
core/                   code commun : db.py (MySQL), auth.py (connexion, roles), detection.py (regles), ui.py (style)
pages/                   un fichier = un ecran (9 ecrans)
sql/intrusion_detection.sql   tables + donnees completes (a importer)
.streamlit/config.toml  telemetrie desactivee + theme
requirements.txt        liste imposee par la professeure
```

## Installation
1. XAMPP : demarrer **Apache** et **MySQL** (arreter tout autre MySQL, port 3306).
2. Bouton **Admin** sur MySQL (phpMyAdmin), onglet **Importer**, choisir `sql/intrusion_detection.sql`, **Executer**.
3. Python 3.12 (ou plus ancien : numpy<2.0 n'existe pas pour 3.13). Dans le dossier du projet :
```
py -3.12 -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python -m streamlit run Home.py
```
Au laboratoire : MySQL `root`, mot de passe vide (voir `core/db.py`).

## Comptes
admin / admin123 (administrateur) - analyste / analyste123 - lecteur / lecteur123.
Comptes personnels des membres : mot de passe `demo1234`.

Remise a zero de la demo : re-importer `sql/intrusion_detection.sql`.
