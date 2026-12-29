# Snapchat Username Checker

Fork/amélioration de [stoyo19/snapchat-checker](https://github.com/stoyo19/snapchat-checker).

Vérifie si un pseudonyme Snapchat est déjà pris ou s'il n'a aucun profil public.

## Prérequis
- Python 3
- `pip`

## Utilisation — Linux / macOS

```bash
mkdir snapchat-checker
cd snapchat-checker
git clone https://github.com/mundane-0/snapchat-checker.git

# Créer l'environnement virtuel et installer les dépendances
python3 -m venv .venv
source .venv/bin/activate
pip install -r checker/requirements.txt

# Créer ou éditer le fichier de listes (1 pseudonyme par ligne)
nano downloads/usernames.txt

# Lancer (télécharge des proxies publics, 50 threads) :
./run.sh

# Ou manuellement :
.venv/bin/python checker/main.py --download-proxies -t 50 --show-invalid
```

## Utilisation — Windows

```cmd
mkdir snapchat-checker
cd snapchat-checker
git clone https://github.com/mundane-0/snapchat-checker.git

# Créer l'environnement virtuel et installer les dépendances
python -m venv .venv
.venv\Scripts\activate
pip install -r checker/requirements.txt

REM Créer ou éditer le fichier de listes (1 pseudonyme par ligne)
notepad downloads\usernames.txt

# Lancer :
start.bat

# Ou manuellement :
.venv\Scripts\python checker/main.py --download-proxies -t 50 --show-invalid
```

Les fichiers `.bat` sont réservés à Windows. Sur Linux/macOS, utilisez `run.sh` ou lancez `checker/main.py` directement.

## Choisir les listes à vérifier
Lancez le checker sans l'option `-f` : il scanne votre dossier `Downloads` (ou `Téléchargements`), liste tous les fichiers `.txt` trouvés et vous demande d'en choisir un par son indice (ex. `0`, `1`, ou `all`).

## Options principales
- `-f/--file` : fichier ou dossier de listes (par défaut : scanne `~/Downloads`)
- `-o/--output` : fichier de sortie (par défaut `data/output/no_profile.txt`)
- `-t/--threads` : nombre de threads (par défaut 20)
- `--timeout` : timeout en secondes (par défaut 12)
- `--delay` : délai en secondes entre chaque vérification (par défaut 0)
- `--download-proxies` : télécharge/rafraîchit `downloads/proxy.txt`
- `--proxy-file` : fichier de proxies (par défaut `downloads/proxy.txt`)
- `--no-proxies` : désactive les proxies
- `--show-taken / --show-invalid / --show-errors` : affiche les catégories détaillées
- `--limit N` : ne vérifie que les N premiers pseudonymes

## Résultat
Les pseudonymes sans profil public sont écrits dans `data/output/no_profile.txt`.

> Note : Snapchat rate-limit fortement les connexions depuis une IP unique. En cas d'erreurs (403), réduisez les threads (`-t 1`) et ajoutez un délai (`--delay 1`), ou utilisez des proxies. `NO PROFILE` signifie simplement qu'aucun profil public n'a été trouvé. Vérifiez toujours dans l'application avant de conclure.
