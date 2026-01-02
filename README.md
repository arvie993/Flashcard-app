# Flashcard App

A French-English flashcard learning application built with Python's tkinter library.

## Features

- **Interactive Flashcards**: Displays French words that flip to show English translations after 3 seconds
- **Progress Tracking**: Marks words as "known" and saves your learning progress
- **Smart Learning**: Only shows words you haven't mastered yet
- **Clean UI**: Beautiful card-based interface with intuitive buttons

## How It Works

1. A French word appears on a white card
2. After 3 seconds, the card flips to show the English translation on a green background
3. Click ✅ if you knew the word - it will be removed from future sessions
4. Click ❌ to see the word again in a future session
5. Your progress is automatically saved to `data/words_to_learn.csv`

## Requirements

- Python 3.x
- pandas library

Install dependencies:
```bash
pip install pandas
```

## Usage

Run the application:
```bash
python main.py
```

## Project Structure

```
flashcard-app/
├── main.py                    # Main application file
├── data/
│   ├── french_words.csv       # Original word list
│   └── words_to_learn.csv     # Your progress (auto-generated)
└── images/
    ├── card_front.png         # Front card background
    ├── card_back.png          # Back card background
    ├── right.png              # ✅ button image
    └── wrong.png              # ❌ button image
```

## Learning Progress

The app creates a `words_to_learn.csv` file that tracks which words you still need to practice. If you want to reset your progress, simply delete this file and the app will start fresh with all words from `french_words.csv`.

## License

This project is open source and available for educational purposes.
