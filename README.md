# Atelier TSFMs CSC DS&IA

Atelier d'introduction aux *Time Series Foundation Models* (TSFM) : prévision et imputation de séries temporelles avec **TS-ICL**, **Chronos-2** et **TiRex-2**.

```
tutorial-TSFMs/
├── checkpoints/          # checkpoints des modèles (non présents sur le git)
├── data/
│   ├── eol_hdf_2021.pt
│   └── vic_electricity.csv
├── notebooks/
│   ├── get_started_forecasting.ipynb
│   └── get_started_imputation.ipynb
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

Remplacer le dossier `checkpoints/` du dépôt par le dossier `checkpoints/` qui vous a été envoyé (contenu de `checkpoints.zip`). Il doit contenir :

```
checkpoints/
├── TS-ICL/
├── TiRex-2/
└── chronos-2/
```

Chaque dossier doit contenir tous les fichiers du modèle (par exemple `chronos-2/` : `config.json` **et** `model.safetensors`).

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

Adapté du [workshop Enedis TSFM](https://github.com/EtienneLnr/workshop-enedis-tsfm) d'Etienne ([@EtienneLnr](https://github.com/EtienneLnr)).
