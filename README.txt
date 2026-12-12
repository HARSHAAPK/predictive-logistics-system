PREDICTIVE LOGISTICS & FORWARD SUPPLY CHAIN (frontend prototype)
Run: open index.html in a browser (needs internet once for the Bootstrap, icon and font CDNs).
Or: python -m http.server 8000  then open http://localhost:8000
Demo logins:  User  -> user / User@123    Admin -> admin / Admin@123
Users order items (stock drops, ETA and a bill with 5% GST + Rs 50 delivery are shown). Admin sets unit prices.
Data lives in browser localStorage. Passwords are stored as a demo-only hash, which is NOT secure.
Production needs a secure backend, proper password hashing (bcrypt/argon2) and a database.
