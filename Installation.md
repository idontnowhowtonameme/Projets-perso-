INSTALLATION COMPLÈTE - VISUALISEUR MÉDICAL VOLUMÉTRIQUE
Voici la liste exhaustive de tout ce que vous devez installer pour ce projet ambitieux :

1. SYSTÈME D'EXPLOITATION & ENVIRONNEMENT DE BASE
Option A : Windows 10/11 avec WSL2 (Recommandé)
powershell
# Dans PowerShell en tant qu'administrateur :
wsl --install -d Ubuntu-22.04
wsl --set-version Ubuntu-22.04 2
wsl --update
Option B : Linux Ubuntu 22.04 LTS (Idéal)
bash
sudo apt update && sudo apt upgrade -y
2. COMPILATEURS & OUTILS DE DÉVELOPPEMENT
bash
# Outils de base
sudo apt install -y build-essential cmake git curl wget unzip

# Compilateurs C++ modernes
sudo apt install -y gcc-11 g++-11 clang-14 clang-14-tools
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-11 100
sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-11 100

# Outils de débogage et profiling
sudo apt install -y gdb valgrind kcachegrind
sudo apt install -y linux-tools-common linux-tools-generic

# Gestion de versions multiples
sudo apt install -y software-properties-common
3. PYTHON & ÉCOSYSTÈME SCIENTIFIQUE
bash
# Python 3.10+
sudo apt install -y python3.10 python3.10-dev python3.10-venv
sudo apt install -y python3-pip python3-wheel

# Création d'environnement virtuel
python3.10 -m venv ~/venv/med-viewer
source ~/venv/med-viewer/bin/activate

# Librairies Python essentielles
pip install --upgrade pip
pip install numpy scipy matplotlib ipython jupyter notebook
pip install pandas scikit-learn scikit-image pillow
pip install pydicom pynetdicom SimpleITK itk
pip install fastapi uvicorn python-multipart
pip install aiofiles sqlalchemy asyncpg psycopg2-binary
pip install pybind11 ninja
pip install pytest pytest-asyncio pytest-cov
pip install black flake8 mypy isort
4. C++ LIBRAIRIES SCIENTIFIQUES
bash
# Algèbre linéaire
sudo apt install -y libeigen3-dev

# Traitement d'image et DICOM
sudo apt install -y libdcmtk-dev libgdcm3-dev
sudo apt install -y libinsighttoolkit5-dev libvtk9-dev

# Performances et parallélisme
sudo apt install -y libomp-dev libtbb-dev
sudo apt install -y libopenblas-dev liblapack-dev libatlas-base-dev

# Graphisme et fenêtrage
sudo apt install -y libgl1-mesa-dev libglu1-mesa-dev freeglut3-dev
sudo apt install -y libx11-dev libxrandr-dev libxinerama-dev libxcursor-dev libxi-dev

# Compression et formats
sudo apt install -y zlib1g-dev libjpeg-dev libpng-dev libtiff-dev
sudo apt install -y libopenjp2-7-dev libcharls-dev libxml2-dev

# Build tools avancés
sudo apt install -y ccache distcc cmake-curses-gui
5. NODE.JS & FRONTEND
bash
# Node.js 18+ via NodeSource
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs

# Vérification
node --version
npm --version

# Packages globaux utiles
sudo npm install -g typescript ts-node
sudo npm install -g webpack webpack-cli
sudo npm install -g @vitejs/create-vite
sudo npm install -g prettier eslint
6. DOCKER & CONTAINERISATION
bash
# Docker Engine
sudo apt install -y docker.io docker-compose
sudo systemctl enable --now docker
sudo usermod -aG docker $USER  # Redémarrer la session après

# Docker Compose v2
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
7. BASE DE DONNÉES
bash
# PostgreSQL avec PostGIS
sudo apt install -y postgresql-14 postgresql-14-postgis-3
sudo apt install -y postgresql-14-postgis-3-scripts

# Client et outils
sudo apt install -y pgadmin4 postgresql-client-14

# Configuration
sudo systemctl enable --now postgresql
sudo -u postgres psql -c "CREATE USER med_viewer WITH PASSWORD 'secure_password';"
sudo -u postgres psql -c "CREATE DATABASE med_volume_viewer OWNER med_viewer;"
8. ÉDITEURS & IDEs
Visual Studio Code (Recommandé)
bash
# Installation
wget -qO- https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > packages.microsoft.gpg
sudo install -o root -g root -m 644 packages.microsoft.gpg /etc/apt/trusted.gpg.d/
sudo sh -c 'echo "deb [arch=amd64,arm64,armhf signed-by=/etc/apt/trusted.gpg.d/packages.microsoft.gpg] https://packages.microsoft.com/repos/code stable main" > /etc/apt/sources.list.d/vscode.list'
sudo apt update
sudo apt install -y code

# Extensions essentielles (à installer dans VSCode)
code --install-extension ms-vscode.cpptools
code --install-extension ms-python.python
code --install-extension christian-kohler.npm-intellisense
code --install-extension bradlc.vscode-tailwindcss
code --install-extension ms-azuretools.vscode-docker
code --install-extension ms-vscode.cmake-tools
code --install-extension twxs.cmake
code --install-extension xaver.clang-format
code --install-extension ms-vscode-remote.remote-wsl
Alternative : CLion (Licence étudiante gratuite)
bash
# Télécharger depuis https://www.jetbrains.com/clion/
sudo snap install clion --classic
9. OUTILS SPÉCIALISÉS MÉDICAUX
bash
# DICOM Toolkit (DCMTK) - Version complète
wget https://dicom.offis.de/download/dcmtk/dcmtk365/dcmtk-3.6.5.tar.gz
tar -xzf dcmtk-3.6.5.tar.gz
cd dcmtk-3.6.5
mkdir build && cd build
cmake -DDCMTK_WITH_OPENSSL=ON -DDCMTK_WITH_ZLIB=ON ..
make -j$(nproc)
sudo make install
cd ../..

# GDCM (Grassroots DICOM)
sudo apt install -y libgdcm-tools gdcm-doc

# Orthanc - Serveur DICOM pour tests
wget https://www.orthanc-server.com/downloads/get.php?path=/orthanc/1.11.2/Orthanc-1.11.2-Linux-x86_64.AppImage
chmod +x Orthanc-*.AppImage
10. OUTILS 3D & GRAPHIQUES
bash
# Blender (pour modèles 3D de test)
sudo snap install blender --classic

# MeshLab (traitement maillages)
sudo apt install -y meshlab

# ParaView (visualisation scientifique)
sudo apt install -y paraview

# GLM (OpenGL Mathematics)
sudo apt install -y libglm-dev

# Assimp (import modèles 3D)
sudo apt install -y libassimp-dev
11. SÉCURITÉ & MONITORING
bash
# Outils de sécurité
sudo apt install -y openssl libssl-dev
sudo apt install -y fail2ban ufw

# Monitoring
sudo apt install -y htop nmon iotop iftop
sudo apt install -y sysstat net-tools

# Tests de performance
sudo apt install -y apache2-utils siege
12. PROJECT INITIAL SETUP
bash
# Création du projet
mkdir -p ~/Projects/med-volume-viewer
cd ~/Projects/med-volume-viewer

# Initialisation Git
git init
echo "# Medical Volume Viewer - Advanced DICOM Visualization" > README.md

# Structure des dossiers
mkdir -p {cpp,frontend,api,docs,scripts,data,tests}
mkdir -p cpp/{dicom,volume,algorithms,bindings,utils}
mkdir -p frontend/{src,public,components,shaders,workers,styles}
mkdir -p api/{models,routes,middleware,services,config}
mkdir -p docs/{technical,medical,api,deployment}
mkdir -p data/{dicom,synthetic,models,exports}
mkdir -p tests/{unit,integration,performance}

# Fichiers de configuration de base
touch .gitignore .dockerignore
touch CMakeLists.txt pyproject.toml requirements.txt
touch package.json tsconfig.json vite.config.ts
touch docker-compose.yml Dockerfile Dockerfile.dev
touch .env.example .prettierrc .eslintrc.json
13. FICHIERS DE CONFIGURATION ESSENTIELS
.gitignore
gitignore
# Dependencies
node_modules/
venv/
__pycache__/
*.pyc
*.pyo
*.pyd
.Python
env/
build/
dist/
*.egg-info/
.cache/

# IDE
.vscode/
.idea/
*.swp
*.swo
*~

# Runtime data
*.db
*.sqlite
*.log
logs/

# DICOM data (sensitive)
data/dicom/*
!data/dicom/.gitkeep

# Environment variables
.env

# Build artifacts
*.exe
*.out
*.app
package.json initial
json
{
  "name": "med-volume-viewer",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "tsc && vite build",
    "preview": "vite preview",
    "lint": "eslint . --ext ts,tsx --report-unused-disable-directives --max-warnings 0",
    "format": "prettier --write ."
  },
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "three": "^0.156.1",
    "@react-three/fiber": "^8.14.4",
    "@react-three/drei": "^9.90.5",
    "zustand": "^4.4.7",
    "axios": "^1.6.2",
    "react-router-dom": "^6.20.1",
    "tailwindcss": "^3.3.6",
    "framer-motion": "^10.16.16"
  },
  "devDependencies": {
    "@types/react": "^18.2.45",
    "@types/react-dom": "^18.2.18",
    "@types/three": "^0.158.2",
    "@typescript-eslint/eslint-plugin": "^6.14.0",
    "@typescript-eslint/parser": "^6.14.0",
    "@vitejs/plugin-react": "^4.2.1",
    "autoprefixer": "^10.4.16",
    "eslint": "^8.55.0",
    "eslint-plugin-react-hooks": "^4.6.0",
    "eslint-plugin-react-refresh": "^0.4.5",
    "postcss": "^8.4.32",
    "prettier": "^3.1.1",
    "typescript": "^5.3.3",
    "vite": "^5.0.8"
  }
}
14. SCRIPT D'INSTALLATION AUTOMATISÉE
Créez scripts/setup.sh :

bash
#!/bin/bash
set -e

echo "🚀 Installation du Visualiseur Médical Volumétrique"

# Couleurs pour les messages
RED='\033[0;31m'
GREEN='\033[0;32m'
NC='\033[0m'

# Fonction de vérification
check_install() {
    if command -v $1 &> /dev/null; then
        echo -e "${GREEN}✓ $1 installé${NC}"
    else
        echo -e "${RED}✗ $1 NON installé${NC}"
        exit 1
    fi
}

echo "1. Mise à jour du système..."
sudo apt update && sudo apt upgrade -y

echo "2. Installation des outils de base..."
sudo apt install -y build-essential cmake git curl wget

echo "3. Installation Python..."
sudo apt install -y python3.10 python3.10-venv python3-pip

echo "4. Installation Node.js..."
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs

echo "5. Installation Docker..."
sudo apt install -y docker.io docker-compose
sudo usermod -aG docker $USER

echo "6. Installation librairies C++..."
sudo apt install -y libeigen3-dev libdcmtk-dev libomp-dev

echo "7. Vérification des installations..."
check_install gcc
check_install g++
check_install python3.10
check_install pip3
check_install node
check_install npm
check_install docker
check_install cmake

echo "✅ Installation terminée !"
echo "🔧 Prochaines étapes :"
echo "   source ~/venv/med-viewer/bin/activate"
echo "   cd ~/Projects/med-volume-viewer"
echo "   npm install"
echo "   pip install -r requirements.txt"
15. VÉRIFICATION FINALE
Créez scripts/check_env.py pour vérifier l'environnement :

python
import sys
import subprocess
import platform

def check_command(cmd, version_flag='--version'):
    try:
        result = subprocess.run([cmd, version_flag], 
                              capture_output=True, text=True)
        return result.stdout.strip()
    except:
        return "NON INSTALLÉ"

print("=" * 60)
print("VÉRIFICATION DE L'ENVIRONNEMENT DE DÉVELOPPEMENT")
print("=" * 60)

checks = [
    ("Système", platform.system() + " " + platform.release()),
    ("Python", check_command("python3.10")),
    ("GCC", check_command("gcc")),
    ("G++", check_command("g++")),
    ("CMake", check_command("cmake")),
    ("Node.js", check_command("node")),
    ("npm", check_command("npm")),
    ("Docker", check_command("docker")),
    ("Git", check_command("git")),
]

for name, version in checks:
    status = "✅" if "NON" not in version else "❌"
    print(f"{status} {name:<15} {version}")

print("=" * 60)
16. DATASETS POUR DÉMARRER
Téléchargez des données de test gratuites :

bash
# Créer le dossier pour les données
mkdir -p ~/Projects/med-volume-viewer/data/samples

# Dataset CT Head de démonstration
wget -P ~/Projects/med-volume-viewer/data/samples \
  https://github.com/rordenlab/dcm2niix/raw/master/testing/data/Philips_MPRAGE/

# Dataset du Visible Human Project
wget -P ~/Projects/med-volume-viewer/data/samples \
  https://www.nlm.nih.gov/research/visible/visible_human.html
17. CONFIGURATION POST-INSTALLATION
bash
# Configuration Git
git config --global user.name "Votre Nom"
git config --global user.email "votre@email.com"
git config --global core.editor "code --wait"

# Augmentation des limites système pour gros fichiers
echo "fs.file-max=1000000" | sudo tee -a /etc/sysctl.conf
echo "vm.max_map_count=262144" | sudo tee -a /etc/sysctl.conf
sudo sysctl -p

# Configuration swap pour gros traitements
sudo fallocate -l 8G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
RÉSUMÉ DES ÉTAPES D'INSTALLATION
Installez WSL2 si sous Windows

Exécutez le script scripts/setup.sh

Vérifiez avec python scripts/check_env.py

Clonez/initialisez le projet

Installez les dépendances Python et Node

Téléchargez des datasets de test

TEMPS ESTIMÉ D'INSTALLATION
Temps total : 45-60 minutes

Connexion internet : 5+ Go de téléchargement

Espace disque : 15-20 Go minimum

DÉPANNAGE
Problèmes courants :

bash
# Permission Docker
sudo chmod 666 /var/run/docker.sock

# Python venv
python3.10 -m venv --clear ~/venv/med-viewer

# Node modules corrompus
rm -rf node_modules package-lock.json
npm cache clean --force
npm install
📌 NOTE IMPORTANTE : Cette installation est complète et professionnelle. Prenez le temps de bien tout installer correctement. Un environnement bien configuré est la base d'un projet réussi.

Prochaine étape : Après installation, commencer par la Phase 1, Jour 1 du plan détaillé !

