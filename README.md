# Week 6 - N-Tier Architecture Task Board

A full-stack task management application demonstrating N-tier architecture principles with PostgreSQL, Node.js/Express, and Nginx reverse proxy deployed on a virtual machine.

## 🏗️ Architecture

This project implements a classic **3-tier architecture**:

- **Presentation Layer** (`controllers/`) - HTTP request/response handling
- **Business Logic Layer** (`services/`) - Application logic and validation
- **Data Access Layer** (`repositories/`) - Database operations

Additional layers include routing, middleware, and database configuration for separation of concerns.

## 🚀 Features

- ✅ Create, Read, Update, Delete (CRUD) tasks
- ✅ Task status management (pending/completed)
- ✅ RESTful API design
- ✅ Input validation and error handling
- ✅ Nginx reverse proxy configuration
- ✅ PostgreSQL database integration
- ✅ Responsive frontend interface

## 📋 Prerequisites

- Virtual Machine (Ubuntu/Debian recommended)
- Node.js (v14 or higher)
- PostgreSQL (v12 or higher)
- Nginx
- Git

## 🛠️ Installation

### 1. Clone the Repository

```bash
git clone <repository-url>
cd week6-ntier
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Database Setup

```bash
# Create PostgreSQL database and user
sudo -u postgres psql

CREATE DATABASE taskboard;
CREATE USER taskuser WITH PASSWORD 'your_password';
GRANT ALL PRIVILEGES ON DATABASE taskboard TO taskuser;
\q

# Initialize database schema
psql -U taskuser -d taskboard -f database/init.sql
```

### 4. Environment Configuration

```bash
# Copy example environment file
cp .env.example .env

# Edit .env with your configuration
nano .env
```

Required environment variables:
```
DB_HOST=localhost
DB_PORT=5432
DB_NAME=taskboard
DB_USER=taskuser
DB_PASSWORD=your_password
PORT=3000
NODE_ENV=production
```

### 5. Nginx Configuration

```bash
# Copy nginx configuration
sudo cp nginx/taskboard.conf /etc/nginx/sites-available/
sudo ln -s /etc/nginx/sites-available/taskboard.conf /etc/nginx/sites-enabled/

# Test and reload nginx
sudo nginx -t
sudo systemctl reload nginx
```

### 6. Automated Setup (Optional)

Run the automated setup script:

```bash
chmod +x scripts/setup.sh
./scripts/setup.sh
```

## 🎯 Usage

### Start the Application

**Manual start:**
```bash
node server.js
```

**Using the start script:**
```bash
chmod +x scripts/start-all.sh
./scripts/start-all.sh
```

**Production with PM2:**
```bash
npm install -g pm2
pm2 start server.js --name taskboard
pm2 save
pm2 startup
```

### Access the Application

- **Frontend**: http://your-vm-ip (via Nginx)
- **API Direct**: http://your-vm-ip:3000
- **Health Check**: http://your-vm-ip:3000/health

## 📡 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/tasks` | Get all tasks |
| GET | `/api/tasks/:id` | Get task by ID |
| POST | `/api/tasks` | Create new task |
| PUT | `/api/tasks/:id` | Update task |
| DELETE | `/api/tasks/:id` | Delete task |

### Example Requests

**Create Task:**
```bash
curl -X POST http://localhost:3000/api/tasks \
  -H "Content-Type: application/json" \
  -d '{"title":"Learn N-tier Architecture","description":"Study separation of concerns"}'
```

**Get All Tasks:**
```bash
curl http://localhost:3000/api/tasks
```

**Update Task:**
```bash
curl -X PUT http://localhost:3000/api/tasks/1 \
  -H "Content-Type: application/json" \
  -d '{"status":"completed"}'
```

### Run API Tests

```bash
chmod +x scripts/test-api.sh
./scripts/test-api.sh
```

## 📁 Project Structure

```
├── server.js              # Application entry point & Express setup
├── src/
│   ├── config/            # Database configuration
│   ├── models/            # Data models
│   ├── repositories/      # Data access layer
│   ├── services/          # Business logic layer
│   ├── controllers/       # Presentation layer
│   ├── routes/            # API routing
│   └── middleware/        # Error handling & validation
├── public/                # Static frontend files
├── database/              # SQL schema
├── nginx/                 # Nginx configuration
├── scripts/               # Automation scripts
└── docs/                  # Documentation
```

## 🔧 Development

### Run in Development Mode

```bash
npm install -g nodemon
nodemon server.js
```

### Database Migrations

```bash
# Rerun schema initialization
psql -U taskuser -d taskboard -f database/init.sql
```

### View Logs

```bash
# Application logs (if using PM2)
pm2 logs taskboard

# Nginx logs
sudo tail -f /var/log/nginx/access.log
sudo tail -f /var/log/nginx/error.log
```

## 🧪 Testing

Run the API test script to verify all endpoints:

```bash
./scripts/test-api.sh
```

Expected output: All CRUD operations should return success status codes.

## 🐛 Troubleshooting

**Database Connection Issues:**
```bash
# Check PostgreSQL status
sudo systemctl status postgresql

# Verify database exists
sudo -u postgres psql -l
```

**Port Already in Use:**
```bash
# Find process using port 3000
sudo lsof -i :3000

# Kill process
sudo kill -9 <PID>
```

**Nginx Issues:**
```bash
# Check nginx status
sudo systemctl status nginx

# Test configuration
sudo nginx -t

# View error logs
sudo tail -f /var/log/nginx/error.log
```

## 📚 Documentation

- [ARCHITECTURE.md](docs/ARCHITECTURE.md) - Detailed architecture documentation
- [ANALYSIS.md](docs/ANALYSIS.md) - Project analysis and design decisions

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is created for educational purposes.

## 👥 Authors

- Pran Meedej - Week 6 N-Tier Architecture Assignment

## 🙏 Acknowledgments

- N-tier architecture pattern
- Express.js framework
- PostgreSQL database
- Nginx web server