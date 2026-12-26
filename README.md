# SmartChef web
Install Python and run:
pip install -r requirements.txt
python app.py
Open http://127.0.0.1:5000
For Render: build command pip install -r requirements.txt; start command gunicorn app:app.
The web version uses the original 62 recipes and ranking logic. No database or external recipe API is used.
