# python-calculator
# A clean, beginner-friendly command-line calculator built in Python with input validation and zero-division handling.

    def add(x: float, y: float):
    return x + y

    def subtract(x: float, y: float):
    return x - y


    def multiply(x: float, y: float):
    return x * y


    def divide(x: float, y: float):
    if y == 0:
        return("Cannot divide by zero.")
    return x / y


    def get_number(prompt: str):
    while True:
        try:
            return float(input(prompt))
        except ValueError:
            print("Invalid input. Please enter a numeric value.")


    def main() -> None:
    operations = {
        "1": ("+", add),
        "2": ("-", subtract),
        "3": ("*", multiply),
        "4": ("/", divide),
    }

    print("=== Python CLI Calculator ===")

    while True:
        print("\nSelect an operation:")
        print("1. Add (+)")
        print("2. Subtract (-)")
        print("3. Multiply (*)")
        print("4. Divide (/)")
        print("5. Exit")

        choice = input("\nEnter your choice while Entering a number: ").strip()

        if choice == "5":
            print("Goodbye!")
            break

        if choice not in operations:
            print("Invalid choice. Please select 1–5.")
            continue

        num1 = get_number("Enter first number: ")
        num2 = get_number("Enter second number: ")

        symbol, func = operations[choice]
        
        try:
            result = func(num1, num2)
            # Format clean integers without .0 when applicable
            formatted_result = int(result) if result.is_integer() else round(result, 6)
            print(f"\nResult: {num1} {symbol} {num2} = {formatted_result}")
        except ValueError as err:
            print(f"\nError: {err}")


    if __name__ == "__main__":
    main()


    main()
