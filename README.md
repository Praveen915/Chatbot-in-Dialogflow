# 🍕 End-to-End NLP Food Ordering Chatbot (Dialogflow + FastAPI + MySQL)

An end-to-end intelligent food ordering chatbot built with **Google Dialogflow ES**, **Python FastAPI**, and **MySQL**. The chatbot allows users to order food items, modify ongoing orders, track delivery status, and calculate total order prices in real-time.

---

## 📌 Features

- **🍔 Interactive Food Ordering**: Order multiple items with custom quantities in natural language (e.g., *"I want 2 pizzas and 1 mango lassi"*).
- **✏️ Contextual Order Management**: Add or remove items from the ongoing order session smoothly.
- **📦 Real-time Order Tracking**: Track the current status of an order using the unique `order_id`.
- **💾 Database Persistence**: Stores orders, order items, and tracking status directly in a MySQL relational database with stored procedures and functions.
- **🌐 Responsive Web Interface**: Custom web frontend with integrated Dialogflow Messenger widget for seamless user interaction.

---

## 🛠️ Tech Stack

- **NLP / Conversational AI**: [Google Dialogflow (ES)](https://cloud.google.com/dialogflow)
- **Backend Framework**: [FastAPI](https://fastapi.tiangolo.com/) (Python)
- **ASGI Server**: [Uvicorn](https://www.uvicorn.org/)
- **Database**: [MySQL](https://www.mysql.com/) (`mysql-connector-python`)
- **Webhook Tunneling**: [Ngrok](https://ngrok.com/)
- **Frontend**: HTML5, CSS3, JavaScript (Dialogflow Messenger Component)

---

## 📂 Project Structure

```text
├── backend/
│   ├── main.py              # FastAPI application & Dialogflow webhook handler
│   ├── db_helper.py         # MySQL database helper functions & queries
│   ├── generic_helper.py    # String formatting and session parsing utilities
│   ├── requirements.txt     # Python dependencies
│   └── extra/
│       └── extra.py         # Helper reference code
├── db/
│   └── pandeyji_eatery.sql  # MySQL database schema, tables, procedures & initial data
├── dialogflow_assets/
│   └── training_phrases.txt # Training phrases & intent configurations for Dialogflow
├── frontend/
│   ├── home.html            # Main website homepage with embedded chatbot
│   ├── styles.css           # Custom styling for the restaurant website
│   ├── banner.jpg           # Website banner asset
│   ├── menu1.jpg            # Menu asset
│   ├── menu2.jpg            # Menu asset
│   └── menu3.jpg            # Menu asset
├── .gitignore               # Git ignore rules
└── README.md                # Project documentation
```

---

## 🚀 Getting Started

### 1. Prerequisites

- Python 3.8+
- MySQL Server (or MySQL Workbench / XAMPP)
- Ngrok account and executable

---

### 2. Database Setup

1. Open your MySQL client (e.g., MySQL Workbench or Command Line).
2. Execute the SQL script located at [`db/pandeyji_eatery.sql`](db/pandeyji_eatery.sql):
   ```sql
   SOURCE db/pandeyji_eatery.sql;
   ```
3. Update MySQL credentials in [`backend/db_helper.py`](backend/db_helper.py) if your MySQL setup uses a different username/password:
   ```python
   cnx = mysql.connector.connect(
       host="localhost",
       user="root",
       password="your_password",
       database="pandeyji_eatery"
   )
   ```

---

### 3. Backend Setup & Run

1. Navigate to the `backend` directory:
   ```bash
   cd backend
   ```
2. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Start the FastAPI server:
   ```bash
   uvicorn main:app --reload
   ```
   The backend will start running on `http://127.0.0.1:8000`.

---

### 4. Ngrok Webhook Tunneling

1. Start an HTTP tunnel pointing to port 8000:
   ```bash
   ngrok http 8000
   ```
2. Copy the generated HTTPS forwarding URL (e.g., `https://xxxx-xx-xx-xx.ngrok-free.app`).
3. Open your **Dialogflow Console** -> **Fulfillment** -> Enable **Webhook**, paste the HTTPS URL into the URL field, and click **Save**.

---

### 5. Dialogflow Setup

1. Create a new Dialogflow Agent.
2. Configure Intents and Training Phrases as provided in [`dialogflow_assets/training_phrases.txt`](dialogflow_assets/training_phrases.txt):
   - `order.add - context: ongoing-order`
   - `order.remove - context: ongoing-order`
   - `order.complete - context: ongoing-order`
   - `track.order - context: ongoing-tracking`
3. Enable webhook fulfillment for each intent.

---

### 6. Frontend

1. Open [`frontend/home.html`](frontend/home.html) directly in any modern web browser or serve it via a local static web server.
2. Interact with the chat bubble at the bottom right corner to place orders and track delivery status.

---

## 👨‍💻 Author

- **Praveen** - [@Praveen915](https://github.com/Praveen915)
