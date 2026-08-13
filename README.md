# Seoul-Full Pot & Grill

A made-up hotpot & kbbq restaurant website showcasing full-stack implementation. 
The goal of this project is to create a modern restaurant experience where customers can browse the menu, order takeout, make reservations, and earn rewards using their phone number.

## Preview

![Seoul Pot & Grill Homepage](screenshots/sample1.JPG)

## Current Features

- Modern responsive restaurant homepage
- Korean BBQ and hot pot menu
- Menu categories and pricing

## Planned Features

- Takeout checkout
- Customer phone number accounts
- Rewards points system
- Restaurant reservations
- PostgreSQL database
- Online payments
- Order management dashboard
- Reservation management dashboard
- SMS confirmations

## Tech Stack

- Python
- Flask
- HTML
- CSS
- JavaScript
- PostgreSQL (planned)

## Project Structure

```text
hotpot-kbbq-website/
├── app.py
├── requirements.txt
├── README.md
├── templates/
│   ├── index.html
│   └──  menu.html
│   
├── static/
│   ├── css/
│   │   └── style.css
│   └── js/
│       └── script.js
└── screenshots/
    └── sample1.JPG
```

## Running the Project Locally

Clone the repository:

```bash
git clone YOUR_REPOSITORY_URL
```

Move into the project directory:

```bash
cd hotpot-kbbq-website
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate it on Windows:

```powershell
.\venv\Scripts\Activate.ps1
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Run the Flask application:

```bash
python app.py
```

Open the application at:

```text
http://127.0.0.1:5000
```

## Status

This project is currently under development. More functionality will be added as the restaurant ordering, rewards, and reservation systems are built.

Author: Hanson Nguyen  
Full-Stack Restaurant Website(SEOUL-FULL)
