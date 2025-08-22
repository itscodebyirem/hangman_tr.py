# hangman_tr.py
Python ile yazılmış basit terminal oyunu. Türkçe karakter desteği vardır.
import random

HANGMAN_PICS = [
    """
     +---+
     |   |
         |
         |
         |
         |
    =========
    """,
    """
     +---+
     |   |
     O   |
         |
         |
         |
    =========
    """,
    """
     +---+
     |   |
     O   |
     |   |
         |
         |
    =========
    """,
    """
     +---+
     |   |
     O   |
    /|   |
         |
         |
    =========
    """,
    """
     +---+
     |   |
     O   |
    /|\\  |
         |
         |
    =========
    """,
    """
     +---+
     |   |
     O   |
    /|\\  |
    /    |
         |
    =========
    """,
    """
     +---+
     |   |
     O   |
    /|\\  |
    / \\  |
         |
    =========
    """
]

WORDS = ["python", "bilgisayar", "yazılım", "oyun", "veritabanı", "algoritma"]

def get_random_word():
    return random.choice(WORDS)

def play():
    word = get_random_word()
    guessed = []
    wrong = 0
    max_wrong = len(HANGMAN_PICS) - 1

    print("Adam Asmaca Oyununa Hoşgeldin!\n")

    while wrong < max_wrong:
        print(HANGMAN_PICS[wrong])
        display = [letter if letter in guessed else "_" for letter in word]
        print("Kelime:", " ".join(display))

        if "_" not in display:
            print("\nTebrikler! Kelimeyi bildin:", word)
            break

        guess = input("Harf gir: ").lower()
        if guess in guessed:
            print("Bu harfi zaten denedin.")
        elif guess in word:
            guessed.append(guess)
            print("Doğru!")
        else:
            wrong += 1
            print("Yanlış!")

    else:
        print(HANGMAN_PICS[wrong])
        print("\nKaybettin! Kelime:", word)

if _name_ == "_main_":
    play()
