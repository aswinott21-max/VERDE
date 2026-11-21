# VERDÉ
### Plant, Pot and Gardening Tools E-Commerce Website

VERDÉ is an e-commerce web application developed for selling plants, pots, and gardening equipment online. The project provides separate customer and administrator features for browsing products, managing carts and wishlists, placing orders, and managing the store.

## Live Demo

**Website:** https://aswino.online

## Features

### Customer Features
- User registration and login
- OAuth login
- Product listing with search, sorting, filtering, and pagination
- Product details with pricing, offers, stock information, ratings, and reviews
- Related product recommendations
- Wishlist management
- Shopping cart management
- Stock and maximum purchase quantity validation
- Checkout and order placement
- Order history and invoice generation
- Return and refund management
- Wallet functionality
- Coupon support
- Referral program
- Chatbot assistance

### Administrator Features
- Admin authentication
- Product management
- Category management
- Product offer management
- Order management
- User management
- Coupon management
- Referral management
- Sales and revenue reports
- Best-selling category information
- Settings management

## Technologies Used

- Python
- Django
- PostgreSQL
- HTML
- CSS
- JavaScript
- Razorpay
- Git and GitHub
- Nginx
- Gunicorn
- AWS EC2

## Project Structure

The project is organized into separate Django applications based on their responsibilities:

```text
VERDE/
├── adminpanel/
├── admin_settings/
├── cart/
├── catalog/
├── chatbot/
├── checkout/
├── config/
├── coupons/
├── orders/
├── products/
├── referrals/
├── sales_reports/
├── users/
├── wallet/
├── wishlist/
├── media/
├── static/
├── templates/
├── manage.py
├── requirements.txt
└── README.md
```

### Main Applications

- **adminpanel** — Administrator authentication and management functionality.
- **admin_settings** — Administrator profile, security, and settings management.
- **users** — User registration, authentication, profiles, and user management.
- **catalog** — Product categories and catalog-related functionality.
- **products** — Product listing, product details, pricing, offers, and product management.
- **cart** — Shopping cart functionality.
- **checkout** — Checkout and order placement.
- **coupons** — Coupon management and application.
- **orders** — Order management, returns, refunds, and invoice generation.
- **wishlist** — Wishlist functionality.
- **wallet** — Customer wallet and transaction functionality.
- **referrals** — Referral program and referral management.
- **chatbot** — Chatbot functionality and related services.
- **sales_reports** — Sales reports, revenue information, and best-selling category data.
- **config** — Django project configuration.

**Other directories:**
- **static** — Static assets such as CSS, JavaScript, and images.
- **templates** — Shared HTML templates.
- **media** — Uploaded product images, profile pictures, and review images.

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/aswinott21-max/VERDE.git
cd VERDE
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

### 3. Activate the Virtual Environment

On Linux/macOS:

```bash
source .venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure Environment Variables

Create a `.env` file in the project root and add the required environment variables.

Do not commit the `.env` file to GitHub.

### 6. Apply Database Migrations

```bash
python manage.py migrate
```

### 7. Run the Development Server

```bash
python manage.py runserver
```

The application can then be accessed locally at:

```text
http://127.0.0.1:8000/
```

## Environment Variables

VERDÉ uses environment variables for sensitive configuration such as database credentials and payment gateway settings.

Create a `.env` file in the project root and configure the required values according to your local environment.

Example:

```env
SECRET_KEY=your-secret-key
DEBUG=True

DB_NAME=your-database-name
DB_USER=your-database-user
DB_PASSWORD=your-database-password
DB_HOST=localhost
DB_PORT=5432
```

Payment gateway credentials, OAuth credentials, and other sensitive values should also be stored in the `.env` file when required.

**Never commit real credentials or API keys to GitHub.**

## Database Setup

VERDÉ uses PostgreSQL as its database.

Make sure PostgreSQL is installed and running before starting the application.

1. Create a PostgreSQL database.
2. Configure the database credentials in the `.env` file.
3. Apply the database migrations:

```bash
python manage.py migrate
```

To create an administrator account for the Django application:

```bash
python manage.py createsuperuser
```

## Running the Project Locally

Activate the virtual environment:

```bash
source .venv/bin/activate
```

Start the Django development server:

```bash
python manage.py runserver
```

Open the application in your browser:

```text
http://127.0.0.1:8000/
```

To stop the development server, press `Ctrl + C`.

## Deployment

VERDÉ is deployed on **AWS EC2** and uses:

- **AWS EC2** — Application hosting.
- **Nginx** — Web server and reverse proxy.
- **Gunicorn** — WSGI application server.
- **PostgreSQL** — Database.

The production website is accessible at:

https://aswino.online

## Project Status

VERDÉ has implemented its core e-commerce functionality, including product browsing, search, filtering, sorting, pagination, product details, wishlist, shopping cart, offers, checkout, payment integration, order management, returns, refunds, wallet functionality, coupons, referral program, chatbot assistance, and administrative management.

The application is deployed and accessible online.
