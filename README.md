# 🩸 iDonate – Blood Donation Management PWA

**iDonate** is a Progressive Web Application (PWA) that provides a mobile-friendly experience, allowing users to access it like a regular app on their smartphones. It aims to make it easier and faster for people who need blood to find and connect with donors through a convenient and user-friendly platform.

🌐 **Live Application:** [https://idonateconnect.vercel.app](https://idonateconnect.vercel.app)

## ✨ Key Features

- **User Authentication:** Secure registration, email verification, login, and profile management.
- **Blood Requests:** Create blood requests with patient details, required blood group, urgency, and hospital information.
- **Donor Matching:** Find compatible donors based on blood group compatibility (A+, A-, B+, B-, AB+, AB-, O+, O-).
- **Request Management:** View active blood requests and accept requests as a donor.
- **Location-Based Discovery:** Find nearby donors, view their availability, and check distances.
- **Map Navigation:** View hospital locations on an interactive map and get driving directions.
- **Push Notifications:** Receive notifications about relevant blood requests.
- **WhatsApp Sharing:** Share blood requests easily through WhatsApp.
- **Progressive Web App:** Installable on supported devices, with a responsive interface and service worker-based caching.

## 📸 Application Screenshots

![Home Page](screenshots/idonate.png)
![Registration](screenshots/registration.png)
![Login](screenshots/login.png)
![Email Verification](screenshots/email_verify.png)
![Dashboard](screenshots/dashboard.png)
![Blood Request Creation](screenshots/blood_creation.png)
![Available Requests](screenshots/available_requests.png)
![Accepted Requests](screenshots/accepted_requests.png)
![Contact Donor](screenshots/contact_donor.png)
![Map Navigation](screenshots/navigation.png)
![Notifications](screenshots/notification.png)
![Profile](screenshots/profile.png)

## 🏗️ System Architecture

The application follows a frontend-backend architecture.

```text
          User
           |
           v
   Frontend (PWA)
   HTML, CSS, JavaScript
           |
           v
      FastAPI Backend
           |
           v
      MongoDB Atlas
           |
           +------------------+
           |                  |
           v                  v
   Firebase Cloud       External Services
   Messaging (FCM)      Brevo, Maps & Routing
```

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Progressive Web App | Service Workers, Web App Manifest |
| Backend | Python, FastAPI |
| Database | MongoDB Atlas |
| Authentication | JWT |
| Push Notifications | Firebase Cloud Messaging (FCM) |
| Email Verification | Brevo |
| Interactive Maps | Leaflet, OpenStreetMap |
| Geocoding | Nominatim |
| Routing | OSRM |
| Deployment | Vercel, Render |

## 🔄 Application Workflow

1. Users register and verify their email address.
2. After logging in, they can create blood requests or explore available requests.
3. Donors can view compatible blood requests and accept requests as a donor.
4. Requesters can contact donors who have accepted their requests.
5. Location-based features help users discover nearby donors and navigate to hospital locations.
6. Push notifications alert users about relevant blood requests.
7. Users can also share requests through WhatsApp.

## 🚀 Deployment

| Component | Platform |
|---|---|
| Frontend | [Vercel](https://idonateconnect.vercel.app) |
| Backend API | [Render](https://idonate-backend-hy7w.onrender.com) |
| Database | MongoDB Atlas |

## 🎯 Project Goal

To make blood donor discovery more accessible and reduce the time taken to connect people in need of blood with suitable donors.

## 👩‍💻 Author

Bhavadharini P

B.Tech – Artificial Intelligence and Data Science