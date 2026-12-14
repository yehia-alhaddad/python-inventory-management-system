# Inventory Management System (Python)

A command-line inventory and user management system in Python with persistent flat-file storage.

## Key Features
- User authentication and account management backed by `data/userdata.txt`
- Inventory CRUD operations (add, update, search, and stock tracking) backed by `data/inventory.txt`

## Repository Structure
``text
├── src/
│   └── inventory_management.py
├── data/
│   ├── inventory.txt
│   └── userdata.txt
└── README.md
``

## Usage
``bash
python src/inventory_management.py
``

## Tech Stack
- Python 3