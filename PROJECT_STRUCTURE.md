# Project Structure
## Text-Queried, Time-Selective Audio Separation via CLAP-Conditioned Spectrogram Diffusion

## Cleaned and Simplified Directory Structure

```
CP_new/
├── docs/                          # 📚 Documentation
│   ├── IMPLEMENTATION_SUMMARY.md  # Implementation details
│   └── UPLOAD_AI_FEATURE.md       # AI feature documentation
│
├── src/                           # 🐍 Python source code
│   ├── __init__.py                # Package initialization
│   │
│   ├── model.py                   # ⭐ UNet architecture with CLAP conditioning
│   ├── train.py                   # ⭐ Training pipeline
│   ├── dataset.py                 # ⭐ ESC-50 data loader
│   │
│   ├── inference.py               # 🎯 CLI inference script
│   ├── unet_sep.py                # 🎯 UNet separation wrapper for API
│   ├── nmf_sep.py                 # 🎯 NMF baseline separation
│   │
│   ├── audio_utils.py             # 🔧 Audio processing utilities
│   ├── clap_embed.py              # 🔧 CLAP embeddings interface
│   ├── speech_enhancement.py      # 🔧 Post-processing enhancement
│   │
│   ├── audio_analyzer.py          # 🤖 Gemini AI audio analysis
│   ├── server.py                  # 🌐 FastAPI web server
│   │
│   ├── config.py                  # ⚙️ Configuration settings
│   ├── test_setup.py              # ✅ Installation verification
│   └── test_system.py             # ✅ Component integration test
│
├── static/                        # 🎨 Web interface files
│   ├── index.html                 # Web UI
│   ├── app.js                     # Frontend JavaScript
│   └── styles.css                 # Styling
│
├── checkpoints/                   # 💾 Trained model checkpoints
│   ├── text_conditioned_unet_best.pth
│   ├── text_conditioned_unet_final.pth
│   └── text_conditioned_unet_history.json
│
├── outputs/                       # 📁 Generated outputs (gitignored)
│   ├── audio/                     # Separated audio files
│   ├── img/                       # Spectrogram visualizations
│   └── uploads/                   # Uploaded audio files
│
├── .gitignore                     # Git ignore rules
├── README.md                      # Main project README
├── requirements.txt               # Python dependencies
├── quick_train.bat                # Quick training script
└── PROJECT_STRUCTURE.md           # This file

```

## Key Changes Made

### ✅ Removed Duplicates
- **Removed** `src/checkpoints/` (duplicate of root `checkpoints/`)
- **Removed** `src/outputs/` (duplicate of root `outputs/`)
- **Removed** `src/__pycache__/` (Python cache)

### ✅ Organized Documentation
- **Created** `docs/` folder
- **Moved** `IMPLEMENTATION_SUMMARY.md` → `docs/`
- **Moved** `UPLOAD_AI_FEATURE.md` → `docs/`

### ✅ Verified Configuration
- `config.py` correctly uses `PROJECT_ROOT` to reference root-level directories
- `.gitignore` properly excludes generated files and caches

## Directory Purposes

### `src/` - Source Code
All Python modules organized by functionality:
- **Core Model & Training**: `model.py`, `train.py`, `dataset.py`
- **Inference & Separation**: `inference.py`, `unet_sep.py`, `nmf_sep.py`
- **Utilities**: `audio_utils.py`, `clap_embed.py`, `speech_enhancement.py`
- **Web & AI**: `server.py`, `audio_analyzer.py`
- **Configuration & Testing**: `config.py`, `test_setup.py`, `test_system.py`

### `static/` - Web Interface
Frontend files for the web application

### `checkpoints/` - Model Storage
Trained model weights and training history (gitignored)

### `outputs/` - Generated Files
Separated audio, spectrograms, and uploads (gitignored)

### `docs/` - Documentation
Project documentation and implementation details

## Clean Build

To ensure a completely clean environment:

```powershell
# Remove all Python cache files
Get-ChildItem -Recurse -Filter "__pycache__" | Remove-Item -Recurse -Force

# Clear outputs (optional - removes all generated files)
Remove-Item -Recurse -Force outputs\*
```

## Notes

- **No duplicate directories**: Each directory serves a unique purpose
- **Clear separation**: Code, data, outputs, and documentation are separate
- **Git-friendly**: Generated files are properly ignored
- **Easy navigation**: Flat structure in `src/` makes files easy to find
