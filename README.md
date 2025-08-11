# Job Portal

A full-stack job portal application for job seekers and employers.

## Features
- User authentication and authorization
- Job posting and application
- Company and talent profiles
- Notification system
- Responsive frontend with React and Tailwind CSS
- Backend API with Java (Spring Boot)

## Technologies Used
- Frontend: React, TypeScript, Tailwind CSS
- Backend: Java, Spring Boot
- Database: (add your DB here)
- Docker support

## Getting Started

### Prerequisites
- Node.js & npm
- Java & Maven
- Docker (optional)

### Frontend Setup
```bash
cd frontend
npm install
npm start
```

### Backend Setup
```bash
cd backend
./mvnw spring-boot:run
```

### Docker (optional)
```bash
cd backend
docker build -t job-portal-backend .
docker run -p 8080:8080 job-portal-backend
```

## Folder Structure
- `frontend/` - React frontend
- `backend/` - Spring Boot backend

## Contributing
Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

## License
MIT