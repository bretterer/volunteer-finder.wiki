# Installation & Development Guide

## Prerequisites
* Python 3.10+
* pip
* OpenAI API Key (Required for Matching Engine)


## Step-by-Step Setup

1.  **Clone the Repository**
    ```bash
    git clone [https://github.com/bretterer/volunteer-finder](https://github.com/bretterer/volunteer-finder)
    cd volunteer-finder
    ```

2.  **Create Virtual Environment**
    ```bash
    python -m venv venv
    # Windows:
    venv\Scripts\activate
    # Mac/Linux:
    source venv/bin/activate
    ```

3.  **Install Dependencies**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Environment Configuration**
    Create a `.env` file in the project root:
    ```env
    OPENAI_API_KEY=your_key_here
    DEBUG=True
    ```

5.  **Database Setup**
    ```bash
    python manage.py makemigrations
    python manage.py migrate
    ```

6.  **Create Admin User**
    ```bash
    python manage.py createsuperuser
    ```

7.  **Run Server**
    ```bash
    python manage.py runserver
    ```
    Access the app at `http://127.0.0.1:8000/`.

## Troubleshooting
* **Text extraction fails:** Ensure `python-docx` and `PyPDF2` are installed.
* **Scoring not triggering:** Verify OpenAI API Key and check terminal logs.