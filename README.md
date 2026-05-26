# DecodeLabs-Internship
Project-1
print("===================================")
print("🤖 Welcome to AI Chatbot")
print("Type 'bye' to exit the chatbot")
print("===================================")

# Infinite loop
while True:

    # User input
    user = input("\nYou: ").lower()

    # Greeting messages
    if user == "hello" or user == "hi":
        print("Bot: Hello! 😊")

    elif user == "how are you":
        print("Bot: I am fine. Thank you!")

    elif user == "what is your name":
        print("Bot: My name is AI Chatbot 🤖")

    elif user == "who made you":
        print("Bot: I was made using Python language.")

    elif user == "help":
        print("Bot: You can ask me simple questions.")

    elif user == "good morning":
        print("Bot: Good Morning ☀️")

    elif user == "good night":
        print("Bot: Good Night 🌙")

    elif user == "thank you":
        print("Bot: You're Welcome 😊")

    elif user == "bye":
        print("Bot: Goodbye 👋")
        break

    # Math operations
    elif user == "add":
        num1 = int(input("Enter first number: "))
        num2 = int(input("Enter second number: "))
        print("Bot: Sum =", num1 + num2)

    elif user == "subtract":
        num1 = int(input("Enter first number: "))
        num2 = int(input("Enter second number: "))
        print("Bot: Subtraction =", num1 - num2)

    elif user == "multiply":
        num1 = int(input("Enter first number: "))
        num2 = int(input("Enter second number: "))
        print("Bot: Multiplication =", num1 * num2)

    elif user == "divide":
        num1 = int(input("Enter first number: "))
        num2 = int(input("Enter second number: "))

        if num2 != 0:
            print("Bot: Division =", num1 / num2)
        else:
            print("Bot: Cannot divide by zero")

    # Joke section
    elif user == "tell me a joke":
        print("Bot: Why did the computer go to school? Because it wanted better memory 😂")

    # Time section
    elif user == "time":
        from datetime import datetime
        current_time = datetime.now().strftime("%H:%M:%S")
        print("Bot: Current Time is", current_time)

    # Date section
    elif user == "date":
        from datetime import date
        today = date.today()
        print("Bot: Today's date is", today)

    # Unknown input
    else:
        print("Bot: Sorry! I don't understand that command.")
