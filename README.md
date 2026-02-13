# Flashy — French Flashcard App (Tkinter)

A simple Python Tkinter flashcard app for learning French vocabulary. It shows a French word, automatically flips to the English translation after a short timer, and saves your progress by keeping a list of words you still need to learn.

## Features

Random French word flashcards
Auto-flip to English after 3 seconds
“Right” button removes known words from the learning list
Progress saved to data/words_to_learn.csv so you keep improving over time
Uses pandas for CSV reading/writing

## Tech Used

- Python
- Tkinter (GUI)
- pandas (CSV handling)

## Project Structure

Make sure your files are arranged like this:
```
project-folder/
│── main.py
│
├── data/
│   ├── french_words.csv
│   └── words_to_learn.csv   (auto-created after you mark words as known)
│
└── images/
    ├── card_front.png
    ├── card_back.png
    ├── right.png
    └── wrong.png
```

## Installation

Install the dependency:
```
pip install pandas
```

Tkinter usually comes pre-installed with Python.

How to Run:
```
python main.py
```

## How It Works

On startup, the app tries to load:
```
data/words_to_learn.csv
```

If it doesn’t exist yet, it loads the original dataset:
```
data/french_words.csv
```

The app displays a French word and flips to the English translation after 3 seconds.

Buttons:

❌ Wrong → skips and shows a new card

✅ Right → removes the current word from the learning list and saves progress to words_to_learn.csv