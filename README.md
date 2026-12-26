<div align="center">

# 🎓 School Artificial Intelligence (I.A.E)

ESCOLHA O IDIOMA ---- CHOOSE LANGUAGUE      
[🇧🇷 Português](https://github.com/Daniel-Merquiades/Inteligencia_Artificial_Escolar) -- [🇺🇸 English](https://github.com/Daniel-Merquiades/IAE_Readme.us)


**Voice assistant that automates basic tasks of the school routine**

![Python](https://img.shields.io/badge/Python-3.14-3776AB?style=for-the-badge&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES2017+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css&logoColor=white)
![C++](https://img.shields.io/badge/C++-Arduino-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)

![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.9.0-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-Uno_R3-00878F?style=flat-square&logo=arduino&logoColor=white)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

🏆 Best project in the school at the 2026 Science Fair

</div>

---

##  Table of contents

- [About the project](#-about-the-project)
- [Technical documentation](#project-technical-documentation)
- [Technologies](#technologies)
- [Installation](#installation)
- [How to use](#how-to-use)
- [Project structure](#project-structure)
- [Limitations](#-known-limitations)
- [License](#license)

## 📖 About the project

**I.A.E** is an artificial intelligence that understands voice commands in Portuguese and performs school tasks: it controls lights, plays the Brazilian National Anthem, tells the menu and the day’s classes, looks up students and takes attendance.

The project includes **Sala Além do Futuro** (“Room Beyond the Future”), a recreation of the government website *Sala do Futuro*, which displays the data from the database used by the AI.

> [!NOTE]
> Sala Além do Futuro is an **educational demonstration**. It has no affiliation or integration with the official Sala do Futuro system.


## Project technical documentation

[Open the PDF document](https://github.com/Daniel-Merquiades/IAE_Readme.us/blob/main/Technical_Documentation_IAE_EN.pdf)


##  Features

The voice commands are spoken in Portuguese.

| Feature | Example command |
|---|---|
| 💡 Turn lights on and off | "Liga a sala 1" (turn on room 1) |
| 🚪 Open and close gate and door (indicated by LEDs) | "Abre o portão" (open the gate) |
| 🎵 Play the National Anthem (the `2` key stops it) | "Toca o hino" (play the anthem) |
| 🍽️ Tell the menu | "Cardápio de hoje" (today’s menu) |
| 📚 Tell the day’s classes | "Aulas de hoje" (today’s classes) |
| 📋 Take attendance | "Faz a chamada" (take attendance) |
| 🔎 Look up a student | "Consulta o aluno" (look up the student) |

The AI also has **active learning**: in terminal mode, when it does not understand a command with enough confidence, it asks for a correction and retrains the model.

**On the website:** home page, attendance by class, class timetable, menu, student report and a button to turn the AI on or off.

##  Technologies

| Technology | Use in the project |
|---|---|
| **Python** | AI core, database and server |
| **scikit-learn** | Intent classification (TF-IDF + SVC) |
| **SpeechRecognition + sounddevice** | Voice capture and recognition |
| **gTTS + playsound** | Spoken answers |
| **miniaudio + keyboard** | Playing and stopping the anthem |
| **SQLite** | Student records and attendance log |
| **Flask + Flask-CORS** | API that connects the website to the database and the AI |
| **HTML, CSS and JavaScript** | Sala Além do Futuro interface |
| **C++ (Arduino) + pyserial** | Control of the scale model’s LEDs |

##  Installation

### Prerequisites

- Windows
- [Python 3.14](https://www.python.org/downloads/) (check **Add Python to PATH** when installing)
- [Git](https://git-scm.com/downloads)
- Microphone, speaker and internet connection
- *Optional:* Arduino Uno and [Arduino IDE](https://www.arduino.cc/en/software)

### 1. Clone the repository

```bash
git clone https://github.com/Daniel-Merquiades/Inteligencia_Artificial_Escolar.git
cd Inteligencia_Artificial_Escolar/Project_school
```

### 2. Create a virtual environment (recommended)

```bash
python -m venv .venv
.venv\Scripts\activate
```

In PowerShell, if activation is blocked, use Command Prompt (cmd).

### 3. Install the libraries

```bash
python -m pip install SpeechRecognition sounddevice numpy gTTS playsound==1.2.2 scikit-learn==1.9.0 pyserial miniaudio keyboard flask flask-cors
```

### 4. Set up the Arduino (optional)

1. Open `arduino/escola.ino` in the Arduino IDE.
2. Select the **Arduino Uno** board and the correct port.
3. Click **Upload**.
4. Close the Serial Monitor before starting the AI.

Compatible boards may require the **CH340** driver. Without an Arduino, the system runs in **simulation mode** and shows the commands in the terminal.

| Pin | Location |
|:---:|---|
| 2 | Room 1 |
| 3 | Room 2 |
| 4 | Coordination office |
| 5 | Sports court |
| 6 | Courtyard |
| 7 | Main gate |
| 8 | Coordination office door |

##  How to use

Run the commands inside the `Project_school` folder, with the virtual environment activated.

### Option 1: from the terminal

```bash
python main.py
```

Wait for the **Escutando...** (Listening) message and say the command. To quit, say "encerrar" or press `Ctrl+C`.

### Option 2: from the website

**1.** Start the server, which gives access to the database:

```bash
python site/site.py
```

**2.** Open a **second terminal** in the `Project_school` folder and serve the website:

```bash
python -m http.server 8000 --bind 127.0.0.1 --directory site
```

**3.** Open in the browser: <http://localhost:8000/saladofuturo.html>

**4.** Click the **IA** (AI) button, in the top right corner, to turn on the assistant.

> [!TIP]
> Port `5000` belongs to the API (Flask server) and port `8000` to the website. Keep both terminals open.

### Database

The database is in `dados/escola.db`. **Only if it does not exist**, create the test data:

```bash
python dados/popular_banco.py
```

Running this script again duplicates the students.

##  Project structure

```text
Project_school/
├── main.py                # AI entry point
├── ia/
│   ├── Cerebro.py         # Voice, intents and actions
│   ├── treinamento.py     # Examples and model training
│   ├── aprendizado.py     # Active learning
│   └── HIno_Nacional/     # Anthem audio
├── dados/
│   ├── banco.py           # SQLite access
│   ├── popular_banco.py   # Test data
│   ├── horario.py         # Class timetable
│   └── cardapio.py        # Weekly menu
├── dispositivos/
│   └── controles.py       # Communication with the Arduino
├── arduino/
│   └── escola.ino         # LED code
└── site/
    ├── site.py            # Flask server
    └── saladofuturo.html  # Web interface
```

## ⚠ Known limitations

- Speech recognition and synthesis depend on the internet.
- The lights are controlled only by voice, not from the website.
- The anthem button on the website is visual only.
- Active learning works only in terminal mode.
- The class timetable and students are sample data.
- The website has no authentication. **Do not use it with real student data.**

##  License

This project is under the **MIT** license. See the [LICENSE](LICENSE) file for more details.
