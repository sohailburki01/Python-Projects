# Python Projects

Beginner-friendly Python projects for practicing core programming concepts through small, interactive command-line applications.

## Table of contents

- [Projects](#projects)
- [Learning objectives](#learning-objectives)
- [Requirements](#requirements)
- [Getting started](#getting-started)
- [Project structure](#project-structure)
- [Contributing](#contributing)

## Projects

| Project | Description | Learning focus |
| --- | --- | --- |
| [Calculator](Calculator/) | Basic arithmetic, powers, and nth roots. | Functions, dictionaries, loops, input |
| [Guessing-Number](Guessing-Number/) | Guess a random number using easy or hard mode. | Conditionals, loops, randomness |
| [HangMan](HangMan/) | Guess a hidden word within six lives. | Strings, lists, loops |
| [Password-Generator](Password-Generator/) | Generate weak, medium, or strong passwords. | Functions, lists, randomness |
| [Rock-Paper-Scissors](Rock-Paper-Scissors/) | Play a best-of-three game against the computer. | Functions, conditionals, loops |

## Learning objectives

These projects provide practice with Python functions, conditionals, loops, lists, dictionaries, modules, user input, and simple error handling. Each project also has a project-specific README with its rules or features.

## Requirements

- Python 3.8 or newer.
- A terminal or command prompt.
- colorama for Password-Generator: python -m pip install colorama

The other projects use only Python's standard library.

## Getting started

Clone the repository, enter the directory, choose a project, and run its main.py file:

~~~bash
git clone https://github.com/sohailburki01/Python-Projects.git
cd Python-Projects
python Calculator/main.py
~~~

Other entry points are Guessing-Number/main.py, HangMan/main.py, Password-Generator/main.py, and Rock-Paper-Scissors/main.py. Follow the prompts in the terminal.

## Project structure

~~~text
Python-Projects/
├── Calculator/
├── Guessing-Number/
├── HangMan/
├── Password-Generator/
├── Rock-Paper-Scissors/
└── README.md
~~~

Each project is self-contained; its main.py is the runnable entry point and its README.md describes the project.

## Contributing

Small, focused improvements are welcome. Keep changes beginner-friendly, explain the learning value or user benefit, update relevant documentation, run affected programs locally, and link the related issue in your pull request. Avoid unnecessary dependencies.
