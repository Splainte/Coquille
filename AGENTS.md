# Coquille — guide de travail

Guide pour toute IA qui travaille sur le projet (Claude, Codex, Gemini…). Le mainteneur n'est pas
développeur : lui répondre en français, simplement, sans jargon.

Extension Adobe Premiere Pro de sous-titrage : transcription de la séquence, correction du jargon,
découpage en lignes équilibrées, insertion en piste de sous-titres. Utilisation et schéma d'ensemble :
[README.md](README.md).

## État (2026-12-26)
v0.5.0 publiée le 14/10/2026 : installeurs Windows et macOS Apple Silicon, mise à jour depuis le panneau.
Chaîne complète validée sur Premiere 26.5 (Windows).

## Architecture
Deux morceaux qui se parlent en HTTP local, sur `127.0.0.1:8765`.
- `cep-panel/` : panneau **CEP**. `js/main.js` pilote tout et démarre le moteur ; `jsx/coquille.jsx` rend
  l'audio et insère la piste ([détails](cep-panel/README.md)).
- `backend/coquille/` : moteur Python (FastAPI).
  - `app.py` : API. `pipeline.py` : enchaînement des étapes. `serve.py` : lanceur utilisé par le panneau.
  - `transcribe.py` (faster-whisper ou Voxtral), `forced_align.py` (recalage MMS, facultatif).
  - `glossary.py` (corrections d'office), `correct.py` (suggestions IA par OpenRouter).
  - `segment.py` (découpage), `srt.py` (export), `config.py` (réglages), `llm_key.py` (clé).
- `backend/glossary/` et `backend/presets/` : vocabulaire et règles de découpage par média.
- `installer/` : installeurs, fabriqués par GitHub Actions.
- `uxp-panel/` : ébauche **archivée**, ne pas la développer. UXP ne sait pas créer une piste de sous-titres.

## Commandes
```bash
cd backend && python3 -m unittest discover -s tests   # tests, sans carte graphique ni réseau
bash setup-mac.sh && bash run-backend.sh              # développement macOS
```
Windows : `setup-windows.bat`, puis `run-backend.bat`. Débogage du panneau : <http://localhost:8088>.
Les variables sont décrites dans `backend/.env.example` ; le vrai `.env` n'est jamais versionné.

## Publier une version
1. Changer le numéro aux deux endroits de `cep-panel/CSXS/manifest.xml` et dans `backend/coquille/app.py`,
   puis PR vers `main`.
2. Après fusion, **publier une release GitHub** `vX.Y.Z` : cela déclenche `installer.yml`, qui refuse un
   numéro différent du manifest, teste, compile et joint les installeurs. Un tag seul ne déclenche rien.
3. Attendre que les installeurs soient joints avant d'annoncer la version.

Toute PR qui touche `backend/`, `cep-panel/` ou `installer/` lance aussi ces builds.

## Principes à respecter
- **Ne jamais décaler le timing** en corrigeant : le LLM remplace une plage de mots, qui garde ses bornes.
- **Rien de l'IA n'est appliqué sans accord** : ses corrections sont des suggestions à cocher. Seul le
  glossaire s'applique d'office.
- La justesse prime sur la quantité de suggestions. Le modèle et l'effort de réflexion par défaut viennent
  d'un banc d'essai, résumé dans `config.py` : ne pas les changer sans nouvelle mesure.
- Tout doit marcher sans clé (glossaire seul), sans carte graphique et sans les modules d'alignement.

## Pièges connus
- `av` doit rester sous la version 16 : au-delà, faster-whisper ne décode plus l'audio.
- `torch` et `torchaudio` doivent être de la même version (2.11).
- Whisper avale les pauses : sans recalage, un sous-titre apparaît environ 0,4 s trop tôt après un silence.
- Windows ne trouve pas seul les DLL CUDA installées par pip : voir `_ensure_cuda_dll_path`.
- Typographie française : espace insécable avant `? ! ; :` et dans les guillemets (`segment.py`).
- Premiere ne permet ni d'appliquer un style de sous-titres par script, ni de modifier le texte d'une piste
  posée : la relecture se fait donc avant l'insertion.

## Règles de travail
- Une branche par sujet, PR vers `main`, jamais de commit direct. Fusion seulement sur accord du mainteneur.
- Dépôt **public** : aucun secret, donnée personnelle ni information interne dans le code, les commits ou les PR.
