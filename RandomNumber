import random

def guess_number_game():
    secret_number = random.randint(1, 20)
    attempts = 0

    print("Добро пожаловать в игру 'Угадай число'!")
    print("Я загадал число от 1 до 20. Попробуй угадать!")

    while True:
        try:
            guess = input("Введи свое число: ")
            guess = int(guess)

            if guess < 1 or guess > 20:
                print("Пожалуйста, введите число от 1 до 20!")
                continue

            attempts += 1

            if guess < secret_number:
                print("Мое число больше!")
            elif guess > secret_number:
                print("Мое число меньше!")
            else:
                print(f"Поздравляю! Ты угадал число {secret_number}!")
                print(f"Тебе потребовалось {attempts} попыток.")
                break

        except ValueError:
            print("Это не число! Пожалуйста, введите число от 1 до 20.")

guess_number_game()
