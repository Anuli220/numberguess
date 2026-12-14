import random

secret = random.randint(1,20)
attempts = 0
# game = True

print("I am thinking of a number between 1 and 20")
while True:
    guess = input("guess the number")
    
    if not guess.isdigit():
        print("invalid input")
        continue

    guess = int(guess)
    attempts = attempts + 1
    if guess < secret:
                print("too low")
    elif guess > secret:
                print("too high")
    else:
                print("congratulations! it took you", attempts, "tries!")
    
