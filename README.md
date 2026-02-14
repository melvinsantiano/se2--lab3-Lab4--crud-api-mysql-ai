# SE2 – Lab 3 & Lab 4: CRUD API + MySQL + AI Integration

## 📖 Project Overview
This repository combines **Lab 3** and **Lab 4** from Software Engineering 2.  
It demonstrates a backend API with database integration and AI-powered responses, covering:

- **Lab 3:** Initial CRUD API setup with Node.js and Express  
- **Lab 4:** MySQL database integration and AI service logic  
- Combined features: Full CRUD operations, persistent storage, and AI response generation

---

## 📂 Project Structure
api-server/
├── routes/
│   └── moods.js        # CRUD routes for moods
├── services/
│   └── aiService.js    # AI response integration
├── db.js               # MySQL connection setup
├── server.js           # Express server entry point
├── .env                # Environment variables (not pushed to GitHub)
├── .gitignore          # Excludes node_modules and .env

---

## ⚙️ Setup Instructions
1. Clone the repository:
   git clone https://github.com/melvinsantiano/se2--lab3-Lab4--crud-api-mysql-ai.git

2. Install dependencies:
   npm install

3. Configure your `.env` file:
   DB_HOST=localhost
   DB_USER=root
   DB_PASSWORD=yourpassword
   DB_NAME=yourdbname

4. Run the server:
   node server.js

---

## 🧪 Testing the API
### Create a mood
curl -X POST http://localhost:3000/api/moods \
-H "Content-Type: application/json" \
-d '{"user_id":1,"mood_text":"Feeling motivated","category":"Positive"}'

### Get all moods
curl http://localhost:3000/api/moods

### Delete a mood
curl -X DELETE http://localhost:3000/api/moods/1

---

## ✅ Extra Credit Features (Lab 4)
1. DELETE Route – Properly removes moods and linked AI responses.  
2. Input Validation – Prevents empty mood entries.  
3. Mood Category Field – Adds category tagging for moods.  

---

## 📸 Submission Notes
Screenshots of server run, CRUD routes, database verification, validation, category field, and ASCII ERD diagram were emailed as part of the lab submission.

---

## 👤 Author
Melvin L. Santiano  
BSCS3B – Concepcion Holy Cross College, Inc.
