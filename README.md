import json
import random
from pathlib import Path

FILE = Path("vocabulary.json")

def load_words():
    if FILE.exists():
        try:
            data = json.loads(FILE.read_text(encoding="utf-8"))
            return data if isinstance(data, list) else []
        except (json.JSONDecodeError, OSError):
            print("Could not load vocabulary file.")
    return []

def save_words(words):
    FILE.write_text(
        json.dumps(words, ensure_ascii=False, indent=4),
        encoding="utf-8"
    )

def add_word(words):
    word = input("Enter a word: ").strip()
    meaning = input("Enter its meaning: ").strip()

    if not word or not meaning:
        print("Word and meaning cannot be empty.")
        return

    if any(item["word"].lower() == word.lower() for item in words):
        print("This word already exists.")
        return

    words.append({
        "word": word,
        "meaning": meaning,
        "correct": 0,
        "attempts": 0
    })

    save_words(words)
    print("Word added successfully!")

def view_words(words):
    if not words:
        print("Your vocabulary list is empty.")
        return

    print("\n--- Your Vocabulary ---")

    for index, item in enumerate(words, start=1):
        print(f"{index}. {item['word']} - {item['meaning']}")
        print(
            f"   Correct: {item['correct']} | "
            f"Attempts: {item['attempts']}"
        )

def search_word(words):
    keyword = input("Search for a word: ").strip().lower()

    results = [
        item for item in words
        if keyword in item["word"].lower()
        or keyword in item["meaning"].lower()
    ]

    if not results:
        print("No matching words found.")
        return

    for item in results:
        print(f"{item['word']} = {item['meaning']}")

def delete_word(words):
    view_words(words)

    if not words:
        return

    try:
        number = int(input("Enter word number to delete: "))

        if 1 <= number <= len(words):
            removed = words.pop(number - 1)
            save_words(words)
            print(f"Deleted: {removed['word']}")
        else:
            print("Invalid number.")

    except ValueError:
        print("Please enter a valid number.")

def take_quiz(words):
    if not words:
        print("Add some words before starting a quiz.")
        return

    questions = words.copy()
    random.shuffle(questions)

    score = 0
    print("\n--- Vocabulary Quiz ---")

    for index, item in enumerate(questions, start=1):
        print(f"\nQuestion {index}: What does '{item['word']}' mean?")
        answer = input("Your answer: ").strip()

        item["attempts"] += 1

        if answer.lower() == item["meaning"].lower():
            print("Correct!")
            item["correct"] += 1
            score += 1
        else:
            print(f"Incorrect. Answer: {item['meaning']}")

    save_words(words)

    print("\n--- Quiz Results ---")
    print(f"Your score: {score}/{len(questions)}")
    print(f"Accuracy: {score / len(questions) * 100:.1f}%")

def show_progress(words):
    total = len(words)
    attempts = sum(item["attempts"] for item in words)
    correct = sum(item["correct"] for item in words)

    print("\n--- Learning Progress ---")
    print(f"Total vocabulary words: {total}")
    print(f"Total quiz attempts: {attempts}")
    print(f"Correct answers: {correct}")

    if attempts:
        accuracy = correct / attempts * 100
        print(f"Overall accuracy: {accuracy:.1f}%")
    else:
        print("No quiz attempts yet.")

def main():
    words = load_words()

    while True:
        print("\n=== Vocabulary Builder ===")
        print("1. Add a word")
        print("2. View vocabulary")
        print("3. Search words")
        print("4. Take a quiz")
        print("5. Delete a word")
        print("6. View learning progress")
        print("7. Exit")

        choice = input("Choose an option: ").strip()

        if choice == "1":
            add_word(words)
        elif choice == "2":
            view_words(words)
        elif choice == "3":
            search_word(words)
        elif choice == "4":
            take_quiz(words)
        elif choice == "5":
            delete_word(words)
        elif choice == "6":
            show_progress(words)
        elif choice == "7":
            print("Goodbye! Keep learning.")
            break
        else:
            print("Invalid choice. Try again.")

if __name__ == "__main__":
    main()
