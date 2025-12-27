# 🏫 CampusMart – College Marketplace Web Application

CampusMart is a college-exclusive online marketplace that allows students to buy and sell products within their campus.  
Access to the platform is restricted to authenticated college students using their official college email IDs, ensuring a secure and trusted campus-only environment.

🔗 **Live Demo:** https://campusmart-0f6h.onrender.com/

---

## 📌 Features

- 🔐 **College Email Authentication**
  - Only students with valid college email IDs can register and log in
  - Prevents access from non-college users

- 🏫 **College-wise Marketplace**
  - Platform is customized for each college using email domain
  - Students can view and interact with listings from their own campus only

- 📦 **Product Management (CRUD)**
  - Add new product listings
  - Edit and update existing listings
  - Delete product listings
  - Manage product availability

- 📝 **Comprehensive Product Details**
  - Product Name
  - Description
  - Price
  - Availability Status
  - Owner Name
  - Contact Information
  - Product Image

- 🖼️ **Image Upload Support**
  - Upload and display images for product listings

- 🔒 **Authorization & Access Control**
  - Only logged-in users can add products
  - Users can edit or delete only their own listings

---

## 🛠️ Tech Stack

### Frontend
- HTML5
- CSS3
- JavaScript (ES6)
- Bootstrap 5

### Backend / Services
- Firebase Authentication
- Firebase Firestore Database
- Firebase Storage

### Deployment
- Render

---

## 🚀 Getting Started

### 1️. Clone the Repository
```bash
git clone https://github.com/bhartidhotre/Campusmart-Web-App.git
```
### 2. Navigate to Project Folder
```bash
cd CampusMart
```
### 3. Firebase Setup
- Create a project in Firebase Console
- Enable:
  - Email/Password Authentication
  - Firestore Database
  -Firebase Storage
- Add your Firebase configuration to firebase.js

### 4. Run the Application
- Open index.html in a browser
- (or use Live Server extension in VS Code)

---
## 🔐 Authentication Logic
- Only college email IDs are allowed (example: @college.edu)
- Email domain determines:
  - College identity
  - Access to campus-specific product listings

---

## 🔐 Configuration Notice

Firebase configuration values in this repository are intentionally replaced with placeholders.
The live application uses a separate private repository with environment-specific configuration.

---

## 🎯 Use Case

CampusMart is designed to simplify buying and selling within a college campus while ensuring safety, affordability, and convenience.

- 👨‍🎓 **Seniors Selling to Juniors**
  - Seniors can sell used items such as books, electronics, furniture, or accessories.
  - Helps seniors earn money from items they no longer need.

- 📚 **Juniors Buying at Lower Cost**
  - Juniors can purchase items at affordable prices compared to new products.
  - Saves money, especially for academic essentials.

- 🏫 **Campus-Only Marketplace**
  - Transactions happen within the same college campus.
  - Reduces travel distance and saves time and effort.

- 🔐 **Secure & Trusted Platform**
  - Accessible only to authenticated college students using official college email IDs.
  - Prevents outsiders and ensures a safe student-to-student marketplace.

- ⏱️ **Time & Effort Efficient**
  - No need to search external platforms.
  - Faster communication and product exchange within campus.

Overall, CampusMart creates a **cost-effective, secure, and efficient campus marketplace** benefiting both juniors and seniors.

---

## 📈 Future Enhancements

- 🔍 Advanced search and filtering
- 💬 Real-time chat between buyers and sellers
- ⭐ Ratings and reviews system
- 📱 Improved mobile responsiveness
- 🔔 Notifications for new listings

---

## 👩‍💻 Author

**Bharti Dhotre**
Full-Stack Web Developer

- GitHub: https://github.com/bhartidhotre
- LinkedIn: https://www.linkedin.com/in/bharti-dhotre
