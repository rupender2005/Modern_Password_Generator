# SecurePass Pro - Enterprise Password Generator SaaS

A full-stack React + Node.js application with UPI payment integration for generating secure passwords.

## 🚀 Features

- **Advanced Password Generation**: Multiple algorithms, custom length, character sets
- **UPI Payment Integration**: Razorpay integration for ₹199 Professional and ₹899 Enterprise plans
- **Role-based Access**: Free, Professional, and Enterprise tiers
- **Modern Tech Stack**: React 18, Node.js, MongoDB, JWT authentication
- **Production Ready**: Docker, tests, deployment configurations

## 📁 Project Structure

```
securepass-pro/
├── client/                 # React frontend
│   ├── src/
│   │   ├── components/     # Reusable components
│   │   ├── pages/         # Page components  
│   │   ├── context/       # React context
│   │   ├── hooks/         # Custom hooks
│   │   └── utils/         # Utility functions
│   ├── package.json
│   └── vite.config.js
├── server/                 # Node.js backend
│   ├── src/
│   │   ├── config/        # Database, Razorpay config
│   │   ├── controllers/   # Route handlers
│   │   ├── middleware/    # Auth, validation middleware
│   │   ├── models/        # MongoDB models
│   │   ├── routes/        # API routes
│   │   └── utils/         # Utility functions
│   ├── index.js
│   └── package.json
├── docker-compose.yml
├── Dockerfile
└── README.md
```

## 🛠️ Installation

1. **Clone the repository**
```bash
git clone <your-repo-url>
cd securepass-pro
```

2. **Install dependencies**
```bash
npm run install-deps
```

3. **Environment Setup**

Copy `.env.example` files and configure:

**Server (.env)**:
```
NODE_ENV=development
PORT=4000
MONGODB_URI=mongodb://localhost:27017/securepass
JWT_SECRET=your-super-secret-jwt-key
RAZORPAY_KEY_ID=rzp_test_your_key_id
RAZORPAY_KEY_SECRET=your_razorpay_secret
RAZORPAY_WEBHOOK_SECRET=your_webhook_secret
EMAIL_FROM=noreply@securepass.com
EMAIL_HOST=smtp.ethereal.email
EMAIL_PORT=587
EMAIL_USER=your_email
EMAIL_PASS=your_password
```

**Client (.env)**:
```
VITE_API_URL=http://localhost:4000/api
VITE_RAZORPAY_KEY_ID=rzp_test_your_key_id
```

4. **Start Development**
```bash
npm run dev
```

## 🐳 Docker Development

```bash
docker-compose up --build
```

## 🧪 Testing

```bash
# Run all tests
npm test

# Server tests only
cd server && npm test

# Client tests only  
cd client && npm test
```

## 🚀 Deployment

### Vercel (Frontend)
```bash
cd client
npm run build
vercel --prod
```

### Render (Backend)
1. Connect your GitHub repository
2. Set environment variables
3. Deploy using the included `Procfile`

### Docker Production
```bash
docker build -t securepass-pro .
docker run -p 4000:4000 securepass-pro
```

## 💳 Payment Integration

### Razorpay Setup

1. **Create Razorpay Account**: [razorpay.com](https://razorpay.com)
2. **Complete KYC**: Business verification required
3. **Get Live Keys**: Replace test keys in environment variables
4. **Configure Webhooks**: Point to `https://yourdomain.com/api/webhooks/razorpay`

### Test Payment Flow

Use these test UPI IDs:
- Success: `success@razorpay`
- Failure: `failure@razorpay`

## 🔐 Security Features

- JWT authentication with refresh tokens
- Password hashing with bcrypt
- Rate limiting
- CORS protection
- Input validation and sanitization
- XSS protection
- SQL injection prevention

## 📊 Analytics & Features

### Free Tier
- 50 passwords per day
- Basic algorithms
- Up to 32 characters
- Community support

### Professional (₹199 one-time)
- 1000 passwords per day
- All algorithms
- Up to 128 characters
- Bulk generation
- Email support
- Lifetime access

### Enterprise (₹899 one-time)
- Unlimited passwords
- Custom algorithms
- Up to 256 characters
- Team management
- Priority support
- API access
- White-label options
- Lifetime access

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests
5. Submit a pull request

## 📝 License

MIT License - see LICENSE file for details

## 🐛 Issues & Support

For issues and support:
1. Check existing GitHub issues
2. Create new issue with details
3. For enterprise support: contact@securepass.com

## 🔧 Development Commands

```bash
# Install all dependencies
npm run install-deps

# Start development servers
npm run dev

# Build for production
npm run build

# Start production server
npm start

# Run tests
npm test

# Lint code
npm run lint

# Format code
npm run format
```

## 🌟 Features Roadmap

- [ ] Mobile app (React Native)
- [ ] Chrome extension
- [ ] Advanced analytics dashboard
- [ ] Multi-language support
- [ ] Dark mode
- [ ] Password breach checking
- [ ] Two-factor authentication
- [ ] API rate limiting dashboard

---

Built with ❤️ using React, Node.js, and modern web technologies.