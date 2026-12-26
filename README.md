# AccioDoc – Doctor Appointment Booking System

AccioDoc is a web-based doctor appointment booking platform. Users can explore doctors, view their details, book appointments, and manage their bookings.

## Live Website

[Visit AccioDoc](https://accio-doc.vercel.app/)

## GitHub Repositories

- **Frontend:** [AccioDoc Frontend](https://github.com/farhan-al-shahrier-siam/accio_doc)
- **Backend:** [AccioDoc Backend](https://github.com/farhan-al-shahrier-siam/accio_doc_server)

## Features

- User registration and login with email/password or Google.
- Browse doctors and view their details.
- Search doctors by name.
- View doctor ratings, specialties, experience, and consultation fees.
- Book doctor appointments.
- View, update, and delete appointments from the dashboard.

## Website Navigation

| Page | Description |
|---|---|
| Home | Homepage and featured doctors |
| All Appointment | Browse available doctors |
| Dashboard | Manage appointments |
| Login | Sign in to your account |
| Register | Create a new account |

## How to Book an Appointment

1. Visit the website.
2. Open the All Appointment page.
3. Select a doctor and view their details.
4. Click Book Appointment.
5. Enter your information and select a date and time.
6. Confirm your booking.

## Technology Stack

**Frontend**
- Next.js
- React
- Tailwind CSS
- HeroUI
- Better Auth

**Backend**
- Node.js
- Express.js
- MongoDB
- JOSE

## Database Design

The following ER diagram illustrates the database entities and their relationships in AccioDoc.

<p align="center">
  <img
    src="./ER_Diagram/AccioDoc_ER_Diagram.png"
    alt="AccioDoc Entity Relationship Diagram"
    width="850"
  />
</p>

## Database Collections

- **Users:** Stores user authentication information.
- **Doctors:** Stores doctor profiles and information.
- **Appointments:** Stores patient and appointment details.

## Architecture Diagrams

### Client Architecture Diagram

Overview of the `accio_doc` Next.js frontend, including discovery and presentation, appointment workflows, identity and access, and data and integrations.

<p align="center">
  <img
    src="./ER_Diagram/farhan-al-shahrier-siam-accio_doc-diagram.png"
    alt="AccioDoc Client Architecture Diagram"
    width="850"
  />
</p>

### Server Architecture Diagram

Overview of the `accio_doc_server` Express API, including HTTP routes, JWT verification via the client JWKS endpoint, and access to the Doctors and Appointments collections.

<p align="center">
  <img
    src="./ER_Diagram/farhan-al-shahrier-siam-accio_doc_server-diagram.png"
    alt="AccioDoc Server Architecture Diagram"
    width="850"
  />
</p>

## Application Flow

1. The frontend requests doctor information from the backend.
2. The backend retrieves information from MongoDB.
3. Users log in and book appointments.
4. Appointment information is saved in MongoDB.
5. Users can manage their appointments through the dashboard.

---

**Developed as a Doctor Appointment Booking System project.**
