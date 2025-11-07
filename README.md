#  Cinema Ticket System

## Description

A complete **ASP.NET Core MVC application** for online cinema ticket booking system. This project allows users to register, browse movie screenings, and reserve cinema seats. Administrators can manage movies, screenings, and user accounts.

This is a university project for the **Graphical User Interfaces (EGUI)** course at **Warsaw University of Technology**.

**Features:**
-  User registration and authentication with password
-  Browse available movie screenings
-  Interactive cinema seat reservation system
-  Manage and cancel reservations
-  Admin: Create, edit, and delete screenings
-  Admin: Manage user accounts and permissions
-  Session-based user tracking
-  Database constraints to prevent double-booking



## Technology Stack

| Component | Technology |
|-----------|-----------|
| **Backend** | ASP.NET Core 9.0 MVC (C#) |
| **Database** | MSSQL Server 2022 (Docker) |
| **Frontend** | Razor Views, HTML5, CSS3 |
| **Styling** | Bootstrap 5 |
| **ORM** | Entity Framework Core |
| **Pattern** | MVC (Model-View-Controller) |



## Installation

### Prerequisites
- .NET 9.0 SDK or later
- Docker & Docker Compose
- Mac/Windows/Linux

### Setup Steps

**1. Clone the repository**
```bash
git clone https://gitlab-stud.elka.pw.edu.pl/25z-egui/mvc/25Z-EGUI-MVC-Firde-Biniyam.git
cd CinemaTicketSystem/src/CinemaTicketSystem
```

**2. Start MSSQL Database with Docker**
```bash
cd ../..
docker-compose up -d
```

**3. Create/Update Database**
```bash
cd src/CinemaTicketSystem

dotnet ef database update
```

**4. Run the Application**

```bash
dotnet run
```

**5. Open in Browser**
```
http://localhost:5000
```



## Usage

### Default Admin Login
```
Name: Admin
Surname: User
Password: admin123
```

### User Features

**1. Register**
- Create new account with name, surname, phone, and password
- Auto-login after registration

**2. Browse Screenings**
- View all available movies with showtimes
- See cinema location and capacity

**3. Reserve Seats**
- Click on "View Seats" to see cinema layout
- Click on green available seat to reserve
- Click on reserved seat again to cancel

**4. Manage Reservations**
- View "My Reservations" to see all bookings
- Cancel unwanted reservations anytime

### Admin Features

**1. Manage Users**
- View all registered users
- Edit user information
- Make users admin (they must re-login to see admin features)
- Delete user accounts

**2. Manage Screenings**
- Create new movie screenings with film title, date/time, and cinema
- Edit screening details
- Delete screenings (auto-deletes all related reservations)

**3. View System Data**
- Monitor user registrations
- Track movie screenings
- See reservation statistics



## Project Structure

```
CinemaTicketSystem/
│
├── src/
│   └── CinemaTicketSystem/
│       ├── Controllers/              # Business logic layer
│       │   ├── HomeController.cs
│       │   ├── UsersController.cs
│       │   ├── ScreeningsController.cs
│       │   └── ReservationsController.cs
│       │
│       ├── Models/                   # Data structure (ORM)
│       │   ├── User.cs
│       │   ├── Cinema.cs
│       │   ├── Screening.cs
│       │   └── Reservation.cs
│       │
│       ├── Views/                    # User interface
│       │   ├── Home/
│       │   ├── Users/
│       │   ├── Screenings/
│       │   └── Reservations/
│       │
│       ├── Data/                     # Database context (ORM)
│       │   └── ApplicationDbContext.cs
│       │
│       ├── Migrations/               # Database schema versions
│       ├── wwwroot/                  # Static files (CSS, JS, images)
│       ├── Program.cs                # Application startup
│       └── appsettings.json          # Configuration
│
├── docker-compose.yml                # Docker database setup
└── README.md                          # This file
```


## Database Schema

### Users Table
| Column | Type | Description |
|--------|------|------------|
| UserId | int | Primary Key |
| Name | varchar(50) | First name |
| Surname | varchar(50) | Last name |
| PhoneNumber | varchar(20) | Phone number (E.164 format) |
| Password | varchar(255) | Encrypted password (min 6 chars) |
| IsAdmin | bit | Admin flag (0=user, 1=admin) |

### Cinemas Table
| Column | Type | Description |
|--------|------|------------|
| CinemaId | int | Primary Key |
| Name | varchar(100) | Cinema name |
| Rows | int | Number of rows (1-50) |
| SeatsPerRow | int | Seats per row (1-100) |

### Screenings Table
| Column | Type | Description |
|--------|------|------------|
| ScreeningId | int | Primary Key |
| FilmTitle | varchar(100) | Movie title |
| ScreeningDateTime | datetime | When movie plays |
| CinemaId | int | Foreign Key to Cinemas |

### Reservations Table
| Column | Type | Description |
|--------|------|------------|
| ReservationId | int | Primary Key |
| UserId | int | Foreign Key to Users |
| ScreeningId | int | Foreign Key to Screenings |
| Row | int | Seat row (1-50) |
| SeatNumber | int | Seat number (1-100) |
| ReservationTime | datetime | When booked |

**Unique Constraint:** One seat can only be booked once per screening (prevents double-booking)



## Architecture: MVC Pattern

### Model
- Defines data structure (User, Cinema, Screening, Reservation)
- Entity Framework Core (ORM) maps classes to database tables
- Validation rules on each model

### View
- Razor templates (`.cshtml` files)
- Displays data using `@Model`
- Bootstrap 5 for responsive design
- HTML forms to submit user input

### Controller
- Receives HTTP requests
- Uses ORM to query/modify database
- Processes business logic
- Returns views with data or redirects

**Flow:**
```
User Request
    ↓
Routing (Program.cs)
    ↓
Controller (business logic)
    ↓
ORM (Entity Framework)
    ↓
Database
    ↓
Controller processes response
    ↓
View renders HTML
    ↓
Browser displays
```


## Key Features Explained

### 1. Authentication & Sessions
- Password-based login (not just selection)
- Session management to remember logged-in users
- Authorization checks for admin features

### 2. ORM (Object-Relational Mapping)
- Entity Framework Core translates C# code to SQL
- No raw SQL needed
- Type-safe database queries
- Example:
```csharp
var users = _context.Users.Where(u => u.IsAdmin == true).ToListAsync();
// Automatically becomes: SELECT * FROM Users WHERE IsAdmin = 1;
```

### 3. Seat Reservation System
- Dynamic cinema layout (grid of seats)
- Real-time availability check
- Unique constraint prevents overbooking
- User can click seat to reserve/cancel

### 4. Admin Dashboard
- Manage users (CRUD operations)
- Manage screenings (CRUD operations)
- View system statistics



## Technical Implementation

### Entity Framework Core (ORM)
The project uses Entity Framework Core for database operations:

```csharp
// Get all users
var users = await _context.Users.ToListAsync();

// Find specific user
var user = await _context.Users.FindAsync(id);

// Add new user
_context.Add(newUser);
await _context.SaveChangesAsync();

// Delete user
_context.Users.Remove(user);
await _context.SaveChangesAsync();
```

### Database Migrations
Track database schema changes:
```bash
dotnet ef migrations add MigrationName
dotnet ef database update
```

### Session Management
Remember logged-in users:
```csharp
HttpContext.Session.SetInt32("UserId", user.UserId);
HttpContext.Session.SetString("UserName", user.Name);
HttpContext.Session.SetInt32("IsAdmin", user.IsAdmin ? 1 : 0);
```



## Testing

### Test User Workflows

**1. User Registration & Login**
- Register new account
- Login with credentials
- Verify session is set
- Logout clears session

**2. Browse & Reserve**
- View screenings list
- Click "View Seats"
- Reserve a seat
- See confirmation

**3. Admin Features**
- Login as admin (Admin/User/admin123)
- Create new screening
- Edit screening
- Delete screening
- Manage users

**4. Conflict Handling**
- Two users try to book same seat
- First succeeds, second gets error
- Database constraint prevents duplicates



## Course Requirements

**Course:** Graphical User Interfaces (EGUI)  
**University:** Warsaw University of Technology  
**Year:** 2025Z  
**Task:** Cinema Ticket Purchasing System in ASP.NET MVC

### Tasks Completed

#### Task 1: User Management & System Setup ✅
- [x] User registration system
- [x] User profile editing
- [x] Admin authentication
- [x] Fixed cinema list (3 pre-loaded cinemas)
- [x] Session-based user tracking

#### Task 2: Screening & Reservation System ✅
- [x] Create/Edit/Delete screenings
- [x] Cinema layout display with seat visualization
- [x] Interactive seat reservation (x,y coordinates)
- [x] Cancel/release seats
- [x] Conflict handling (unique constraint prevents double-booking)
- [x] Display occupied seats
- [x] Concurrency handling with database constraints



## Authors

**Developer:** Biniyam Firde  
**Project:** Cinema Ticket System  
**Date:** October 2025

## License

MIT License - This project is open source and available for educational use.


## Support

For issues or questions:
1. Check the project structure and documentation
2. Review the code comments
3. Contact the course instructor
4. Create an issue on GitLab



## Roadmap

**Future Enhancements (Not Implemented):**
- [ ] Payment integration
- [ ] Email notifications
- [ ] User ratings/reviews
- [ ] Advanced search and filtering
- [ ] API for mobile app
- [ ] Real-time seat updates (WebSocket)
- [ ] Bulk ticket booking
- [ ] VIP seat pricing



## Getting Started with Development

### Add Files
```bash
cd CinemaTicketSystem
git add .
git commit -m "Your message"
git push origin main
```

### Update Database
```bash
cd src/CinemaTicketSystem
dotnet ef migrations add YourMigration
dotnet ef database update
```

### Run Tests
```bash
dotnet run
# Visit http://localhost:5000
```



**Project Status:** (In progress) - All required features implemented and tested.

For questions about the implementation, see the study guide in `/docs` folder.
