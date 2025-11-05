# Tax Buddy Pro

## Project Overview

Tax Buddy Pro is a comprehensive tax management and filing web application built with Django, specifically designed to streamline the tax preparation process for individual taxpayers in Bangladesh. The application provides an end-to-end solution for income tax calculation, asset management, and digital tax return generation compliant with Bangladesh National Board of Revenue (NBR) regulations.

### Technical Stack
- **Backend Framework:** Django 3.2 (Python)
- **Data Processing:** Pandas for financial calculations and data manipulation
- **PDF Generation:** xhtml2pdf for generating tax return documents
- **Form Handling:** Django Crispy Forms with Bootstrap 5 integration
- **Document Processing:** ExtractTable API for automated document data extraction
- **Database:** Django ORM with support for PostgreSQL/MySQL/SQLite

### Key Features & Technical Implementation

**1. Multi-dimensional Income Management**
- Comprehensive tracking of 10+ income sources including salary, securities, rental properties, agriculture, business, and foreign income
- Dynamic form generation based on income type selection
- Real-time tax calculation engine following Bangladesh tax slab structure

**2. Asset & Liability Management System**
- Complete asset tracking: properties, motor vehicles, investments, cash holdings, jewelry, and electronic equipment
- Liability management: mortgages, bank loans, unsecured loans
- Net wealth calculation with year-over-year tracking

**3. Tax Optimization Module**
- Automated tax rebate calculations for 15+ eligible categories including life insurance premiums, provident fund contributions, DPS, and charitable donations
- Smart investment recommendation engine to maximize tax savings
- Support for tax deductions at source and advance tax payments

**4. Expense Analysis Dashboard**
- Granular expense tracking across 18+ categories
- Living expense calculator for wealth reconciliation statements
- Custom expense categorization with comment support

**5. Document Management**
- File upload system for supporting documents
- Automated data extraction from uploaded tax certificates
- Secure document storage with user-level access control

**6. Bangladesh-Specific Compliance Features**
- e-TIN (Electronic Tax Identification Number) validation
- Tax zone and circle management
- Support for special taxpayer categories (freedom fighters, differently-abled individuals, senior citizens)
- Division and district-based address management
- Integration with government-recognized institutions for donation tracking

**7. PDF Tax Return Generation**
- Automated generation of official tax return forms
- Pre-filled forms based on user data
- Print-ready format compliant with NBR specifications

### Technical Highlights

- **Robust Data Modeling:** 30+ interconnected Django models with optimized relationships
- **Custom Validators:** Implemented field-level validation for e-TIN (12 digits), NID (17 digits), and financial data
- **Property Decorators:** Extensive use of @property decorators for computed fields and data formatting
- **Financial Precision:** Decimal field implementation for accurate financial calculations (max_digits=20, decimal_places=2)
- **Enum-based Choices:** Type-safe gender, investment type, and security type selections
- **User Authentication:** Built on Django's authentication system with custom user profile management
- **Scalable Architecture:** Separation of concerns with dedicated modules for DTOs, services, utilities, and template tags

### Business Impact

This application simplifies complex tax calculations and reduces manual effort in tax return preparation, making tax compliance accessible to individual taxpayers without requiring professional accounting knowledge. The system ensures accuracy in calculations while maintaining full compliance with Bangladesh tax regulations.

### Development Practices

- RESTful URL patterns with named routes
- Template inheritance for consistent UI/UX
- Custom template tags for reusable UI components
- Comprehensive form validation with user-friendly error messages
- Responsive design using Bootstrap 5

---

## Setup Instructions

#### Open windows command line in project directory
#### Run the following commands:

Create a virtual environment using

```
py -m venv venv
```

activate venv using

```
venv\Scripts\activate
```

Install required packages with the following command

```
pip install -r requirements.txt
```

Run the migration commands

```
python manage.py makemigrations
python manage.py migrate
```

Craete a super user by the following command

```
python manage.py createsuperuser
```


Start the app using 

```
py manage.py runserver 0.0.0.0:8000
or
python manage.py runserver 0.0.0.0:8000
```

Then navigate to:

http://localhost:8000/
