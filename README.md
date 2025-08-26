# Django-Products-App
A simple web application using Django to display products stored in a database.   It shows the product name, price, and stock.   The data is dynamically fetched from the database.   Built with Python and Django, it supports databases like SQLite or MySQL.   It has an organized structure including Models, Views, Templates, and URLs.

🚀 Features  
- Display products with name, price, and stock.  
- Dynamically fetch data from the database using Django ORM.  
- Organized project structure including Models, Views, Templates, and URLs.

📂 Project Structure  
- The Products app folder contains:  
  - Migration files.  
  - Templates folder with the product display page.  
  - models.py defining the product table.  
  - views.py handling requests.  
  - urls.py defining app routes.  
- The main project folder contains:  
  - settings.py for project settings.  
  - urls.py to link apps.  
  - manage.py to manage the project.

🛠️ Technologies Used  
- Python 3.13  
- Django 5.2  
- Database: SQLite (default) or MySQL / PostgreSQL

▶️ How to Run  
1. Download the project.  
2. Create and activate a virtual environment.  
3. Install Django library.  
4. Run migrations to set up the database.  
5. (Optional) Create an admin user.  
6. Run the local server.  
7. Open your browser at:  
   http://127.0.0.1:8000/products/
