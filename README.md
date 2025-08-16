# LawVriksh Blog Management System

A FastAPI-based blog management system with CRUD operations, like functionality, comment system, and JWT authentication.

---

## Features

- ✅ User registration and JWT authentication  
- 📝 Full CRUD operations for blog posts  
- ❤️ Like functionality with duplicate prevention  
- 💬 Comment system with thread management  
- 🔒 Protected endpoints for write operations  
- 📊 Automated API testing with Postman

---

## Technologies Used

- **Python 3.12**  
- **FastAPI** - Modern, fast web framework  
- **SQLAlchemy** - ORM for database operations  
- **JWT** - JSON Web Tokens for authentication  
- **Pydantic** - Data validation and serialization  
- **Postman** - API testing and documentation  
- **Uvicorn** - ASGI server implementation  

---

## Project Structure

```bash
   backend-intern-crud/
   ├── src/
   │   ├── __init__.py
   │   ├── main.py        # FastAPI application entry point
   │   ├── database.py    # Database connection setup
   │   ├── models.py      # SQLAlchemy models
   │   ├── schemas.py     # Pydantic schemas
   │   └── auth.py        # Authentication utilities
   │
   ├── requirements.txt   # Python dependencies
   ├── README.md          # This documentation
   └── response.json      # Sample test results




## Setup and Installation

### Prerequisites
- Python 3.8+  
- Node.js (for Newman)  
- Postman (optional)  

### Installation Steps

1. **Clone the repository:**
   ```bash
   git clone https://github.com/govind9523/backend-intern-crud.git
   cd backend-intern-crud

2. **Create and activate virtual environment:**
    ```bash
    python -m venv venv
    # Windows:
    venv\Scripts\activate
    # Mac/Linux:
    source venv/bin/activate
3. **Install dependencies:**
    ```bash
    pip install -r requirements.txt

## Running the Application
    uvicorn src.main:app --reload
