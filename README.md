# Automated-email-sender
This project is a simple automated email sender built with Python. It allows you to send predefined messages to specified recipients using Gmail’s SMTP server

---

## ✨ Features
- Send automated emails with a custom subject and body  
- Secure login using Gmail App Passwords  
- Supports plain text messages  
- Lightweight and easy to set up  

---

## ⚙️ How It Works
1. Configure your sender Gmail ID and [generate an App Password](https://support.google.com/accounts/answer/185833).  
2. Update the script with:
   - `sender_email` → Your Gmail address  
   - `receiver_email` → Recipient’s email address  
   - `app_password` → Your Gmail app password  
   - `subject` & `body` → Your custom message  
3. Run the script, and the email will be sent instantly.  

---

## 🛠️ Tech Stack
- **Python 3**  
- **smtplib** (SMTP protocol for sending emails)  
- **email.mime** (to format email content)  

---

## 🚀 Usage
Clone the repository and run:  
```bash
python email_sender.py
