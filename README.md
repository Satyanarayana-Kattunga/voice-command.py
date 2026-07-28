# Python Voice Assistant

A lightweight, offline-friendly voice command assistant for Windows, built with `speech_recognition` and `pyttsx3`. It listens for spoken commands through your microphone and responds by opening websites, launching desktop applications, or speaking back to you.

## Features

- **Voice input** — captures and transcribes speech using Google's speech recognition API
- **Voice output** — speaks responses aloud using Windows SAPI5 text-to-speech
- **Website launcher** — opens YouTube, Google, Gmail, and ChatGPT in your default browser
- **App launcher** — opens Notepad, Calculator, Paint, and Command Prompt
- **Ambient noise calibration** — automatically adjusts to background noise before listening
- **Graceful error handling** — handles unrecognized speech and connectivity issues without crashing
- **Exit commands** — stop the assistant anytime by saying "stop", "exit", or "bye"

## Requirements

- **OS:** Windows (uses `sapi5` for text-to-speech and Windows executables like `notepad.exe`, `calc.exe`, `mspaint.exe`, `cmd.exe`)
- **Python:** 3.8 or later
- **Microphone:** a working input device
- **Internet connection:** required for Google Speech Recognition

### Python Dependencies

```
speechrecognition
pyttsx3
pyaudio
```

## Installation

1. **Clone or download this project**

   ```bash
   git clone <your-repo-url>
   cd <project-folder>
   ```

2. **Create a virtual environment (recommended)**

   ```bash
   python -m venv venv
   venv\Scripts\activate
   ```

3. **Install dependencies**

   ```bash
   pip install speechrecognition pyttsx3 pyaudio
   ```

   > **Note:** If `pyaudio` fails to install via pip on Windows, install it using a precompiled wheel from [PyPI](https://pypi.org/project/PyAudio/) or run:
   > ```bash
   > pip install pipwin
   > pipwin install pyaudio
   > ```

## Usage

Run the script from your terminal:

```bash
python voice_assistant.py
```

The assistant will greet you and start listening. Speak a command clearly into your microphone after seeing `Listening...` in the console.

### Example Interaction

```
Bot: Hello. I am ready. Say a command.

Listening...
You: open youtube
Bot: Opening YouTube

Listening...
You: open notepad
Bot: Opening Notepad

Listening...
You: bye
Bot: Goodbye. See you again.
```

## Supported Commands

| Command                          | Action                          |
|-----------------------------------|----------------------------------|
| "open youtube"                    | Opens YouTube in your browser   |
| "open google"                     | Opens Google in your browser    |
| "open gmail"                      | Opens Gmail in your browser     |
| "open chatgpt" / "open chat g p t"| Opens ChatGPT in your browser   |
| "open notepad"                    | Launches Notepad                |
| "open calculator"                 | Launches Calculator              |
| "open paint"                      | Launches Paint                  |
| "open command prompt" / "open c m d" | Launches Command Prompt      |
| "who are you"                     | Assistant introduces itself     |
| "stop" / "exit" / "bye"           | Ends the program                |

Any other recognized speech will prompt a fallback response letting you know the command isn't supported yet.

## Project Structure

```
.
├── voice_assistant.py   # Main script
└── README.md            # Project documentation
```

## How It Works

1. `listen_command()` captures audio from the default microphone, calibrates for ambient noise, and sends the recording to Google's speech recognition service for transcription.
2. `open_app_or_website()` matches the transcribed text against a set of known phrases and triggers the corresponding action.
3. `speak()` uses `pyttsx3` with the Windows SAPI5 voice engine to provide spoken feedback for every action.
4. The `main()` loop keeps listening for new commands until an exit phrase is spoken.

## Troubleshooting

- **"Speech service is not available right now"** — check your internet connection; Google Speech Recognition requires network access.
- **No sound from responses** — confirm your system's default audio output device is working and that `sapi5` voices are installed (they are by default on Windows).
- **Microphone not detected** — verify microphone permissions are enabled for Python/your terminal in Windows privacy settings.
- **`pyaudio` installation errors** — see the note in the Installation section above.

## Limitations

- Currently supports Windows only, due to `sapi5` and `.exe` app launches.
- Requires an active internet connection for speech recognition (no offline model included).
- Command matching is based on exact substring matches, so phrasing must closely match the supported commands list.

## Future Improvements

- Add offline speech recognition (e.g., Vosk or Whisper) for use without internet access
- Cross-platform support (macOS/Linux) for TTS and app launching
- Wake-word detection (e.g., "Hey Assistant") instead of continuous listening
- Configurable command list via a JSON or YAML file
- Add more apps, websites, and system commands (volume control, screenshots, etc.)

## License

This project is open source and available under the [MIT License](LICENSE).

## Contributing

Contributions, issues, and feature requests are welcome. Feel free to fork the repository and submit a pull request.
