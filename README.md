# Somnath Chatterjee - Modern Full Stack Portfolio

A professional full-stack portfolio website built with modern technologies including React.js, TypeScript, Node.js, and Python backend.

## 🚀 Features

- **React.js + TypeScript Frontend**: Modern component-based architecture
- **Node.js Backend**: RESTful API with Express.js
- **Python Flask API**: Additional backend services
- **Responsive Design**: Works perfectly on all devices
- **Smooth Animations**: Framer Motion animations and interactions
- **Skills Showcase**: Interactive skill bars with percentages
- **Education Table**: Professional education background display
- **Project Gallery**: Showcase of development projects with hover effects
- **Contact Form**: Functional contact form with validation
- **Mobile Navigation**: Responsive hamburger menu

## 🛠️ Technologies Used

### Frontend
- **React.js 18**: Modern React with hooks and functional components
- **TypeScript**: Type-safe JavaScript development
- **Styled Components**: CSS-in-JS styling solution
- **Framer Motion**: Smooth animations and transitions
- **React Icons**: Beautiful icon library
- **React Router**: Client-side routing

### Backend
- **Node.js + Express**: RESTful API server
- **Python + Flask**: Additional API services
- **CORS**: Cross-origin resource sharing
- **Helmet**: Security middleware
- **Morgan**: HTTP request logger
- **Rate Limiting**: API protection

### Development Tools
- **TypeScript**: Static type checking
- **ESLint**: Code linting
- **Prettier**: Code formatting
- **Nodemon**: Development server auto-restart
- **Concurrently**: Run multiple scripts simultaneously

## 📁 Project Structure

```
TTB.Collage/
├── package.json                    # Root package configuration
├── .env                           # Environment variables
├── README.md                      # Project documentation
├── client/                        # React.js Frontend
│   ├── package.json              # Frontend dependencies
│   ├── tsconfig.json             # TypeScript configuration
│   ├── public/
│   │   └── index.html            # HTML template
│   └── src/
│       ├── App.tsx               # Main App component
│       ├── index.tsx             # React entry point
│       ├── types/
│       │   └── index.ts          # TypeScript type definitions
│       └── components/
│           ├── Navbar.tsx        # Navigation component
│           ├── Hero.tsx          # Hero section
│           ├── Skills.tsx        # Skills showcase
│           ├── Education.tsx     # Education table
│           ├── Projects.tsx      # Projects gallery
│           ├── Contact.tsx       # Contact form
│           ├── WorkProcess.tsx   # Work process section
│           └── Footer.tsx        # Footer component
├── server/                        # Node.js Backend
│   ├── package.json              # Backend dependencies
│   └── index.js                  # Express.js server
├── python-backend/                # Python Flask API
│   ├── app.py                    # Flask application
│   └── requirements.txt          # Python dependencies
└── images/                        # Static assets
    ├── profile1.jpg              # Main profile photo
    ├── profile2.jpg              # Secondary profile photo
    └── projects/
        ├── hospital-management.jpg
        ├── school-management.jpg
        ├── irctc-management.jpg
        └── knu-portal.jpg
```

## 🎨 Design Features

### Color Scheme
- **Primary**: Linear gradient (#ff6b6b to #4ecdc4)
- **Background**: Dark gradient (#1a1a2e, #16213e, #0f3460)
- **Text**: White (#ffffff) and light gray (#b8b8b8)
- **Accent**: Cyan (#4ecdc4)

### Sections
1. **Hero Section**: Introduction with animated profile images
2. **How I Work**: Process overview with icon cards
3. **Skills**: Interactive progress bars with percentages
4. **Education**: Professional table with academic background
5. **Projects**: Portfolio showcase with hover effects
6. **Contact**: Contact form and information

## 📊 Skills Displayed

### Frontend Technologies
- HTML (100%)
- CSS (99%)
- JavaScript (95%)
- React.js (90%)
- Angular 2+ (75%)
- TypeScript (80%)

### Backend Technologies & Programming
- Node.js (92%)
- Python Programming (100%)
- Java Programming (10%)
- C++ Programming (98%)
- C Programming (85%)

### Database & Others
- MySQL (50%)
- MongoDB (66%)
- Git & Version Control (85%)

## 🎓 Education Background

| Examination | Board/University | Year | Institute | CGPA/% |
|-------------|------------------|------|-----------|---------|
| BCA | KNU | 2028 | RIIT | Pursuing |
| GFAS | Y.C.T.C | 2021 | R.Y.T.C | 47.6 |
| D.T.A | Y.C.T.C | 2020 | R.Y.T.C | 45.6 |
| C.I.T.A | Y.C.T.C | 2020 | R.Y.T.C | 55.6 |
| B.A Honours | NSOU | 2024 | BB. College | 88.7 |
| ITI | NCVT | 2020 | RPITI | 99.9 |
| H.S | W.B.B.C.H.S.E | 2019 | SRHS | 86.7 |
| Madhyamik | W.B.B.S.E | 2017 | SRHS | 85.6 |

## 💼 Featured Projects

1. **Hospital Management System**
   - Technologies: HTML, CSS, JavaScript, Python
   - Features: Patient registration, appointment scheduling, medical records

2. **School Management System**
   - Technologies: HTML, CSS, JavaScript, Python
   - Features: Student enrollment, grade tracking, teacher management

3. **IRCTC Management System**
   - Technologies: HTML, CSS, JavaScript, Python
   - Features: Ticket booking, seat availability, payment integration

4. **KNU Portal**
   - Technologies: HTML, CSS, JavaScript, Python
   - Features: Course management, grade tracking, assignment submission

## 🚀 Getting Started

### Prerequisites
- **Node.js** (v16 or higher)
- **Python** (v3.8 or higher)
- **npm** or **yarn**

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd TTB.Collage
   ```

2. **Install all dependencies**
   ```bash
   npm run install-all
   ```

3. **Set up environment variables**
   ```bash
   cp .env.example .env
   # Edit .env file with your configuration
   ```

4. **Install Python dependencies**
   ```bash
   cd python-backend
   pip install -r requirements.txt
   cd ..
   ```

### Development

**Start all services in development mode:**
```bash
npm run dev
```

This will start:
- React.js frontend on `http://localhost:3000`
- Node.js backend on `http://localhost:5000`
- Python Flask API on `http://localhost:8000`

**Or start services individually:**

```bash
# Frontend only
npm run client

# Node.js backend only
npm run server

# Python backend only
npm run python-api
```

### Production Build

```bash
# Build React app
npm run build

# Start production server
npm start
```

## 📱 Responsive Breakpoints

- **Desktop**: 1200px and above
- **Tablet**: 768px to 1199px
- **Mobile**: Below 768px

## ⚡ Performance Features

- **Lazy Loading**: Images load as they come into view
- **Smooth Scrolling**: Native CSS smooth scrolling
- **Optimized Animations**: Hardware-accelerated CSS animations
- **Compressed Assets**: Optimized images and minified code

## 🎯 Browser Support

- Chrome (recommended)
- Firefox
- Safari
- Edge
- Mobile browsers

## 📞 Contact Information

- **Email**: somnathchatterjeebca1999@gmail.com
- **Phone**: +917063294862
- **Location**: Ranisayer More Near BDO Office, Paschim Bardhaman, West Bengal, India

## 🔧 Customization

### Changing Colors
Edit the CSS variables in `styles.css`:
```css
:root {
    --primary-gradient: linear-gradient(45deg, #ff6b6b, #4ecdc4);
    --background-gradient: linear-gradient(135deg, #1a1a2e 0%, #16213e 50%, #0f3460 100%);
}
```

### Adding New Sections
1. Add HTML structure in `index.html`
2. Add corresponding styles in `styles.css`
3. Add JavaScript functionality in `script.js` if needed

### Updating Content
- Edit personal information in the HTML file
- Update skills percentages in the skills section
- Modify project descriptions and technologies
- Change contact information

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Acknowledgments

- Font Awesome for icons
- Google Fonts for typography
- CSS Gradient inspiration from various design resources
- Modern web design principles and best practices

---

**Built with ❤️ by Somnath Chatterjee**
#   R e a c t - A p p  
 