# Paper Trail Books – Online Bookstore on AWS

**Team:** Tamyris Guedes (15740) · Lindsay Kuilagi (14900)

---

## Summary

Paper Trail Books still relies on manual, paper-based processes for sales, stock and customer records, and cannot sell outside store hours. With this application we want to give the bookshop one online system where customers can buy books at any time and staff can manage the catalogue from any browser. Its purpose is to automate the core tasks of the shop: customer registration and login, book search, a shopping cart with checkout, and an Admin Dashboard to add, edit and delete books, all connected to one central database in the cloud. It serves two groups: Paper Trail Books' customers, who shop online, and its staff, who administer the catalogue. The application collects customers' names, emails, passwords and roles, the book catalogue (title, author, category, price and stock), cart items and orders (customer, total and date); it does not collect any payment card data. The user base is located in Australia. The application currently runs in the AWS us-east-1 Region because the AWS Academy Learner Lab only allows that Region, but a production version would be hosted in ap-southeast-2 (Sydney), closer to its users.

---

## Instructions

### Steps to run and use the application
**Run on AWS (EC2, Amazon Linux 2023):**
```bash
sudo dnf install -y git python3-pip mariadb105-server
sudo systemctl enable --now mariadb
git clone -b Changes-by-Tamy https://github.com/Milakynn/CC-Paper-Trail-Books-Project-Bookstore-26T3.git
cd CC-Paper-Trail-Books-Project-Bookstore-26T3
sudo mysql < database/schema.sql            # then create the DB user used in backend/app.py
pip3 install --user -r backend/requirements.txt
(cd backend && nohup python3 -m gunicorn -b 0.0.0.0:5000 app:app > ~/backend.log 2>&1 &)
# set API_URL on line 3 of frontend/app.js to http://<EC2 public IP>:5000
(cd frontend && sudo nohup python3 -m http.server 80 > ~/frontend.log 2>&1 &)
```
**Use:** open `http://<EC2 public IP>/` → **Register** → **Login** → **Books** (search, Add to Cart) → **Cart** → **Proceed to Checkout**. Administrators use **Admin** to add, edit or delete books.

### Application requirements
Python 3.9, Flask 3.1, Flask-Cors, Gunicorn, mysql-connector-python, MariaDB 10.5, HTML/CSS/JavaScript. AWS: VPC, EC2 and a security group allowing ports 80, 5000 and 22.

### System requirements
- **Users:** any modern browser (Chrome, Edge, Firefox, Safari) with JavaScript enabled and an internet connection.
- **Server:** EC2 t3.micro, Amazon Linux 2023, 8 GiB storage, public IPv4 address.

### Additional instructions
- Each email can be registered only once.
- To create an administrator, register an account and run: `sudo mysql -e "UPDATE paper_trail_books.users SET role='admin' WHERE email='<email>';"`, then log in again.
- The EC2 public IP changes when the lab restarts: update `API_URL` in `frontend/app.js` and start the backend and frontend again.

### Helpful tips
- Use **http://**, not https.
- No books showing? Press **Ctrl+F5** and check `API_URL` in `frontend/app.js`.
- "Admin access only"? Log out and log in again.
- Backend errors are logged in `~/backend.log`.
