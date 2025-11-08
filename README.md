# ML Audio Processing — project notes

This repository contains a small Jupyter notebook and example audio processing code used to:

- load audio files from the project directory
- trim silence
- generate noisy variants
- compute and save mel-spectrograms
- extract speech-related features (MFCCs, chroma, spectral contrast, etc.)

Files and folders
-----------------

- `process_audio_samples.ipynb` — main notebook that runs the processing pipeline and visualization.
- `processed_audio/` — output folder created by the notebook.
	- `noisy_audio/` — generated noisy audio files are saved here.
	- `spectrograms/` — spectrogram PNGs saved here.

How the notebook loads samples
-----------------------------

The notebook is designed to work locally (not Colab). It reads audio files from the project directory. By default the notebook sets:

```
AUDIO_FOLDER = '/Users/patrickniyo/Documents/audio-man/'
```

If you open `process_audio_samples.ipynb` and prefer to use a relative path, change `AUDIO_FOLDER` to the project root or a relative subfolder. Example (recommended for portability):

```python
import os
PROJECT_ROOT = os.path.abspath('.')  # run the notebook from the project root
AUDIO_FOLDER = PROJECT_ROOT
```

Notes about Colab
-----------------

This project previously used Google Colab drive mounting (e.g. `from google.colab import drive` and `drive.mount(...)`). The current notebook does not use Colab mounting and works with local files inside this repository. If you originally had code that mounted Google Drive, you can now copy the audio files into the project folder and run the notebook locally.

Dependencies
------------

You can install the minimal Python packages required (Python 3.8+ recommended):

```bash
pip install librosa soundfile matplotlib numpy
```

If you prefer a requirements file, create `requirements.txt` with the above packages.

Quick start — run the notebook locally
-------------------------------------

1. Open a terminal and change to the project folder:

```bash
cd /Users/patrickniyo/Documents/audio-man
```

2. (Optional) Create a virtual environment and install dependencies.

3. Start Jupyter Notebook or Jupyter Lab and open `process_audio_samples.ipynb`:

```bash
jupyter lab
# or
jupyter notebook
```

4. Place your audio files in the project root (or update `AUDIO_FOLDER` in the first notebook cell). Supported extensions: `.wav`, `.mp3`, `.flac`, `.ogg`.

5. Run cells from top to bottom. The notebook will create `processed_audio/noisy_audio` and `processed_audio/spectrograms` and will print progress in output cells.

What I changed for you
----------------------

- Verified the notebook uses local project paths for audio and does not require `google.colab`.
- Added this README with instructions on where to place audio, dependencies, and how to run the notebook locally.

If you want, I can also make the notebook use a relative project-root path automatically (so it will work regardless of the absolute path) — tell me and I will update the notebook accordingly.

Happy processing — place your audio files in the project root and run `process_audio_samples.ipynb`.
