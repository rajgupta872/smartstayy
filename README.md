# Hotel Management System

A modern, fully client-side hotel management web application with enhanced UI, featuring room bookings, restaurant services, and a beautiful user interface. This project is ready for deployment on any static hosting platform.

## ✨ Features

### Core Functionality
- **Hotel Room Booking System**: Browse and book various room types with availability checking
- **Restaurant Menu**: Explore dishes from multiple cuisines (Indian, Thai, Italian, Japanese, French)
- **User Authentication**: Simple login system for guest access
- **Responsive Design**: Fully responsive layout that works on all devices
- **Interactive Galleries**: Image galleries with hover effects
- **Service Showcase**: Display of hotel amenities and services

### Enhanced UI Features
- **Modern Gradient Design**: Beautiful gradient backgrounds and buttons
- **Smooth Animations**: Fade-in, hover effects, and transition animations throughout
- **Glass Morphism**: Modern glassmorphic effects on headers and forms
- **Enhanced Buttons**: Interactive buttons with ripple effects and hover animations
- **Card Hover Effects**: 3D transform effects on room and service cards
- **Improved Typography**: Better font hierarchy and spacing
- **Custom Scrollbar**: Styled scrollbar matching the theme

## 🚀 Quick Start

### Local Development

1. **Clone the repository**
   ```bash
   git clone https://github.com/rishikreddycheruku/Hotel-Management-System.git
   cd Hotel-Management-System
   ```

2. **Open in browser**
   - Simply open `index.html` in your web browser
   - No build process or server required!

3. **Navigate the site**
   - Home page: `index.html`
   - Restaurant: `uiproject.html`
   - Booking: `booking.html`
   - Login: `signinandup.html`

## 📦 Deployment

This project is fully client-side and can be deployed to any static hosting service. Configuration files are included for popular platforms.

### Option 1: Netlify (Recommended)

1. **Via Netlify CLI**
   ```bash
   npm install -g netlify-cli
   netlify deploy
   netlify deploy --prod
   ```

2. **Via Netlify Dashboard**
   - Go to [Netlify](https://www.netlify.com/)
   - Drag and drop the project folder
   - Your site will be live instantly!

3. **Via Git**
   - Push your code to GitHub
   - Connect your repository to Netlify
   - Netlify will auto-deploy on every push

### Option 2: Vercel

1. **Via Vercel CLI**
   ```bash
   npm install -g vercel
   vercel
   ```

2. **Via Vercel Dashboard**
   - Go to [Vercel](https://vercel.com/)
   - Import your Git repository
   - Deploy automatically

### Option 3: GitHub Pages

1. **Enable GitHub Pages**
   - Go to your repository settings
   - Navigate to "Pages" section
   - Select source branch (usually `main` or `master`)
   - Your site will be available at `https://username.github.io/repository-name`

2. **Custom Domain** (Optional)
   - Add `CNAME` file with your domain name
   - Configure DNS settings

### Option 4: Other Platforms

- **Firebase Hosting**: Use Firebase CLI
- **AWS S3 + CloudFront**: Upload files to S3 bucket
- **Surge.sh**: `surge ./`
- **Any static hosting service**: Just upload the files!

## 🛠️ Technologies Used

- **HTML5**: Semantic markup and structure
- **CSS3**: Modern styling with gradients, animations, and responsive design
- **JavaScript**: Interactive functionality and form validation
- **Swiper.js**: Touch-enabled sliders and carousels
- **Font Awesome**: Icon library for UI elements
- **Google Fonts**: Poppins, Nunito, and Raleway typography

## 📁 Project Structure

```
Hotel-Management-System/
├── index.html              # Main homepage
├── booking.html            # Room booking page
├── signinandup.html        # Login page
├── uiproject.html          # Restaurant page
├── menu.html               # Menu page
├── order.html              # Order page
├── mainstyle.css           # Main stylesheet
├── style.css               # Restaurant stylesheet
├── booking.css             # Booking page styles
├── s1.css                  # Login page styles
├── mainscript.js           # Main JavaScript
├── script.js               # Restaurant JavaScript
├── s1.js                   # Login JavaScript
├── images/                 # Image assets
├── netlify.toml            # Netlify configuration
├── vercel.json             # Vercel configuration
├── _redirects              # SPA routing support
└── README.md               # This file
```

## 🎨 UI Enhancements

### Design Improvements
- **Color Scheme**: Modern blue gradient theme (#0077b6 to #48cae4)
- **Buttons**: Rounded buttons with gradient backgrounds and hover effects
- **Forms**: Enhanced input fields with focus states and smooth transitions
- **Cards**: Elevated cards with shadow effects and hover animations
- **Navigation**: Glassmorphic header with backdrop blur
- **Animations**: Smooth fade-in, slide-up, and scale animations

### Performance
- **No Dependencies**: Pure HTML/CSS/JS - no build process needed
- **CDN Resources**: External libraries loaded via CDN
- **Optimized Animations**: CSS-based animations for better performance
- **Responsive Images**: Properly sized images for different viewports

## 🔐 Login Credentials

For testing purposes:
- **Email**: `admin@email.com`
- **Password**: `Admin@123`

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is open source and available under the MIT License.

## 👨‍💻 Author

Original project by [rishikreddycheruku](https://github.com/rishikreddycheruku)

## 🙏 Acknowledgments

- Swiper.js for the slider functionality
- Font Awesome for icons
- Google Fonts for typography

---

**Note**: This is a fully client-side application. All data is stored locally in the browser. For production use, consider integrating with a backend API for data persistence.
