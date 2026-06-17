SHEHaven Bedding Management & Client Orders System

This package adds a client order website to the SHEHaven Streamlit + Supabase system.

Files to upload to GitHub root:
- app.py
- requirements.txt
- runtime.txt
- README.txt

Streamlit Secret required:
SUPABASE_DB_URL = "your Supabase connection string"

What clients can do:
- View available products
- Add multiple items to an order
- Enter name, mobile number, delivery/pickup notes, and preferred payment method
- Submit an order
- Receive an order number

What admin/staff can do:
- Login as usual
- Open Client Orders section
- View new and pending orders
- Update order status: New, Confirmed, Ready, Delivered, Cancelled
- Convert a confirmed order to a paid sale
- When converted, stock reduces and sales records are created

Important:
- Client order placement does NOT reduce stock immediately.
- Stock only reduces when admin converts the order to a sale.
- The app auto-creates the required Supabase tables on first run.
