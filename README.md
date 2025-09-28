# PayLite+ Loans: Developer-Friendly Fintech Platform

A comprehensive mini payment gateway and micro-loans platform built for developers, hackathons, and fintech testing.

## 🚀 Features

### Payment Simulation
- **UPI & Card Payments**: Realistic payment simulation with configurable success rates
- **Transaction History**: Complete transaction tracking with filters and search
- **PDF Invoices**: Downloadable invoices for successful payments
- **Real-time Status**: Success, Failed, and Pending payment statuses

### Micro-Loans System
- **Smart Credit Evaluation**: Auto-approval based on payment history (≥3 successful payments)
- **Loan Range**: ₹10,000 to ₹50,000 with flexible tenure (3-24 months)
- **EMI Calculator**: Automatic EMI calculation with 12% annual interest
- **Repayment Tracking**: Interactive EMI payment simulation

### Developer APIs
```bash
# Payment Endpoints
POST /api/payments          # Create payment
GET  /api/transactions      # Get transaction history
GET  /api/invoice/:txnId    # Generate invoice PDF

# Loan Endpoints
POST /api/loans/apply       # Apply for loan
GET  /api/loans            # Get loan status
POST /api/loans/:id/repay  # Simulate EMI payment
```

### Security & Authentication
- **JWT Authentication**: Secure token-based authentication
- **Role-based Access**: User and Admin roles with different permissions
- **Password Security**: bcrypt hashing for password protection
- **Row Level Security**: Database-level security policies

## 🛠 Tech Stack

- **Frontend**: React + TypeScript + TailwindCSS
- **Backend**: Supabase (PostgreSQL + REST APIs)
- **Authentication**: JWT with bcrypt
- **Charts**: Chart.js for analytics
- **PDF Generation**: jsPDF for invoices
- **Forms**: React Hook Form with Yup validation

## 🎯 Quick Start

### Prerequisites
- Node.js 18+
- Supabase account

### Setup
1. **Clone and Install**
   ```bash
   git clone <repository>
   cd paylite-loans
   npm install
   ```

2. **Database Setup**
   - Create a new Supabase project
   - Click the "Supabase" button in the settings to configure connection
   - The database schema will be created automatically

3. **Run Development Server**
   ```bash
   npm run dev
   ```

### Demo Accounts
- **Admin**: admin@paylite.com / password123
- **User**: user@paylite.com / password123

## 📊 User Flow Demo

1. **Sign Up/Login** → Access dashboard
2. **Make 3 Payments** → Build credit history
3. **Download Invoices** → PDF generation
4. **Apply for Loan** → Auto-approved (≥3 payments)
5. **EMI Repayment** → Simulate loan repayment
6. **Analytics** → View transaction charts

## 🏗 Architecture

```
Frontend (React/TS)
    ↓
Supabase REST API
    ↓
PostgreSQL Database
```

### Database Schema
- **users**: Authentication and profile data
- **transactions**: Payment records and history
- **loans**: Loan applications and status
- **loan_repayments**: EMI payment tracking

## 🎨 UI/UX Features

- **Responsive Design**: Mobile-first approach
- **Modern Interface**: Clean, professional fintech design
- **Interactive Charts**: Real-time transaction analytics
- **Micro-interactions**: Smooth animations and transitions
- **Dark Mode Ready**: Consistent color system

## 🔒 Security Features

- Password hashing with bcrypt
- JWT token authentication
- Row-level security policies
- Input validation and sanitization
- CORS protection

## 📈 Analytics & Reports

- Monthly transaction volume charts
- Transaction status distribution
- Loan repayment progress tracking
- User success metrics

## 🚀 Deployment

The application is ready for deployment on:
- Vercel/Netlify (Frontend)
- Supabase (Backend & Database)

## 🤝 API Integration

Perfect for:
- Hackathon projects
- Fintech prototyping
- Payment testing environments
- Educational purposes
- MVP development

## 📝 Contributing

1. Fork the repository
2. Create feature branch
3. Commit changes
4. Push to branch
5. Create Pull Request

## 📄 License

MIT License - feel free to use for commercial and non-commercial projects.

---

**PayLite+** - Making fintech development accessible and developer-friendly! 🚀