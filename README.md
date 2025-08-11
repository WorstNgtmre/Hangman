# **Hangman**

This is a simple implementation of the classic game Hangman in Python, created for learning purposes.

## **How to Play**

The game will randomly select a word from a predefined list. You have a limited number of attempts (12) to guess the word, one letter at a time.

1. **Run the script:** Execute the `hangman.py` file.  
2. **Guess a letter:** The game will prompt you to enter a single letter.  
3. **Receive feedback:**  
   * If your guess is correct, the letter will be revealed in the word.  
   * If your guess is incorrect, you will lose one attempt.  
4. **Win or Lose:**  
   * You win if you successfully guess all the letters in the word before running out of attempts.  
   * You lose if you run out of attempts before guessing the word.

---

## **Files**

* `hangman.py`: The main Python script containing the game logic and a list of words.

---

## **Code Overview**

* `words`: A list of over 1000 English words is provided for the game to choose from.  
* `chosen_word`: A random word is selected from the `words` list.  
* `word_preview`: A list of underscores (`_`) is created to represent the unguessed letters of the `chosen_word`.  
* `attempts`: The number of incorrect guesses allowed is set to 12\.  
* **Game Loop:** The `while` loop continues until the player either wins (the `word_preview` matches the `chosen_word`) or loses (the `attempts` reach 0).  
* **User Input:** The program prompts the user to guess a letter and validates the input to ensure it's a single alphabetical character.  
* **Logic:** The script checks if the guessed letter is in the `chosen_word`. If it is, the `word_preview` is updated. If not, the `attempts` count is decreased.  
* **End Game:** The loop breaks and a win or lose message is displayed when the game is over. The correct word is revealed if the player loses.

