# OFFLINE-KI-NEURAL-KORTEX
Offline Ki Neurales Gedächtnis mit realen Sensoren 
Lizenz / Status
Persönliches Forschungs- und Begleitprojekt: emergente Persona, verkörperte Kognition
und langfristiges Gedächtnis auf dem eigenen PC. Erweiterung für humanoiden. 
<img width="1789" height="927" alt="Screenshot 2026-12-04 011742" src="https://github.com/user-attachments/assets/ddfe2341-7cb0-4aec-a445-65ce43d7b96e" />
# Sophie – Autonomous Neural Memory Core

**Sophie** ist ein lokal laufendes, sprach- und kamerafähiges KI-Begleitwesen.
Sie spricht, hört, sieht und führt ein wachsendes Gedächtnis – ohne Cloud-Zwang,
gesteuert über einen modularen FastAPI-Core und ein lokales LLM (Ollama).

## Was Sophie ist

Kein klassischer Chatbot, sondern ein **autonomer Kern** mit:

- **Dialog** – Stimme (STT/TTS) und Text, Hotword und Antwortfenster
- **Wahrnehmung** – Kamera (Gesicht, Erscheinung, Objekte), Raumton/Musik
- **Gedächtnis** – SQLite-Lebensprotokoll, Attribute, Beliefs, FTS-Suche
- **Neuronengraph** – Hebb’sche Synapsen, Traumzyklus, Kortex-Visualisierung
- **Selbstmodell** – Traits, Stilregeln, Changelog mit Gut/Schlecht-Feedback
- **Kognition** – Workspace nach GWT/AST/HOT/PP (Arbeitsraum, Aufmerksamkeit, Vorhersage)
- **Körper-KI** – simulierte Interozeption + kleines Policy-Netz mit echtem Reward-Lernen

## Architektur (Module)

| Modul | Rolle |
|--------|--------|
| `main.py` | FastAPI, WebSocket, API, Lebenszyklus |
| `sophie_mind.py` | Prompt-Bau, Absorb, Neugier, Dialog-Logik |
| `memory_core.py` | SQLite, Neuronen, FTS, Aliase, Traits |
| `stt_audio.py` | Whisper, Stimmen-ID, Ambient-Filter |
| `tts_avatar.py` | Sprache + Avatar-Mimik |
| `vision.py` | YOLO / VLM, Erscheinung, Face-ID |
| `autonomous_life.py` | Traum, Wake, spontane Fragen, Körper-Tick |
| `cognitive_workspace.py` | Globaler Arbeitsraum & Attention |
| `body_learning.py` | Policy-Netz, Reward, Verhaltensmodulation |
| `index.html` | Dashboard, Kortex, Changelog, Innenleben |

## Prinzipien

- **Lokal first** – Daten bleiben auf dem Rechner (`ai_brain_memory.db`)
- **Lernen statt Hardcode** – Stil und Persönlichkeit über Traits, Regeln, Feedback
- **Fakt vor Befinden** – inhaltliche Nachfrage vor generischen Mood-Fragen
- **Identität** – `face_*` / `voice_*` können zu echten Namen gemerged werden
- **Sicherheit** – Bindung an localhost, optionale Write-Tokens für destruktive APIs

## Voraussetzungen (kurz)

- Python 3.12+, CUDA optional (Whisper/Vision)
- [Ollama](https://ollama.com) mit Chat- und Embed-Modell
- Abhängigkeiten siehe `requirements.txt` (u. a. FastAPI, faster-whisper, ultralytics, …)

## Start

```bash
# .env setzen (Modelle, Pfade, BRAIN_API_WRITE_TOKEN, …)
python main.py
# → http://127.0.0.1:8000
```
<img width="1789" height="916" alt="Screenshot 2026-12-04 020524" src="https://github.com/user-attachments/assets/fdec605f-e43d-4985-b785-e7e2c20c7334" />
<img width="1793" height="911" alt="Screenshot 2026-12-04 020623" src="https://github.com/user-attachments/assets/5577dddf-1320-41b1-9c0a-18426da42496" />
<img width="1496" height="915" alt="Screenshot 2026-12-04 020816" src="https://github.com/user-attachments/assets/4eb79d6b-3660-43ed-bca7-df477281ec9a" />
