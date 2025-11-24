graph LR
  Browser[Usuario (Navegador)]
  Admin[Administrador]
  Frontend[Frontend estático (HTML/CSS/JS)]
  Backend[API REST - Spring Boot (StudyRoomApplication)]
  AuthService[AuthController]
  RoomService[RoomController]
  ReservationService[ReservationController]
  DB[(Base de datos: H2 / PostgreSQL / MySQL)]

  Browser -->|HTTP GET/POST /login, /rooms, /reservations| Frontend
  Frontend -->|AJAX /fetch /POST| Backend
  Backend -->|CRUD /auth| AuthService
  Backend -->|CRUD /rooms| RoomService
  Backend -->|CRUD /reservations| ReservationService
  AuthService --> DB
  RoomService --> DB
  ReservationService --> DB
  Admin -->|UI Admin /dashboard| Frontend
