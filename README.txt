MYSPACE — Flask project
=======================

1. Install Python 3 if it is not already installed.
2. Open this folder in VS Code.
3. Open Terminal in VS Code.
4. Create a virtual environment:

   python3 -m venv .venv

5. Activate it on Mac:

   source .venv/bin/activate

6. Install Flask:

   pip install -r requirements.txt

7. Start the website:

   python app.py

8. Open this address in your browser:

   http://127.0.0.1:5000

The SQLite database (myspace.db) is created automatically the first time you run the app.

To stop the server, click the terminal and press Ctrl+C.

IMPORTANT:
- This is a learning/demo project. Do not deploy it publicly as-is.
- Before deployment, set a long random secret key using an environment variable,
  turn off debug mode, add CSRF protection, and use HTTPS.
