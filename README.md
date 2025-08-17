# Booking System

**Booking System** is a lightweight and user-friendly web application designed to manage reservations efficiently. Built with PHP, HTML, CSS, and JavaScript, it provides core booking features such as client login, reservation scheduling, notifications, and booking history tracking.

##  Features

-  **User Authentication** – Secure login/signup interface for clients (`Login.html`, `SignUp.html`, `Login.php`, `Signup_m.php`)
-  **Reservation Handling** – Manage table or service bookings with a structured flow (`Reservation_m.php`, `reservation.php`)
-  **Visual Booking Interface** – Responsive HTML/CSS views for selecting schedules and seeing booking layouts (`reservation_page_v.php`, `schedule_v.php`, various CSS stylesheets)
-  **Booking History & Notifications** – Users can review past bookings and receive alerts (`booking_history_v.php`, `notification.html`)
-  **Package Management** – Display and manage special offerings like wedding or anniversary packages with integrated imagery (`WeddingPackageImage.jpg`, `AnniversaryPackageImage.jpg`, related views)

##  Tech Stack

- **PHP** – Server-side logic and backend operations
- **HTML / CSS** – Structured pages with responsive and styled components (`style.css`, `styles.css`, `header.css`, `login.css`, etc.)
- **JavaScript** – Enhances interactivity and user experience
- **Images** – Visually represents special packages and UI elements

##  Getting Started

To deploy or run the application locally:

```bash
# Clone the repository
git clone https://github.com/wallace094/booking-system.git
cd booking-system

# Serve using PHP's built-in server
php -S localhost:8000
