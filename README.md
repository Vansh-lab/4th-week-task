# Personal Finance Tracker - Week 4 Final Internship Project

## Project Description

A beginner-friendly Personal Finance Tracker written in Python. It allows adding, viewing, searching, categorizing, exporting, and reporting expenses. Data is persisted to JSON and can be exported to CSV. The project uses modular code, classes, functions, file handling, and basic reporting.

## Folder Structure

```
week4-finance-tracker/
│── finance_tracker/
│   ├── __init__.py
│   ├── main.py
│   ├── expense.py
│   ├── expense_manager.py
│   ├── file_handler.py
│   ├── reports.py
│   └── utils.py
│── data/
│   ├── expenses.json
│   ├── backup/
│   └── exports/
│── tests/
│   ├── test_expense.py
│   ├── test_file_handler.py
│   └── test_reports.py
│── requirements.txt
│── README.md
│── .gitignore
└── run.py
```

## Features

- Add expense with date, amount, category, description
- View all expenses
- Search & filter expenses
- Monthly summary and category breakdown
- Export expenses to CSV
- Backup data before saving
- Graceful handling of missing/corrupt files
- Beginner-friendly input validation

## How to run

1. Open terminal and navigate to project folder

```bash
cd week4-finance-tracker
python run.py
```

2. Follow on-screen menu to add/view/export expenses

## Sample menu

```
1. Add expense
2. View all expenses
3. Search expenses
4. Monthly report
5. Category breakdown
6. Export to CSV
7. Backup data
8. Exit (auto-save)
```

## What I learned

- Modular design with multiple files and classes
- File handling with JSON/CSV and context managers
- Validation and error handling (try-except)
- Basic reporting and data summarization

## Challenges & Solutions

- Handling missing/corrupt JSON: created safe loader returning empty list and creating file if missing.
- Ensuring backups: copy existing file before overwriting.
- Date parsing: implemented common formats and normalized to YYYY-MM-DD.

