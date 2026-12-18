# Railway Ticket Booking System

A beginner-friendly Java console application and a simple browser-based demo website for a railway ticket booking process.

## Website Demo

**Live website:** https://markaharigoud25.github.io/Railway-Ticket-Booking-System/

The website uses the same sample train details as the Java project. It lets visitors view the train, enter passenger details, check remaining seats and generate a demo booking ID.

To run it locally, open `index.html` in any modern web browser.

## Java Application Features

- View train details
- Check the number of available seats
- Book a ticket by entering passenger name and age
- Generate a simple booking ID
- Display booking confirmation and remaining seats
- Validate passenger age and handle unavailable seats

## Technologies Used

- Java
- Java Scanner for console input
- HTML, CSS and JavaScript for the website demo

## Requirements

- JDK installed for the Java console application
- Any Java IDE (such as Eclipse) or a terminal
- A modern web browser for the website

## How to Run the Java Application

1. Clone or download this repository.
2. Open the project in your Java IDE.
3. Create or open the file `RailwayTicketBooking.java`.
4. Make sure the public class name is `RailwayTicketBooking`.
5. Compile and run the program.

From a terminal, run:

```bash
javac RailwayTicketBooking.java
java RailwayTicketBooking
```

## Demo Train Details

| Field | Value |
|---|---|
| Train name | Godavari Express |
| Train number | 12727 |
| From | Hyderabad |
| To | Visakhapatnam |
| Demo fare | Rs. 500 |
| Initial available seats | 5 |

These are sample values used by the demo program and website.

## Current Limitations

- This is an educational project, not a live railway reservation service.
- The website stores demo bookings in the browser's local storage only.
- The website does not connect to IRCTC, a railway database or a payment gateway.
- The demo uses one sample train and a fixed fare.
- The Java console application's bookings are stored only while the program is running.

## Future Improvements

- Add multiple trains and routes
- Store passenger and booking details in a database
- Add ticket cancellation
- Add seat selection and booking history
- Improve input validation and user interface

## Author

Marka Hariteja Goud

---

*This project is created for learning and academic demonstration purposes.*
