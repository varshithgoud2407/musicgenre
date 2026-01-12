# Music Genre Classification

This is a Django web app that predicts the genre of an uploaded music file.

## Setup
1) Create and activate a virtual environment:
```powershell
py -3.8 -m venv .venv
.\.venv\Scripts\activate
```

2) Install dependencies:
```powershell
python -m pip install -r requirements.txt
```

3) Set up MySQL and create the database:
```sql
create database MusicGenre;
use MusicGenre;

create table signup(
  username varchar(50) primary key,
  password varchar(50),
  contact_no varchar(15),
  gender varchar(20),
  email varchar(50),
  address varchar(50)
);
```

4) Run the server:
```powershell
python manage.py runserver
```

Open `http://127.0.0.1:8000`.

## Notes
- The app expects a local MySQL server at `127.0.0.1:3306` with user `root` and password `root`.
- Audio data folders are ignored in git by default; add your own files locally.
