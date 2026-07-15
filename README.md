# Currency Converter

A simple, real-time currency converter built with vanilla HTML, CSS, and JavaScript. Convert between currencies using live exchange rates, with country flags for a nicer visual touch


![Currency Converter Screenshot](./screenshot.png)

## Features

- Convert between 150+ world currencies
- Live exchange rates powered by [CurrencyAPI](https://currencyapi.com)
- Country flags for each currency (via [FlagsAPI](https://flagsapi.com))
- Swap currencies instantly with the arrow icon
- Clean, dark glassmorphism-style UI with a digital ticker-style result display

## Demo

Enter an amount, pick a "From" and "To" currency, and hit **Get Exchange Rate** to see the converted value instantly.

## Tech Stack

| Layer      | Technology              |
|------------|--------------------------|
| Structure  | HTML5                   |
| Styling    | CSS3 (custom, no framework) |
| Logic      | Vanilla JavaScript (ES6+, `fetch`, `async/await`) |
| Icons      | Font Awesome            |
| Data       | [CurrencyAPI](https://currencyapi.com) |
| Flags      | [FlagsAPI](https://flagsapi.com) |

## Project Structure

```
currency-converter/
├── index.html      # Markup for the converter UI
├── style.css        # Styling (glassmorphism theme, ticker-style result box)
├── codes.js          # List of currency codes mapped to country codes (for flags)
├── app.js            # App logic: dropdown population, API calls, conversion
└── README.md
```

## Setup & Installation

1. **Clone or download** this project folder.
2. **Get a free API key** from [currencyapi.com](https://currencyapi.com):
   - Sign up for a free account
   - Copy your API key from the dashboard
3. Open `app.js` and replace the placeholder key with your own:
   ```javascript
   const API_KEY = "YOUR_API_KEY_HERE";
   ```
4. **Run the project**:
   - Open `index.html` directly in a browser, **or**
   - Use a local server such as VS Code's Live Server extension (recommended, avoids potential CORS/file issues)

No build tools, npm installs, or backend server required — it's a fully static frontend project.

## How It Works

1. On page load, `codes.js` provides a list of currency codes and their matching country codes.
2. `app.js` dynamically populates both the **From** and **To** dropdowns with all available currencies, defaulting to **USD → PKR**.
3. Selecting a currency updates its flag using:
   ```
   https://flagsapi.com/{countryCode}/flat/64.png
   ```
4. Clicking **Get Exchange Rate** sends a request to CurrencyAPI:
   ```
   https://api.currencyapi.com/v3/latest?apikey=API_KEY&base_currency=FROM&currencies=TO
   ```
5. The rate is extracted from the response, multiplied by the entered amount, and displayed in the result box.

## API Reference

**Endpoint used:**
```
GET https://api.currencyapi.com/v3/latest
```

**Query Parameters:**
| Parameter        | Description                          | Example |
|-------------------|--------------------------------------|---------|
| `apikey`          | Your CurrencyAPI key                 | `cur_live_xxxxx` |
| `base_currency`   | Currency to convert from              | `USD` |
| `currencies`      | Currency to convert to (comma-separated for multiple) | `PKR` |

**Sample Response:**
```json
{
  "meta": {
    "last_updated_at": "2026-07-14T23:59:59Z"
  },
  "data": {
    "PKR": {
      "code": "PKR",
      "value": 290.45
    }
  }
}
```

## Known Limitations

- Free tier of CurrencyAPI has a monthly request limit — check your usage on their dashboard.
- Flag images depend on FlagsAPI's uptime; if flags fail to load, verify the country code mapping in `codes.js`.
- Exchange rates are updated periodically by the provider, not real-time tick-by-tick.

## Future Improvements

- [ ] Add a loading indicator while the exchange rate is being fetched
- [ ] Show "last updated" timestamp from the API response
- [ ] Add number formatting (thousands separators) for large converted amounts
- [ ] Cache recent conversions to reduce API calls
- [ ] Add dark/light theme toggle

## License

This project is free to use and modify for personal or educational purposes.
