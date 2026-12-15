# MultiCloud VM Hub

One place to monitor, control and automate virtual machines across **AWS, Azure and GCP**.

MultiCloud VM Hub brings VMs from all three major cloud providers into a single dashboard, with real-time monitoring, cost tracking, automated snapshots, alerts and rule-based automation.

## Features

- **Multi-cloud support:** manage AWS, Azure and GCP VMs from one dashboard
- **Authentication:** Email/Password, Google OAuth and GitHub OAuth (JWT-based sessions)
- **Real-time monitoring:** CPU, memory, disk and network metrics per VM
- **Cost analysis:** spend tracking and optimization insights per provider
- **Automated snapshots:** scheduled backups with automatic cleanup
- **Configurable alerts:** threshold-based alerts on VM metrics
- **Automation rules:** trigger actions automatically based on conditions
- **Analytics dashboard:** usage and cost trends visualised with charts

## Tech Stack

| Layer | Technologies |
|---|---|
| **Backend (Node.js)** | Node.js, Express, MongoDB, Passport.js, JWT |
| **Backend (C++)** | C++17, CMake, MongoDB C++ driver, custom thread pool |
| **Frontend** | React 18, Vite, Tailwind CSS, Recharts |
| **ML** | Python (model training + prediction API) |

## Installation

Clone the repository and install dependencies:

```bash
git clone https://github.com/dipakkale0804/MultiCloud-VM-Hub.git
cd MultiCloud-VM-Hub

# Backend
cd Backend
npm install
cp .env.example .env
# Edit .env with your credentials

# Frontend
cd ../Frontend
npm install
```

## Configuration

Create a `.env` file in the `Backend` directory with these variables:

```env
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
PORT=5000

# OAuth (optional)
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
GITHUB_CLIENT_ID=your_github_client_id
GITHUB_CLIENT_SECRET=your_github_client_secret

OAUTH_CALLBACK_URL=http://localhost:5000
FRONTEND_URL=http://localhost:3000
```

Cloud provider credentials (AWS, Azure, GCP) are optional. Without them, the app runs on demo data.

## OAuth Setup

**Google OAuth**
- Create credentials at https://console.cloud.google.com/
- Redirect URI: `<your-backend-url>/auth/google/callback`

**GitHub OAuth**
- Create an OAuth App at https://github.com/settings/developers
- Homepage URL: `<your-frontend-url>`
- Callback URL: `<your-backend-url>/auth/github/callback`

## Running

Start the backend:
```bash
cd Backend
npm run dev
```

Start the frontend:
```bash
cd Frontend
npm run dev
```

- Backend: http://localhost:5000
- Frontend: http://localhost:3000

To run the C++ backend alongside the Node.js backend, see [RUNNING_BOTH_BACKENDS.md](RUNNING_BOTH_BACKENDS.md).

## Project Structure

```
Backend/          Node.js API
  - config/       Configuration files
  - models/       Database models
  - routes/       API endpoints
  - services/     Business logic + scheduler
  - middleware/   Auth & validation

Backend_CPP/      High-performance C++ API (thread pool, JWT, MongoDB)

Frontend/
  - src/
    - pages/      Page components
    - components/ Reusable components
    - api/        API client
    - context/    State management

ML/               Dataset generation, model training, prediction API
```

## Main API Routes

```
POST   /api/auth/register
POST   /api/auth/login
GET    /api/auth/me
GET    /auth/google
GET    /auth/github

GET    /api/vms
POST   /api/vms
GET    /api/vms/:id
PUT    /api/vms/:id
DELETE /api/vms/:id

GET    /api/monitoring/dashboard
GET    /api/costs/summary
GET    /api/snapshots
GET    /api/alerts
```

## Scheduled Tasks

Background jobs run automatically:

| Task | Frequency |
|---|---|
| VM monitoring | Every 5 minutes |
| State sync | Every 10 minutes |
| Automated snapshots | Hourly |
| Snapshot cleanup | Daily at 3 AM |
| Cost checks | Daily at 6 AM |

Tasks for unconfigured cloud providers are skipped automatically.

## Troubleshooting

**MongoDB connection fails:** check `MONGODB_URI` in `.env` and your network connectivity.

**OAuth not working:** make sure the callback URLs match exactly in the provider settings.

**Cloud provider errors:** normal if credentials aren't configured. Add credentials only for the providers you use.

## Author

**Dipak Kale**
[GitHub](https://github.com/dipakkale0804) · [LinkedIn](https://linkedin.com/in/dipakkale0804)
