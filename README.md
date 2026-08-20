# Chat Application

A real-time chat application built with Django, pre-defined templates and Django Channels. Users can enter different chat rooms and exchange messages in real time using WebSockets.

## Features

* Create and access chat rooms
* Real-time messaging
* Multiple chat rooms
* WebSocket-based communication
* Chat messages stored in the database
* Simple and user-friendly interface

## Technologies Used

* Python
* Django
* Django Channels
* Daphne
* WebSockets
* HTML
* CSS
* JavaScript
* SQLite

## 📸 Screenshots

### Front Page

<img width="1913" height="941" alt="front_page png" src="https://github.com/user-attachments/assets/bee56c35-e772-44c6-b2ec-6ddf10386412" />


## Chat Room

<img width="1894" height="948" alt="chat png" src="https://github.com/user-attachments/assets/fb6d0d80-adf5-4e90-ad13-7f3f69ddd79e" />


## Installation

1. Clone the repository:

```bash
git clone https://github.com/ShresthaSarangi/chat-application.git
```

2. Open the project folder:

```bash
cd chat-application
```

3. Create a virtual environment:

```bash
python -m venv env
```

4. Activate the virtual environment on Windows:

```bash
env\Scripts\activate
```

5. Install the required packages:

```bash
pip install -r requirements.txt
```

6. Run migrations:

```bash
python manage.py migrate
```

7. Start the server:

```bash
python manage.py runserver
```

8. Open the application in your browser:

```text
http://127.0.0.1:8000/
```

## How It Works

The application uses Django for handling the web pages and database operations, while Django Channels and WebSockets are used for real-time communication between users.

## Author

**Shrestha Sarangi**

