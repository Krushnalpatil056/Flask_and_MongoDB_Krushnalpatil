Flask and MongoDB Atlas Assignment

A simple web application built using Python Flask and MongoDB Atlas. This project includes a backend JSON API endpoint and a frontend Student Registration form that saves user submissions to a cloud MongoDB database.

Features

• /api (GET): Reads student course records from data.json and returns them as a JSON response.
• / (GET): Displays a clean Student Registration form (form.html) styled with CSS.
• /submit (POST): Validates form inputs (Full Name, Email Address, and Course) and inserts the record into MongoDB Atlas.
• /success (GET): Displays a confirmation page (success.html) after data is saved.

Tech Stack

• Backend: Python 3, Flask
• Database: MongoDB Atlas, PyMongo
• Frontend: HTML5, CSS3, Jinja2
• Environment Management: python-dotenv (.env)

Project Structure

Show Code
Download diagram SVG

How to Run Locally

1. Clone the repositorybash
git clone https://github.com/YOUR_USERNAME/Flask_and_MongoDB_Krushnalpatil.git
cd Flask_and_MongoDB_Krushnalpatil
Use code with caution.
2. Create and activate a virtual environmentbash
python3 -m venv venv
source venv/bin/activate
Use code with caution.
3. Install dependenciesbash
pip install -r requirements.txt
Use code with caution.
4. Set up environment variables
Create a .env file in the root folder and add your MongoDB Atlas connection string:env
MONGO_URI="mongodb+srv://<username>:<password>@<cluster-url>/?retryWrites=true&w=majority"
Use code with caution.
5. Start the Flask serverbash
python app.py
Use code with caution.
Open http://127.0.0.1:5000 in your browser to view the form, or http://127.0.0.1:5000/api to view the JSON output.
