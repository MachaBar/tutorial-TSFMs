# Atelier TSFMs CSC DS&IA

Atelier d'introduction aux *Time Series Foundation Models* (TSFM) : prévision de séries temporelles avec **TS-ICL**, **Chronos-2** et **TiRex-2**.

```
tutorial-TSFMs/
├── checkpoints/          # checkpoints des modèles (non présents sur le git)
├── data/
│   ├── eol_hdf_2021.pt
│   └── vic_electricity.csv
├── notebooks/
│   ├── get_started_forecasting.ipynb
├── pyproject.toml
├── requirements.txt
└── uv.lock
```

## Installation

### 1. Cloner le dépôt

```bash
git clone https://github.com/MachaBar/tutorial-TSFMs.git
cd tutorial-TSFMs
```

### 2. Ajouter les checkpoints

Les checkpoints des modèles (~1 Go) ne sont pas sur le git : ils sont envoyés à part dans `checkpoints.zip`.

1. Copier `checkpoints.zip` **à la racine du dépôt** (dans le dossier `tutorial-TSFMs/`, à côté de ce README).
2. Le décompresser depuis ce dossier, en écrasant le dossier `checkpoints/` vide du dépôt :

   - Linux / macOS (terminal) :

     ```bash
     unzip -o checkpoints.zip
     ```

   - Windows (PowerShell) :

     ```powershell
     Expand-Archive -Path checkpoints.zip -DestinationPath . -Force
     ```

   Sur macOS, éviter le double-clic sur le zip : il crée un dossier `checkpoints 2` au lieu de remplir `checkpoints/`.

3. Vérifier le résultat :

   ```bash
   ls checkpoints/*
   ```

   On doit obtenir exactement cette arborescence, avec les fichiers des modèles directement dans chaque dossier :

   ```
   checkpoints/
   ├── TS-ICL/
   ├── TiRex-2/
   └── chronos-2/        # config.json + model.safetensors
   ```

   Si les dossiers se retrouvent un niveau trop bas (par exemple `checkpoints/checkpoints/TS-ICL/`), les remonter d'un cran dans `checkpoints/`.

Le zip peut ensuite être supprimé ; de toute façon, il est ignoré par git.

### 3. Installer les dépendances (Python 3.12)

Avec [uv](https://docs.astral.sh/uv/), qui installe aussi Python 3.12 si besoin :

```bash
uv sync
```

Pour installer uv : `curl -LsSf https://astral.sh/uv/install.sh | sh` (Linux / macOS) ou
`powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"` (Windows).

Ou avec pip (Python 3.12 doit déjà être installé) :

```bash
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 4. Lancer les notebooks

```bash
uv run jupyter lab
```

Avec VS Code, sélectionner le noyau `.venv` du dépôt (en haut à droite du notebook) : sinon les imports `tsicl`, `chronos` et `tirex2` échouent.

## Crédits

Adapté du [workshop Enedis TSFM](https://github.com/EtienneLnr/workshop-enedis-tsfm) d'Etienne Le Naour ([@EtienneLnr](https://github.com/EtienneLnr)).
