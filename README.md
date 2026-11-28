# Lost and Found Bulletin

A web-based Lost and Found platform designed to help students report lost and found belongings and reconnect items with their rightful owners.

## Live Application

- **Frontend:** https://lost-and-found-bulletin.vercel.app/
- **Backend API:** https://lost-and-found-bulletin.onrender.com/api/items/
- **GitHub Repository:** https://github.com/Adexay/Lost-and-Found-Bulletin-.git

## Features

- Report found items with descriptions, categories, locations and images.
- Browse available found items.
- Submit claims for items.
- Admin review and management of claims.
- Track item statuses: Available, Claimed and Returned.
- Cloud-based image storage.
- Automatic archiving of eligible returned items.

## Technologies Used

**Backend**
- Python
- Django
- Django REST Framework
- PostgreSQL

**Frontend**
- React
- Vite
- JavaScript
- CSS

**Deployment and Storage**
- Render
- Vercel
- Cloudinary
- GitHub

## Local Installation

### 1. Clone the repository

```bash
git clone https://github.com/Adexay/Lost-and-Found-Bulletin-.git
cd Lost-and-Found-Bulletin-
```

### 2. Set up the Python environment

```bash
python -m venv venv
```

Activate it on Windows:

```powershell
venv\Scripts\activate
```

### 3. Install backend dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the project root and configure the required Django settings and database credentials.

Never commit your `.env` file or expose secret credentials.

### 5. Run database migrations

```bash
python manage.py migrate
```

### 6. Start the Django server

```bash
python manage.py runserver
```

### 7. Start the frontend

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

## Project Purpose

The Lost and Found Bulletin aims to provide students with a simple and accessible way to report found belongings and submit ownership claims, reducing the difficulty of recovering misplaced items within a school environment.

## Author

**Aderonmu Ayomide**

Software Development | Python | Django | React | Graphic Design