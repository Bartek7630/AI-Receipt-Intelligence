# AI Receipt Intelligence

A Streamlit app that turns a photo of a receipt into structured data. Instead of OCR and hand-written rules, it uses a vision-language model (Google Gemini) that reads the whole image and returns JSON.

## What it extracts

- shop name and tax ID (NIP)
- transaction date
- total amount to pay, without bottle deposits
- the list of products with prices

Amounts are normalised to two decimal places with a dot, and the result can be downloaded as a `.json` file.

```json
{
  "sklep": "Example Shop",
  "nip": "0000000000",
  "data": "2026-03-31",
  "suma": "12.50",
  "waluta": "PLN",
  "produkty": [{"nazwa": "Bread", "cena": "4.50"}, {"nazwa": "Cheese", "cena": "8.00"}]
}
```

The values above are made up. The keys are in Polish, because the app was built for Polish receipts.

## Tech stack

Python, Streamlit, Google Gen AI SDK (Gemini 3.5 Flash-Lite), pandas, Pillow

## Run it locally

1. Clone the repository and install the packages:

   ```bash
   git clone https://github.com/Bartek7630/AI-Receipt-Intelligence.git
   cd AI-Receipt-Intelligence
   pip install -r requirements.txt
   ```

2. Create a file `.streamlit/secrets.toml` with your own Gemini API key. Git ignores this file, so the key stays on your computer:

   ```toml
   GOOGLE_API_KEY = "your-key"
   ```

3. Start the app:

   ```bash
   streamlit run app.py
   ```

## Limitations

- Accuracy has not been measured on a labelled set of receipts. Check the amounts before you use them in accounting.
- Photos are sent to the Google Gemini API, so do not upload documents that must stay private.

## Author

Bartosz Purc, BSc student of Artificial Intelligence at KUL, Lublin. [GitHub](https://github.com/Bartek7630) · [LinkedIn](https://www.linkedin.com/in/bartosz-purc-524752332)
