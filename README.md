# Auto Word Craft – robotic letter collector

A web application where a user picks up to four letters, and a robot collects them.
The website sends each order over a WebSocket to a Raspberry Pi, which is connected to the robot.

Built in a group of four at Halmstad University. I built the **web application** on my own: front end, back end and database. The rest of the team programmed the robot arm, and that code is not included here.

## How it works

1. The user signs up, logs in and picks letters (A–G).
2. Django checks the stock, saves the order in the database and sends it to the WebSocket group `raspberry_pi`.
3. The Raspberry Pi listens on `/ws/raspberry_pi/` and receives the order as JSON:

```json
{"message": {"userid": "...", "orderid": 1, "click_data": "ABBA"}}
```

## Built with

Python, Django 4.2, Django Channels, Daphne, SQLite, HTML and CSS

## Pages

| Address | Page |
|---|---|
| `/` | choose letters and place an order (login needed) |
| `/signup/`, `/login/`, `/logout` | user accounts |
| `/order/` | order history |
| `/raspi/` | test page that shows the messages sent to the Raspberry Pi |

![Order history](orderhistory.png)

## Run it locally

```bash
python -m venv venv
venv\Scripts\activate          # macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser   # the user name must be: admin
python manage.py runserver
```

The letter stock is stored on the `admin` user, so orders only work when that user exists. Then open http://127.0.0.1:8000/. Keep `/raspi/` open in a second tab to see the orders arrive.

Set the environment variable `DJANGO_SECRET_KEY` for anything other than local testing.

## Limitations

- Orders go one way, from the website to the Raspberry Pi. The website does not yet handle the reply, so the status stays `pending`.
