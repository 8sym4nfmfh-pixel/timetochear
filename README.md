import random

print("Welcome to the Number Guessing Game!")
print("I'm thinking of a number between 1 and 100.")

print("\nPlease select the difficulty level:")
print("1. Easy (10 chances)")
print("2. Medium (5 chances)")
print("3. Hard (3 chances)")

while True:
    choice = input("Enter your choice: ")

    if choice == "1":
        chances = 10
        difficulty = "Easy"
        break
    elif choice == "2":
        chances = 5
        difficulty = "Medium"
        break
    elif choice == "3":
        chances = 3
        difficulty = "Hard"
        break
    else:
        print("Invalid choice! Please enter 1, 2 or 3.")

print(f"\nGreat! You have selected the {difficulty} difficulty level.")
print("Let's start the game!\n")

number = random.randint(1, 100)
attempts = 0

while attempts < chances:
    try:
        guess = int(input("Enter your guess: "))
    except ValueError:
        print("Please enter a valid number!")
        continue

    if not 1 <= guess <= 100:
        print("Please enter a number between 1 and 100.")
        continue

    attempts += 1

    if guess == number:
        print(f"Congratulations! You guessed the correct number in {attempts} attempts.")
        break
    elif guess > number:
        print(f"Incorrect! The number is less than {guess}.")
    else:
        print(f"Incorrect! The number is greater than {guess}.")
else:
    print(f"Game over! The correct number was {number}.")
