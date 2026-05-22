````markdown
# Postman API Automation Framework

## 📌 Project Overview

This project is a REST API Automation Framework developed using Postman, Newman, Jenkins, and GitHub.

The framework automates API testing for the Restful Booker application and validates API responses using automated test scripts.

The framework supports end-to-end API testing with dynamic booking IDs, token authentication, schema validation, and CI/CD execution using Jenkins.

---

# 🚀 Technologies Used

- Postman
- Newman
- Jenkins
- GitHub
- Node.js
- REST API
- JavaScript

---

# 📂 Project Structure

postman-api-framework/
│
├── Restful_booking.json
├── jenkinsjob1.bat
├── README.md
├── .gitignore
└── reports/

---

# 🌐 API Base URL

https://restful-booker.herokuapp.com

---

# ✅ APIs Automated

The framework includes automation for the following APIs:

1. Create Booking
2. Generate Token
3. Get Booking Details
4. Update Booking Details
5. Partial Update Booking
6. Delete Booking Details
7. Get Booking IDs

---

# ✅ HTTP Methods Used

| Method | Purpose |
|--------|----------|
| GET | Fetch data |
| POST | Create data |
| PUT | Update complete data |
| PATCH | Partial update |
| DELETE | Delete data |

---

# ✅ Collection Execution Order

The requests are executed in the following order:

1. create booking ID's
2. Token generator
3. Get booking details
4. update booking details
5. Partail update booking
6. delete booking details
7. Get booking id's
8. curl request

This order is important because:
- Booking ID is generated dynamically
- Token is generated dynamically
- Other APIs use the generated booking ID and token

---

# ✅ Dynamic Variable Handling

The framework uses dynamic collection variables.

## Booking ID Script

Added inside:
create booking ID's → Tests

```javascript
let response = pm.response.json();

pm.collectionVariables.set("b_id", response.bookingid);

console.log("Booking ID:", response.bookingid);
````

---

# ✅ Token Generation Script

Added inside:
Token generator → Tests

```javascript
let response = pm.response.json();

pm.collectionVariables.set("token", response.token);

console.log("Token:", response.token);
```

---

# ✅ Dynamic URL Usage

The following APIs use dynamic booking ID:

```text
https://restful-booker.herokuapp.com/booking/{{b_id}}
```

Used in:

* Get booking details
* update booking details
* Partail update booking
* delete booking details

---

# ✅ Authorization Handling

PUT, PATCH, and DELETE requests require token authentication.

Headers used:

| KEY    | VALUE           |
| ------ | --------------- |
| Cookie | token={{token}} |

---

# ✅ Validation Performed

The framework validates:

* Status Codes
* Response Body
* Response Time
* JSON Schema
* Headers
* Field Validations

---

# ✅ Sample Automation Scripts

## Status Code Validation

```javascript
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});
```

---

## Response Time Validation

```javascript
pm.test("Response time is less than 500ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(500);
});
```

---

## JSON Schema Validation

```javascript
pm.test("Verify JSON Schema", function () {
    pm.response.to.have.jsonSchema(expectedjsonSchema);
});
```

---

# 🚀 Newman Setup

## Install Node.js

Download and install Node.js:

[https://nodejs.org](https://nodejs.org)

---

# ✅ Verify Node Installation

```bash
node -v
npm -v
```

---

# ✅ Install Newman

```bash
npm install -g newman
```

---

# ✅ Verify Newman Installation

```bash
newman -v
```

---

# 🚀 Running Collection Using Newman

Navigate to project folder:

```bash
cd C:\Manual_Testing\api_testing
```

Run collection:

```bash
newman run Restful_booking.json
```

---

# 🚀 Batch File Setup

File:
jenkinsjob1.bat

```bat
cd C:\Manual_Testing\api_testing

C:\Users\nmaguluri\AppData\Roaming\npm\newman.cmd run Restful_booking.json

pause
```

---

# 🚀 Jenkins Setup

## Step 1: Install Jenkins

Download Jenkins:
[https://www.jenkins.io/download/](https://www.jenkins.io/download/)

---

## Step 2: Open Jenkins

```text
http://localhost:8080
```

---

## Step 3: Create New Job

* Click New Item
* Enter Job Name
* Select Freestyle Project
* Click OK

---

## Step 4: Configure Build Step

Go to:
Build Steps → Execute Windows batch command

Add:

```bat
cd C:\Manual_Testing\api_testing

call jenkinsjob1.bat
```

---

## Step 5: Build Project

Click:
Build Now

---

# ✅ Expected Jenkins Result

```text
Finished: SUCCESS
```

---

# 🚀 GitHub Setup

## Initialize Git

```bash
git init
```

---

## Add Remote Repository

```bash
git remote add origin https://github.com/naari1295/postman-api-framework.git
```

---

## Add Files

```bash
git add .
```

---

## Commit Changes

```bash
git commit -m "Added Postman API framework"
```

---

## Push to GitHub

```bash
git branch -M main
git push -u origin main
```

---

# ✅ .gitignore File

```text
node_modules/
reports/
jenkins/
*.html
```

---

# 🚀 Framework Workflow

Postman
↓
Collection Execution
↓
Newman CLI
↓
Batch File
↓
Jenkins
↓
GitHub Integration
↓
CI/CD Automation

---

# ✅ Features

* Dynamic Booking ID Handling
* Dynamic Token Handling
* End-to-End API Testing
* Automated API Validation
* Newman CLI Execution
* Jenkins Integration
* GitHub Version Control
* CI/CD Support

---

# 📌 Challenges Faced

1. Dynamic booking ID handling
2. Token authentication issues
3. Newman variable handling
4. Jenkins Newman path issue
5. Request execution order issue

---

# ✅ Solutions Implemented

* Used collection variables
* Implemented token generation dynamically
* Reordered requests properly
* Used full Newman path in Jenkins
* Added dynamic request handling

---

# 📌 Author

Maguluri Narayanamma

---

# 📌 GitHub Repository

[https://github.com/naari1295/postman-api-framework](https://github.com/naari1295/postman-api-framework)

```
```
