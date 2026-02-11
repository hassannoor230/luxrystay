# LUXSTAY - Premium Hotel Booking Platform

A full-stack luxury hotel booking web application with admin dashboard, Google OAuth authentication, and comprehensive room management.

## 🌟 Features

### User Features
- ✨ **Beautiful Hero Slider** with featured room showcase
- 🔍 **Advanced Room Filtering** by price, type, guests, and dates
- 🏨 **Detailed Room Information** with image galleries and amenities
- 📅 **Easy Booking System** with check-in/check-out selection
- 💳 **Secure Payment Integration** with Stripe
- 📱 **Responsive Design** - Works seamlessly on mobile and desktop
- 🔐 **Google OAuth Login** for quick and secure authentication
- 📋 **Booking Management** - View, track, and manage all bookings

### Admin Features
- 📊 **Comprehensive Dashboard** with real-time statistics
- 🏨 **Room Management** - Add, edit, and delete rooms
- 👥 **User Management** - Manage all registered users
- 📅 **Booking Management** - Monitor and update booking statuses
- 💰 **Payment Tracking** - Track all transactions and revenue
- 📈 **Analytics** - View occupancy rates and revenue trends

## 🛠️ Tech Stack

### Frontend
- **React** 18.2.0
- **Redux Toolkit** for state management
- **React Router DOM** for navigation
- **Tailwind CSS** for styling
- **Axios** for API calls
- **React Slick** for carousels
- **React Hot Toast** for notifications
- **React Icons** for icons
- **Google OAuth** for authentication

### Backend
- **Node.js** with Express.js
- **MongoDB** with Mongoose
- **Passport.js** for authentication
- **Stripe** for payments
- **Cloudinary** for image upload
- **JWT** for token management
- **Bcryptjs** for password hashing

## 📁 Project Structure

```
luxstay/
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── GoogleAuth.jsx
│   │   │   ├── Navigation.jsx
│   │   │   ├── HeroSlider.jsx
│   │   │   ├── RoomCard.jsx
│   │   │   └── RoomFilter.jsx
│   │   ├── pages/
│   │   │   ├── Home.jsx
│   │   │   ├── Rooms.jsx
│   │   │   ├── Booking.jsx
│   │   │   ├── MyBookings.jsx
│   │   │   └── AdminDashboard.jsx
│   │   ├── redux/
│   │   │   ├── store.js
│   │   │   └── slices/
│   │   │       ├── authSlice.js
│   │   │       ├── roomSlice.js
│   │   │       └── bookingSlice.js
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   ├── package.json
│   └── vite.config.js
│
└── backend/
    ├── controllers/
    │   ├── authController.js
    │   ├── roomController.js
    │   ├── bookingController.js
    │   ├── paymentController.js
    │   └── adminController.js
    ├── models/
    │   ├── User.js
    │   ├── Room.js
    │   ├── Booking.js
    │   └── Payment.js
    ├── routes/
    │   ├── authRoutes.js
    │   ├── roomRoutes.js
    │   ├── bookingRoutes.js
    │   ├── paymentRoutes.js
    │   └── adminRoutes.js
    ├── middleware/
    │   ├── auth.js
    │   └── upload.js
    ├── config/
    │   ├── db.js
    │   ├── passport.js
    │   └── cloudinary.js
    ├── utils/
    │   └── sendEmail.js
    ├── server.js
    ├── seed.js
    ├── package.json
    └── .env
```

## 🚀 Quick Start

### Prerequisites
- Node.js (v14+)
- MongoDB Atlas account
- Google OAuth credentials
- Stripe account
- Cloudinary account

### Backend Setup

1. **Install dependencies:**
```bash
cd backend
npm install
```

2. **Configure environment variables** (.env):
```env
PORT=5000
NODE_ENV=development

# Database
MONGO_URI=your_mongodb_uri

# JWT
JWT_SECRET=your_jwt_secret
SESSION_SECRET=your_session_secret

# Client URL
CLIENT_URL=http://localhost:5173

# Google OAuth
GOOGLE_CLIENT_ID=your_client_id
GOOGLE_CLIENT_SECRET=your_client_secret
GOOGLE_CALLBACK_URL=http://localhost:5000/api/auth/google/callback

# Cloudinary
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

# Stripe
STRIPE_SECRET_KEY=your_secret_key
STRIPE_PUBLISHABLE_KEY=your_publishable_key

# Email
EMAIL_USER=your_email
EMAIL_PASS=your_password

# Admin Email
ADMIN_EMAIL=hassannoor2309@gmail.com
```

3. **Seed sample data:**
```bash
node seed.js
```

4. **Start the server:**
```bash
npm run dev
```

The backend will run on `http://localhost:5000`

### Frontend Setup

1. **Install dependencies:**
```bash
cd frontend
npm install
```

2. **Start the development server:**
```bash
npm run dev
```

The frontend will run on `http://localhost:5173`

## 🔐 Authentication

### Google OAuth Login
1. Users click "Login with Google"
2. Google OAuth popup appears
3. User signs in with their Google account
4. System checks if email is admin email
5. Admin users are redirected to `/admin`
6. Regular users are redirected to `/`

### Admin Access
- **Admin Email:** `hassannoor2309@gmail.com`
- When admin logs in (via Google or email), they're automatically taken to the admin dashboard
- Admin dashboard shows at `/admin`

## 📊 Admin Dashboard

The admin can:
- View real-time statistics (total users, rooms, bookings, revenue)
- Add new rooms with images, amenities, and pricing
- Edit existing rooms
- Delete rooms
- View all user bookings
- Update booking statuses
- Manage all registered users
- Track payments and revenue

## 🎯 User Journey

1. **Home Page** - See featured rooms with hero slider
2. **Rooms Page** - Browse all rooms with filters
3. **Room Details** - Select room and choose dates
4. **Booking Page** - Fill in booking details and see pricing breakdown
5. **Payment** - Complete payment via Stripe
6. **Confirmation** - Receive booking confirmation
7. **My Bookings** - View and manage all bookings

## 💡 Key Features Explained

### Room Filtering
- Filter by price range
- Filter by room type (Standard, Deluxe, Suite, etc.)
- Filter by number of guests
- Filter by check-in/check-out dates

### Booking System
- Real-time price calculation
- Tax calculation (18%)
- Special requests support
- Booking status tracking
- Automatic email notifications

### Admin Features
- Dashboard with KPIs
- Bulk room operations
- User management
- Booking approval/rejection
- Revenue analytics

## 📱 Responsive Design

- **Mobile First Approach** - Optimized for all screen sizes
- **Tailwind CSS** - Utility-first CSS framework
- **Flexible Layouts** - Grid and flex-based design
- **Touch-Friendly** - Large buttons and spacing for mobile

## 🔒 Security Features

- JWT-based authentication
- Password hashing with bcryptjs
- CORS enabled
- HTTP-only cookies
- Passport.js integration
- Admin role verification
- Secure payment processing with Stripe

## 📧 Email Notifications

- Booking confirmation emails
- Payment receipts
- Cancellation notifications
- Special promotions

## 🚨 Error Handling

- Comprehensive error messages
- Toast notifications for user feedback
- Try-catch blocks in all async functions
- Proper HTTP status codes

## 🎨 Customization

### Update Colors
Edit `tailwind.config.js` to change the theme colors

### Add More Room Types
Update the Room schema in `models/Room.js`

### Customize Email Templates
Modify `utils/sendEmail.js`

## 📈 Future Enhancements

- [ ] Wishlist functionality
- [ ] User reviews and ratings
- [ ] Real-time room availability
- [ ] Multi-language support
- [ ] Mobile app version
- [ ] Virtual room tours
- [ ] Advanced search filters
- [ ] Loyalty program
- [ ] Promotional codes
- [ ] Chat support

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License.

## 👨‍💻 Author

**Hassan Noor**
- Email: hassannoor2309@gmail.com
- Role: Full Stack Developer

## 📞 Support

For support, email hassannoor2309@gmail.com or open an issue on GitHub.

---

**Happy Booking! 🎉**

Visit our website: [LUXSTAY](http://localhost:5173)
#   l u x s t a y  
 