# 🐾 Pet Adoption and Rescue Management System

## 📌 Project Overview
This project demonstrates how a **well-structured relational database system** can significantly improve the efficiency and impact of animal shelter management. It focuses on organizing animal data, tracking adoptions, managing medical records, and recognizing volunteer contributions through carefully designed tables and advanced SQL queries.

---

## 🧩 ER Diagram – System Blueprint
The ER diagram forms the foundation of the system, defining relationships between animals, adopters, volunteers, medical records, rescues, and adoptions for seamless data flow and integrity.

---

## 🗂️ Core Database Tables

### 🐶 ANIMALS Table – Centralizing Pet Information
Stores essential animal details such as:
- Name, species, breed, age, gender
- Current status (Available, Adopted, Under Treatment)

Helps track each animal’s journey from rescue to adoption.

---

### 🏥 MEDICAL_RECORDS Table – Ensuring Pet Health
Maintains medical history including:
- Treatment dates
- Diagnoses
- Prescribed treatment
- Assigned veterinarian

Crucial for ongoing care and informed adoption decisions.

---

### 👨‍👩‍👧 ADOPTERS Table – Connecting Pets with Families
Contains adopter information:
- Full name
- Email (unique)
- Phone number
- Address

Ensures reliable communication and secure adoption processes.

---

### 🏡 ADOPTIONS Table – Tracking New Beginnings
Records adoption events:
- Animal ID
- Adopter ID
- Adoption date

Links animals to adopters and preserves adoption history.

---

### 🤝 VOLUNTEERS Table – The Heart of Operations
Tracks volunteers with:
- Name and contact details
- Join date
- Status (Active / Inactive)

Helps manage and recognize community involvement.

---

## 🔎 Advanced SQL Queries & Insights

### 1️⃣ Animals Never Adopted
Identifies animals needing special attention by excluding adopted ones.

### 2️⃣ First-Time Adopters
Uses `GROUP BY` and `HAVING` to identify adopters with exactly one adoption.

### 3️⃣ Animals with Highest Medical Treatments
A correlated subquery highlights animals requiring the most medical care.

### 4️⃣ Volunteers Involved in Rescues
Recognizes volunteers who directly rescued animals.

### 5️⃣ Most Frequently Rescued Species
Analyzes rescue patterns to identify the most rescued species.

---

## 🔗 JOIN-Based Relationship Analysis

### 🐕 Adopted Animals & Their New Families
Maps adopted pets to adopters with adoption dates.

### 🩺 Medical History with Rescue Locations
Links health records with rescue locations to identify trends.

### 🚑 Rescues with Volunteer Status
Uses `LEFT JOIN` to include all rescues, even if volunteer data is missing.

### 🧑‍🤝‍🧑 Adopters Ranked by Adoption Count
Highlights highly engaged community members.

### 📅 Recent Rescues with Complete Details
Combines animal, rescue, volunteer, and medical details into one comprehensive view.

---

## 🎯 Key Learning Outcomes
- Relational database design
- Use of subqueries & joins
- Real-world data modeling
- Analytical thinking with SQL
- Translating operational data into actionable insights

---

## 🛠️ Technologies Used
- SQL
- Relational Database Design
- ER Modeling

---

## 👤 Prepared By
**Karan Saun**  

