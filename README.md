# ProBucket

A simple product-browsing web application built with **HTML, CSS, JavaScript, and Python Flask**.

ProBucket demonstrates how a browser-based frontend can request product 
information from a backend API and display the returned data in a product-grid interface. 
The project brings together a small Flask API, a sample product dataset, and a responsive storefront-style user interface.

## Project overview

The application currently provides:

- A Flask backend that exposes product data through a `GET /products` endpoint.
- A JavaScript frontend that requests product data from the backend using the Fetch API.
- Product cards displaying each product's image, name, description, and price.
- A responsive product-grid layout styled with Tailwind CSS and custom CSS.
- Visual interactions such as card hover effects, image zoom, and entrance animations.

The current dataset contains 10 sample products. This is a learning/demo project; it does not currently implement real checkout, 
user accounts, persistent cart functionality, or product management.

## Technology stack

| Area | Technologies |
| ----| ---- |
| Frontend structure | HTML5 |
| Styling | CSS3, Tailwind CSS (CDN) |
| Frontend behaviour | JavaScript (Fetch API and DOM manipulation) |
| Backend | Python, Flask |
| Cross-origin requests | Flask-CORS |
| Icons | Lucide |
| Typography | Google Fonts (Inter) |

## How it works

1. The Flask application starts a local development server.
2. The frontend JavaScript sends a request to `http://127.0.0.1:5000/products`.
3. Flask responds with the product list as JSON.
4. JavaScript reads the response and creates a product card for each item.
5. The product cards are displayed in the page's product grid.

```text
Browser
  |
  |  GET /products
  v
Flask API (localhost:5000)
  |
  |  Product data (JSON)
  v
JavaScript Fetch API
  |
  v
DOM rendering
  |
  v
Product grid in the browser
```

## Repository structure

```text
probucket/
├── ProBucket/
│   ├── BackendApp/
│   │   └── app.py
│   └── FrontendApp/
│       ├── index.css
│       ├── index.js
│       └── products.html
├── products_list.md
└── README.md
```

- `ProBucket/BackendApp/app.py` — Flask application and sample product API.
- `ProBucket/FrontendApp/products.html` — storefront page structure.
- `ProBucket/FrontendApp/index.css` — custom animations and product-card styling.
- `ProBucket/FrontendApp/index.js` — API request and product-card rendering.
- `products_list.md` — a Markdown file containing the sample product data in JSON format.

## Getting started

### Prerequisites

- Python 3.9 or later.
- `pip` (Python package installer).
- A modern web browser.
- A code editor such as Visual Studio Code.

### 1. Clone the repository

```bash
git clone https://github.com/oschakri02/probucket.git
cd probucket
```

### 2. Create and activate a virtual environment

**Windows PowerShell:**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS / Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install backend dependencies

```bash
pip install Flask Flask-Cors
```

### 4. Start the Flask backend

From the repository root, run:

```bash
python ProBucket/BackendApp/app.py
```

The API should be available at:

```text
http://127.0.0.1:5000/products
```

Opening that endpoint in a browser should return the product data as JSON.

### 5. Open the frontend

Open `ProBucket/FrontendApp/products.html` in a browser.

Keep the Flask server running while using the page so the frontend can retrieve the product data.

> **Note:** The frontend currently uses a local API address (`http://127.0.0.1:5000/products`). This setup is intended for local development. A deployed version will need its frontend API URL configured for the deployed backend.

## Current scope and limitations

The repository currently demonstrates product-data delivery and frontend rendering. The following items are not implemented as working features yet:

- Add-to-cart behaviour and cart state.
- Functional product search and sorting.
- User registration, login, or account management.
- Checkout and payment processing.
- Database-backed product storage or an administrative product-management interface.
- Automated tests and production deployment configuration.

Being explicit about the current scope helps readers understand what the project demonstrates today.

## Possible future improvements

These are potential next steps, not features currently included:

- Implement working search and sorting.
- Add cart state and cart-item management.
- Move product records into a database.
- Add API input validation and consistent error responses.
- Add automated backend and frontend tests.
- Move configuration such as the API base URL into an environment-specific setting.
- Add deployment instructions and a live demo.

## Author

**Harsha Reddy**

- GitHub: [@oschakri02](https://github.com/oschakri02)

---

*ProBucket is a project for demonstrating frontend-to-backend integration using JavaScript and a Python Flask API.*
