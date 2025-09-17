Meal_Mate - Food Delivery Web Application
Meal_Mate is a full-featured web application for ordering food from various restaurants, built with Python and the Django Web Framework. It provides a seamless experience for customers to browse restaurants, add items to their cart, and checkout securely using Razorpay integration. The application also includes a complete admin panel for managing restaurants and their menus.

Table of Contents
Features

Technology Stack

Setup and Installation

Usage

Project Structure

Features ✨
Customer Features:
User Authentication: Secure user registration and login system.

Restaurant Listings: Browse a list of available restaurants with details like cuisine and ratings.

Menu Browsing: View detailed menus for each restaurant, including item descriptions, prices, and images.

Shopping Cart: Add and manage items in a persistent shopping cart.

Secure Checkout: Integrated with Razorpay for a smooth and secure payment process.

Order History: (With the new Order model) Users can view their past orders.

Admin Features:
Restaurant Management (CRUD): Admins can add, view, update, and delete restaurants.

Menu Management (CRUD): Admins can manage menu items for each restaurant, including details like price, description, and vegetarian status.

Staff-Protected Views: Admin functionalities are restricted to staff members only.

Technology Stack 💻
Backend: Python, Django

Database: Django ORM with SQLite3 (default, configurable)

Frontend: HTML, CSS

Payment Gateway: Razorpay

Version Control: Git

Setup and Installation
Follow these steps to get the project running on your local machine.

Prerequisites:
Python 3.8+

pip (Python package installer)

Git

Installation Steps:
Clone the repository:

Bash

git clone <your-repository-url>
cd Meal_Mate
Create and activate a virtual environment:

Bash

# For Windows
python -m venv venv
venv\Scripts\activate

# For macOS/Linux
python3 -m venv venv
source venv/bin/activate
Install the required packages:

Bash

pip install -r requirements.txt
(Note: You will need to create a requirements.txt file by running pip freeze > requirements.txt in your project's root directory.)

Configure your Razorpay API keys:
Open Meal_Mate/settings.py and add your Razorpay keys:

Python

RAZORPAY_KEY_ID = 'YOUR_TEST_KEY_ID'
RAZORPAY_KEY_SECRET = 'YOUR_TEST_KEY_SECRET'
Apply database migrations:
This will set up your database schema, including the User, Restaurant, Order, and other tables.

Bash

python manage.py makemigrations
python manage.py migrate
Create a superuser (for admin access):
Follow the prompts to create an admin account.

Bash

python manage.py createsuperuser
Run the development server:

Bash

python manage.py runserver
The application will be available at http://127.0.0.1:8000/.

Usage 🚀
As a Customer:
Navigate to http://127.0.0.1:8000/.

Sign up for a new account or Sign in with existing credentials.

Browse the list of restaurants on the home page.

Click "View Menu" to see a restaurant's offerings.

Click "Add to cart" to add items.

Go to your cart, review your items, and proceed to checkout.

Complete the payment using the Razorpay popup.

As an Admin:
Sign in with the superuser credentials you created.

You will be redirected to the admin dashboard.

From here, you can Add, Update, or Delete restaurants and their menu items.

Project Structure
Meal_Mate/
├── delivery/                # Main Django app
│   ├── migrations/
│   ├── static/              # CSS, JS, images
│   ├── templates/           # HTML files
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── models.py            # Database models
│   ├── tests.py
│   ├── urls.py              # App-specific URLs
│   └── views.py             # Application logic
├── Meal_Mate/             # Django project
│   ├── __init__.py
│   ├── asgi.py
│   ├── settings.py          # Project settings
│   ├── urls.py              # Project-level URLs
│   └── wsgi.py
└── manage.py                # Django's command-line utility






