 # CubeMe - Book Meeting Room

The idea for the app is to give a possibility to book a meeting room in the company you work, based on a unique code for your company, you would be able to book a room.



## Audience

The audience is focused on works from companies, without considering the size, so would give the ability to each person who works in the companies to book a room without a third party, given the flexibility to arrange and schedule they on meetings.


## Experience

The app is made for a user when want to book a meeting room in his company, so he sees the available rooms right away or can schedule one in the time is needed. Another way to use is creating a room, so a user will do a registration to create room, and will generate a unique code to share with others want to book the meeting rooms.


- Create a room with a unique code company
- Book room right now button
- Schedule a room
- See your appointments with a room already scheduled 

# Technical

## Models

User  
  Appointments

Company  
  Rooms  
  User

Room  
  Schedule/Agenda  
  Amenities

Booking  
  Room  
  User

## Views

Login - Login page, will enter with email and password

Sign Up - Create a new user with email and password

Choose the Role - Here will choose to Create a Room or Book Room

Company register - If you create Rooms for the first time, will show up List of rooms - Show all the rooms create

CRUD Room - Here will be possible to Create new Room and Edit the rooms (delete)

Book Room Page - Here will show up information about the user, a button to book a room right away if available any, list of appointments and a place to schedule room

Schedule Room - This view is possible to search for rooms and time is available

CRUD Book Room - Here the user can cancel the book, try extending the time, and check-in the room


## Controllers

LoginViewController
CompanyViewController
RoomViewController/RoomCellUserViewController
ScheduleViewController
BookRoomViewController


## Other

HelpersExtensionsServices


# Weekly Milestone

## Week 4 - Usable Build

- Devise user flow
- Identify
  - Storyboard elements
  - View Controllers
  - Data Models
  - Imports & Helper files 

### **#3 main bullet features**

1. Create a room with unique code

2. Book Meeting Room

3. See schedule meeting rooms

## Week 5 - Next Step - Features

### **#3 main bullet features**

1. Make the schedule meeting room be fully working

2. Imoprove unique code

3. Fix bugs

## Week 6 - Polish

- Resolve known bugs

- Update application based on user feedback