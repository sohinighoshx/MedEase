# MedEase

MedEase is a full-stack healthcare and pharmacy management application designed to provide a unified platform for customers, pharmacy owners, and employees.

The application combines pharmacy services, medicine ordering, prescription scanning, doctor appointments, authentication, medicine requests, feedback, and administrative functionality in one system.

---

## Features

### Customer

- User registration and login
- Customer dashboard
- Medicine browsing
- Medicine search
- Medicine ordering
- Shopping cart
- Order tracking
- Prescription upload and scanning
- OCR-based medicine extraction
- Prescription history
- Medicine availability checking
- Request unavailable medicines
- Doctor browsing
- Doctor appointment booking
- Appointment history
- Feedback and ratings
- Customer profile management

### Pharmacy Owner / Admin

- Owner dashboard
- Medicine management
- Add medicines
- Update medicine information
- Manage stock
- Manage medicine prices
- Manage medicine expiry dates
- View customer orders
- Manage medicine requests
- Manage employees
- Employee approval
- View appointments
- View feedback
- Administrative reports

### Employee

- Employee dashboard
- View assigned orders
- Process orders
- Manage order status
- Assist with medicine requests
- View relevant customer/order information

### Prescription Scanner

MedEase includes an OCR-based prescription scanner.

The scanner uses PaddleOCR to:

1. Accept a prescription image
2. Process the image
3. Detect text
4. Extract possible medicine names
5. Compare detected medicine names with medicines available in the database
6. Display matching medicines
7. Show medicine availability
8. Allow customers to request unavailable medicines

> OCR results can vary depending on image quality, handwriting, prescription formatting, lighting, and text clarity.

---

## Tech Stack

### Frontend

- React
- TypeScript
- Vite
- HTML
- CSS
- JavaScript

### Backend

- Python
- FastAPI
- Uvicorn
- SQLAlchemy
- Pydantic

### Database

- SQLite
- SQLAlchemy ORM

### Authentication

- JWT authentication
- bcrypt password hashing
- Google authentication support

### OCR

- PaddleOCR
- OpenCV
- Pillow
- RapidFuzz

### Development Tools

- uv
- Git
- GitHub
- VS Code

---

## Project Architecture

MedEase follows a frontend-backend architecture.

```text
                    ┌─────────────────────┐
                    │      MedEase UI     │
                    │ React + TypeScript  │
                    └──────────┬──────────┘
                               │
                               │ HTTP / REST API
                               ▼
                    ┌─────────────────────┐
                    │     FastAPI API     │
                    │      Backend        │
                    └──────────┬──────────┘
                               │
             ┌─────────────────┼─────────────────┐
             │                 │                 │
             ▼                 ▼                 ▼
       Authentication       OCR Engine        Database
       JWT / bcrypt        PaddleOCR          SQLite
             │                 │                 │
             └─────────────────┼─────────────────┘
                               │
                               ▼
                       MedEase Services
```

---

## Repository Structure

```text
MedEase/
│
├── backend/
│   │
│   ├── app/
│   │   │
│   │   ├── routes/
│   │   │   ├── auth.py
│   │   │   ├── customer.py
│   │   │   ├── employee.py
│   │   │   ├── owner.py
│   │   │   └── mochi.py
│   │   │
│   │   ├── utils/
│   │   │   └── security.py
│   │   │
│   │   ├── database.py
│   │   └── models.py
│   │
│   ├── main.py
│   ├── requirements.txt
│   ├── pyproject.toml
│   ├── uv.lock
│   ├── .python-version
│   ├── README.md
│   └── test.db
│
├── frontend/
│   │
│   ├── src/
│   │   │
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── hooks/
│   │   ├── assets/
│   │   └── ...
│   │
│   ├── public/
│   ├── package.json
│   ├── package-lock.json
│   ├── vite.config.*
│   └── ...
│
└── README.md
```

---

## Requirements

Before running MedEase, install the following:

- Git
- Python 3.13
- Node.js
- npm
- uv

Check your installations:

```bash
git --version
python3 --version
node --version
npm --version
uv --version
```

---

## Download the Project

Clone the repository from GitHub:

```bash
git clone https://github.com/sohinighoshx/MedEase.git
```

Move into the project:

```bash
cd MedEase
```

You should now have:

```text
MedEase/
├── backend/
└── frontend/
```

---

## Backend Setup

Open a terminal and navigate to the backend:

```bash
cd backend
```

### Create a Virtual Environment

If the project does not already have one:

```bash
uv venv
```

Activate it on macOS/Linux:

```bash
source .venv/bin/activate
```

You should see something similar to:

```text
(.venv)
```

or:

```text
(backend)
```

in your terminal.

---

## Install Backend Dependencies

The project contains a `requirements.txt`.

Install the dependencies using:

```bash
uv pip install -r requirements.txt
```

Alternatively, if you are using the `pyproject.toml` configuration:

```bash
uv sync
```

---

## Backend Dependencies

The backend uses packages including:

```text
fastapi
uvicorn
sqlalchemy
pydantic
pillow
pytesseract
rapidfuzz
paddleocr
paddlepaddle
bcrypt
python-jose
google-auth
python-multipart
```

Additional packages may be installed depending on the enabled project features.

---

## Environment Variables

Create a `.env` file inside:

```text
backend/.env
```

Example:

```env
DATABASE_URL=sqlite:///./test.db

SECRET_KEY=your-secret-key

GOOGLE_CLIENT_ID=your-google-client-id

GOOGLE_CLIENT_SECRET=your-google-client-secret
```

If you use external services, add their credentials here as well.

### Important

Never commit `.env` to GitHub.

Add this to `.gitignore`:

```gitignore
.env
.venv/
__pycache__/
*.pyc
```

API keys, passwords, JWT secrets, and other credentials should always remain in environment variables.

---

## Database

MedEase currently uses SQLite.

The database is managed through SQLAlchemy.

The database file is:

```text
backend/test.db
```

Tables are created automatically when the application starts.

The backend contains models for:

- Users
- Medicines
- Orders
- Order Items
- Medicine Requests
- Doctors
- Appointments
- Prescriptions
- Feedback
- Employee Signup Requests
- OTP Verification

---

## Start the Backend

From:

```text
MedEase/backend
```

run:

```bash
uv run python -m uvicorn main:app --reload
```

The backend should start at:

```text
http://127.0.0.1:8000
```

You should see:

```text
INFO: Uvicorn running on http://127.0.0.1:8000
INFO: Application startup complete.
```

---

## Test the Backend

Open:

```text
http://127.0.0.1:8000
```

You should receive:

```json
{
  "message": "Backend is running"
}
```

---

## FastAPI API Documentation

FastAPI automatically generates interactive API documentation.

Open:

```text
http://127.0.0.1:8000/docs
```

This provides Swagger UI.

You can test API endpoints directly from the browser.

Alternative documentation:

```text
http://127.0.0.1:8000/redoc
```

---

## Frontend Setup

Open a second terminal.

From the project root:

```bash
cd frontend
```

Install frontend dependencies:

```bash
npm install
```

---

## Start the Frontend

Run:

```bash
npm run dev
```

Vite will display a local development URL, usually:

```text
http://localhost:5173
```

Open that URL in your browser.

---

## Running the Complete Application

You need **two terminals**.

### Terminal 1 — Backend

```bash
cd MedEase/backend
source .venv/bin/activate
uv run python -m uvicorn main:app --reload
```

Backend:

```text
http://127.0.0.1:8000
```

### Terminal 2 — Frontend

```bash
cd MedEase/frontend
npm install
npm run dev
```

Frontend:

```text
http://localhost:5173
```

---

## Authentication

MedEase supports authentication through the backend.

The authentication system handles:

- Registration
- Login
- Password hashing
- JWT access tokens
- User roles
- Account status
- Email/phone verification logic
- Google authentication

Passwords are hashed before being stored in the database.

JWT tokens are used to authenticate protected API requests.

---

## User Roles

The application supports different roles.

```text
customer
employee
owner
```

Each role receives access to different dashboards and functionality.

Example:

```text
Customer
   │
   ├── Browse medicines
   ├── Place orders
   ├── Upload prescriptions
   ├── Book appointments
   └── Request medicines


Employee
   │
   ├── View orders
   ├── Process orders
   └── Handle operational tasks


Owner
   │
   ├── Manage medicines
   ├── Manage stock
   ├── Manage employees
   ├── Manage requests
   └── View administrative information
```

---

## Prescription Scanner

The prescription scanner is implemented on the backend.

General flow:

```text
Prescription Image
        │
        ▼
    FastAPI
        │
        ▼
    PaddleOCR
        │
        ▼
   Extracted Text
        │
        ▼
Medicine Candidate Detection
        │
        ▼
Medicine Matching
        │
        ▼
Database Lookup
        │
        ▼
Available / Not Available
        │
        ▼
Frontend Result
```

The OCR system is designed to extract medicine names from prescription images.

Because prescriptions can contain handwritten or unclear text, OCR output should always be treated as an assistive feature rather than a definitive medical interpretation.

---

## Medicine Requests

If a detected medicine is not available, the customer can request it.

The general flow is:

```text
Prescription Scanner
        │
        ▼
Medicine Not Found
        │
        ▼
"Not in Stock"
        │
        ▼
Request Medicine
        │
        ▼
Medicine Request
        │
        ▼
Owner / Employee Dashboard
```

This allows pharmacy staff to review requested medicines.

---

## Orders

Customers can:

1. Browse medicines
2. Add medicines to cart
3. Select quantities
4. Place orders
5. View order information
6. Track order status

Orders contain information such as:

```text
Order ID
Customer
Medicine
Quantity
Price
Subtotal
Discount
Total
Payment Method
Payment Status
Order Date
```

---

## Doctor Appointments

Customers can:

- View doctors
- View specializations
- View fees
- View availability
- Select an appointment slot
- Book an appointment
- View appointment history

Appointment information includes:

```text
Doctor
Customer
Patient Name
Patient Phone
Appointment Date/Time
Status
Visited
```

---

## Feedback System

Customers can provide feedback related to:

- Doctors
- Medicines
- Overall experience

Feedback can include:

- Overall rating
- Category
- Value rating
- Friendliness rating
- Waiting-time rating
- Written review
- Recommendation
- Mood tag
- Anonymous feedback

Owners can respond to feedback where supported.

---

## Default Admin / Owner

The backend creates a default owner/admin account during startup if it does not already exist.

For security:

**Change any development credentials before deploying the application publicly.**

Do not use development passwords or exposed credentials in production.

---

## Git Workflow

After making changes:

```bash
git status
```

Add changes:

```bash
git add .
```

Commit:

```bash
git commit -m "Describe your changes"
```

Push:

```bash
git push origin main
```

---

## Pull Latest Changes

If you are working on another machine:

```bash
git pull origin main
```

Then reinstall dependencies if required.

Backend:

```bash
cd backend
uv sync
```

Frontend:

```bash
cd frontend
npm install
```

---

## Troubleshooting

### FastAPI command not found

Instead of:

```bash
uvicorn main:app --reload
```

use:

```bash
uv run python -m uvicorn main:app --reload
```

This ensures Uvicorn is executed from the project's environment.

---

### `No module named fastapi`

Run:

```bash
cd backend
uv pip install -r requirements.txt
```

or:

```bash
uv sync
```

---

### `No module named uvicorn`

Run:

```bash
uv pip install "uvicorn[standard]"
```

---

### `No module named paddleocr`

Run:

```bash
uv pip install paddleocr
```

If PaddlePaddle is also missing:

```bash
uv pip install paddlepaddle
```

---

### `No module named google.oauth2`

Install:

```bash
uv pip install google-auth
```

---

### `No module named jose`

Install:

```bash
uv pip install "python-jose[cryptography]"
```

---

### Frontend dependencies missing

From the frontend directory:

```bash
npm install
```

Then:

```bash
npm run dev
```

---

### Backend is running but frontend cannot connect

Check that the backend is running:

```text
http://127.0.0.1:8000
```

Then verify that the frontend API base URL points to the correct backend address.

---

### OCR gives incorrect medicine names

OCR accuracy depends heavily on:

- Image resolution
- Lighting
- Camera angle
- Prescription handwriting
- Font size
- Image noise
- Prescription layout
- Medicine name similarity

For best results:

- Upload a clear image
- Avoid blurry photographs
- Keep the prescription flat
- Use good lighting
- Make sure the text is readable

OCR should not be relied upon as the sole method of determining medication.

---

## Development Notes

MedEase is currently designed primarily as a development/student project.

Before production deployment, the following should be reviewed:

- Secret management
- Authentication security
- CORS configuration
- Database migration strategy
- Production database
- HTTPS
- API rate limiting
- Input validation
- File upload restrictions
- OCR accuracy
- Logging
- Error handling
- Email/SMS verification
- Backup strategy
- Production environment variables

---

## Security

Never commit:

```text
.env
API keys
Passwords
JWT secrets
OAuth secrets
Private credentials
Production database credentials
```

Check your repository before pushing:

```bash
git status
```

If a secret has accidentally been committed, rotate/revoke it immediately.

---

## Future Improvements

Potential future improvements include:

- Better prescription OCR
- Handwriting recognition
- Medicine name normalization
- Improved medicine matching
- Real-time inventory synchronization
- Payment gateway integration
- Real email OTP
- Real SMS OTP
- Prescription validation
- Medicine interaction warnings
- Notifications
- Order analytics
- Pharmacy inventory analytics
- Production cloud database
- Cloud storage for prescriptions
- Docker deployment
- CI/CD
- Automated testing

---

## Project Status

MedEase is an actively developed full-stack healthcare/pharmacy management project.

Current major modules include:

```text
Authentication
      ✓

Customer Dashboard
      ✓

Employee Dashboard
      ✓

Owner Dashboard
      ✓

Medicine Management
      ✓

Orders
      ✓

Doctor Appointments
      ✓

Feedback
      ✓

Prescription Upload
      ✓

OCR Prescription Scanner
      ✓

Medicine Requests
      ✓
```

---

## Contributing

Contributions and improvements are welcome.

Basic workflow:

```bash
git clone https://github.com/sohinighoshx/MedEase.git

cd MedEase

git checkout -b feature/your-feature

# Make changes

git add .

git commit -m "Add your feature"

git push origin feature/your-feature
```

---

## License

MIT License

Copyright (c) 2026 SOHINI GHOSH

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.


---

## Author

**Sohini Ghosh**

MedEase — Full-Stack Healthcare & Pharmacy Management Application

GitHub: [https://github.com/sohinighoshx/MedEase](https://github.com/sohinighoshx/MedEase)

---

## Quick Start

For experienced developers, the complete setup is:

```bash
git clone https://github.com/sohinighoshx/MedEase.git

cd MedEase

# Backend
cd backend
uv venv
source .venv/bin/activate
uv pip install -r requirements.txt
uv run python -m uvicorn main:app --reload
```

Open another terminal:

```bash
cd MedEase/frontend

npm install

npm run dev
```

Then open:

```text
http://localhost:5173
```

Backend API:

```text
http://127.0.0.1:8000
```

Swagger API documentation:

```text
http://127.0.0.1:8000/docs
```

---

## MedEase

**A unified digital platform for pharmacy management, medicine discovery, prescriptions, appointments, and healthcare services.**
