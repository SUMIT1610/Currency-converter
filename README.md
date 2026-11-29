# Currency-converter
help to change the currency covert 


# Dictionary storing exchange rates with respect to INR
RATES_TO_INR = {
    "INR": 1,
    "USD": 83,
    "EUR": 90,
    "GBP": 105
}

def convert_to_inr(amount, from_currency):
    """Converts any supported currency amount into INR."""
    return amount * RATES_TO_INR[from_currency]

def convert_currency(amount, from_currency, to_currency):
    """Converts an amount from one currency to another via INR."""
    amount_in_inr = convert_to_inr(amount, from_currency)
    converted_amount = amount_in_inr / RATES_TO_INR[to_currency]
    return round(converted_amount, 2)

def main():
    print("=== Console Currency Converter ===")
    print("Supported Currencies: INR, USD, EUR, GBP\n")

    # Take and validate amount
    amount_input = input("Enter Amount: ").strip()
    try:
        amount = float(amount_input)
    except ValueError:
        print("Invalid amount. Enter a number.")
        return

    if amount < 0:
        print("Amount cannot be negative.")
        return

    # Take and validate currencies
    from_currency = input("From Currency (INR/USD/EUR/GBP): ").strip().upper()
    if from_currency not in RATES_TO_INR:
        print(f"Unsupported currency '{from_currency}'. Available: INR, USD, EUR, GBP")
        return

    to_currency = input("To Currency (INR/USD/EUR/GBP): ").strip().upper()
    if to_currency not in RATES_TO_INR:
        print(f"Unsupported currency '{to_currency}'. Available: INR, USD, EUR, GBP")
        return

    # Perform conversion
    result = convert_currency(amount, from_currency, to_currency)

    # Display clean input amount (e.g., 166 instead of 166.0)
    display_amount = int(amount) if amount.is_integer() else amount
    print(f"{display_amount} {from_currency} = {result:.2f} {to_currency}")

if __name__ == "__main__":
    main()
