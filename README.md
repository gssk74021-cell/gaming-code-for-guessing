<img width="1353" height="431" alt="image" src="https://github.com/user-attachments/assets/8ccbdaea-0577-4be9-bc1e-534f1a39927c" /># gaming-code-for-guessing
python code
import random

# Generate a random number between 1 and 10
secret_number = random.randint(1, 10)

print("🎮 Welcome to the Guessing Game!")
print("I am thinking of a number between 1 and 10.")

while True:
    guess = int(input("Enter your guess: "))

    if guess < secret_number:
        print("Too low! Try again.")
    elif guess > secret_number:
        print("Too high! Try again.")
    else:
        print("🎉 Congratulations! You guessed the number!")
        break


