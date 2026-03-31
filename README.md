# psychic-enigma
import re

def check_password_strength(password):
    strength = "Weak"

    if len(password) >= 8:
        if (re.search("[a-z]", password) and
            re.search("[A-Z]", password) and
            re.search("[0-9]", password) and
            re.search("[!@#$%^&*(),.?\":{}|<>]", password)):
            strength = "Strong"
        else:
            strength = "Medium"

    return strength


# User input
password = input("Enter your password: ")
result = check_password_strength(password)

print(f"Password Strength: {result}")
