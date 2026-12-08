FRESHGO - CORRECTED FASTAPI VERSION (NO LOGIN / NO SIGNUP)

This is a Python FastAPI website. The HTML template is stored in the templates
folder and the CSS file is stored in the static folder. FastAPI renders the
HTML template before sending it to the browser, so template expressions such
as {{ cart_count }} and {% for ... %} will not appear as raw text.

FILES:
- main.py
- templates/index.html
- static/style.css
- requirements.txt

RUN LOCALLY:
1. Extract the ZIP.
2. Open a terminal in the extracted FreshGo_Corrected_FastAPI folder.
3. Install packages:
   pip install -r requirements.txt
4. Start the server:
   uvicorn main:app --reload
5. Open this address in your browser:
   http://127.0.0.1:8000

FEATURES:
- Opens directly on the dashboard; no login/signup.
- Original 140 FreshGo products and embedded illustrations.
- Search, category filter and price/name sorting.
- Add to cart, increase/decrease quantity and remove products.
- Demo checkout saved in a local SQLite database.

IMPORTANT HOSTING NOTE:
Do NOT open templates/index.html directly and do NOT deploy this as a
GitHub Pages-only static website. GitHub Pages cannot run Python/FastAPI.
Run/deploy this project as a Python web service (for example, a FastAPI-capable
host). The host must start the app with: uvicorn main:app --host 0.0.0.0 --port $PORT

This is a demo checkout only; it does not take real payments or arrange delivery.
