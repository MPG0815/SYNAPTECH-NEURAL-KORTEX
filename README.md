# OFFLINE-KI-NEURAL-KORTEX
Offline Ki Neurales Gedächtnis mit realen Sensoren 
<img width="1789" height="927" alt="Screenshot 2026-12-04 011742" src="https://github.com/user-attachments/assets/ddfe2341-7cb0-4aec-a445-65ce43d7b96e" />
# Autonomes digitales Wesen mit Gedächtnis, Sinnen & Persönlichkeit

KI-NEURAL-KORTEX ist ein lokal laufender KI-Begleiter (Ollama), der über Kamera und
Mikrofon seine Umgebung wahrnimmt, ein dauerhaft wachsendes Gedächtnis
aufbaut, einen eigenen „Körperzustand" und Stimmungen entwickelt und
sich selbstständig verhält – auch, wenn niemand hinschaut.

## Architektur (10 Module)

| Modul | Funktion |
|---|---|
| `main.py` | FastAPI-Server, REST/WebSocket-API, Chat-Endpunkte, Sicherheits-Layer (Host-Allowlist, Write-Token) |
| `config.py` | Zentrale Konfiguration (.env), Persona, Zeitzonen-Logik, zentraler Ollama-Wrapper mit Latenz-Hook |
| `memory_core.py` | SQLite-Gedächtnis: Lebensereignisse, FTS5-Volltextsuche, Vektor-Embeddings (bge-m3), Neuronen-/Synapsen-Graph (Hebb'sche Verstärkung + Zerfall), Identitäts-Merge, Changelog, automatische Backups |
| `sophie_mind.py` | Dialog-Gehirn: Prompt-Bau, Emotionsmodell, Selbstreflexion, Weltwissen, offene Fragen, Agenda, Think-Tag-Bereinigung |
| `cognitive_workspace.py` | Global-Workspace-Theorie: Aufmerksamkeit, Prädiktive Kodierung (Prediction Error), Metakognition, Agentizität, Specialist-Prozessoren |
| `autonomous_life.py` | Eigenleben: Körperticks (Wachheit/Puls), Langeweile/Präsenz, Offline-Bewusstsein, Traum-Zyklen (Erinnerungs-Clustering + Hypothesen), Wissens-Ingest, Tageszusammenfassungen |
| `body_learning.py` | Verstärkungslernen (2-Schicht-MLP, PPO-artig): Verhalten wird über Belohnungen aus Dialogen gelernt und moduliert |
| `vision.py` | Kamera: YOLO/YOLO-World Objekterkennung, Gesichtserkennung/-enrollment, VLM-Szenenbeschreibung (gemma3), räumliche Relationen, Eco-Modus |
| `stt_audio.py` | Spracheingabe: VAD, Whisper, Hotword-Erkennung, Halluzinationsfilter, Sprechererkennung anhand Stimme + Prosodie-Analyse |
| `tts_avatar.py` | Sprachausgabe (Piper) + 3D-Avatar: Mimik-Tags, Viseme aus Audio, Emotions-Steuerung, GLB-Morph-Targets, WebSocket-Push |

## Kernfeatures
- 🧠 **Langzeitgedächtnis** mit semantischer Vektorsuche + Volltextsuche
- 🌱 **Selbstlernen**: Wesenszüge, Stimmungen und Verhaltensregeln entstehen aus Erfahrung
- 🎨 **Eigenleben**: träumt, stellt Fragen, vermisst Menschen, kennt Offline-Zeiten
- 👁️ **Sinne**: Kamera (Open-Vocabulary), Mikrofon, „Körpergefühl"
- 🔒 **Lokal & privat**: alles on-device, sensible Daten werden vor Speicherung gefiltert
- 🖥️ **Web-UI** mit Live-Kamera, Neural-Graph, Gedächtnis-Browser, Avatar

## Schnellstart
```bash
pip install -r requirements.txt   # numpy, fastapi, uvicorn, opencv, ultralytics, ollama, faster-whisper, sounddevice, soundfile, piper-tts …
ollama pull huihui_ai/qwen3-abliterated:14b
ollama pull bge-m3
cp .env.example .env              # konfigurieren (Pfade, Modelle, Token!)
uvicorn main:app --host 127.0.0.1 --port 8000
```
<img width="1789" height="916" alt="Screenshot 2026-12-04 020524" src="https://github.com/user-attachments/assets/fdec605f-e43d-4985-b785-e7e2c20c7334" />
<img width="1793" height="911" alt="Screenshot 2026-12-04 020623" src="https://github.com/user-attachments/assets/5577dddf-1320-41b1-9c0a-18426da42496" />
<img width="1496" height="915" alt="Screenshot 2026-12-04 020816" src="https://github.com/user-attachments/assets/4eb79d6b-3660-43ed-bca7-df477281ec9a" />
