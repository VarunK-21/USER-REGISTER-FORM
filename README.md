# 👤 User Registration Form

<div align="center">

![React](https://img.shields.io/badge/React-19.1.1-61DAFB?style=for-the-badge&logo=react&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

**A modern, responsive user registration form built with React**

[Features](#-features) • [Demo](#-demo) • [Installation](#-installation) • [Usage](#-usage) • [Technologies](#-technologies)

</div>

---

## ✨ Features

- 🎯 **Simple & Intuitive** - Clean, user-friendly interface for seamless registration
- ✅ **Real-time Validation** - Built-in form validation with required field checks
- 📊 **Live Form Preview** - See your input data update in real-time as you type
- 🎨 **Modern UI Design** - Beautiful, responsive design that works on all devices
- 💾 **Form State Management** - Efficient React state management for smooth user experience
- 🔔 **Success Feedback** - Instant visual confirmation upon successful submission
- 🚀 **Fast & Lightweight** - Optimized React application with minimal dependencies

## 🎬 Demo

The form collects essential user information:
- **Name** - Full name of the user
- **Email** - Valid email address with automatic validation
- **Age** - Numeric input with range validation (1-120)

Upon submission, users receive:
- ✅ Success alert notification
- 📋 Display of submitted information
- 🔄 Automatic form reset for new entries

## 🚀 Installation

### Prerequisites

Make sure you have [Node.js](https://nodejs.org/) (v14 or higher) and [npm](https://www.npmjs.com/) installed on your system.

### Setup Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/VarunK-21/USER-REGISTER-FORM.git
   cd USER-REGISTER-FORM
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm start
   ```

4. **Open your browser**
   - Navigate to [http://localhost:3000](http://localhost:3000)
   - The application will automatically reload when you make changes

## 💻 Usage

### Running the Application

```bash
# Start development server
npm start

# Run tests
npm test

# Build for production
npm run build
```

### Form Fields

| Field | Type | Validation | Description |
|-------|------|------------|-------------|
| **Name** | Text | Required | User's full name |
| **Email** | Email | Required, Email format | Valid email address |
| **Age** | Number | Required, Range: 1-120 | User's age |

### How It Works

1. **Fill the Form** - Enter your name, email, and age in the respective fields
2. **Real-time Updates** - Watch the form data update in the preview section below
3. **Submit** - Click the "Submit Registration" button to submit your information
4. **Confirmation** - Receive instant feedback with your submitted data displayed

## 🛠️ Technologies

This project is built with:

- **React 19.1.1** - Modern UI library for building interactive user interfaces
- **React DOM** - React renderer for web applications
- **Create React App** - Toolchain for React application development
- **JavaScript (ES6+)** - Modern JavaScript features and syntax
- **CSS3** - Styling and responsive design

## 📁 Project Structure

```
user-registration-form/
├── public/
│   ├── index.html
│   └── ...
├── src/
│   ├── App.js          # Main application component
│   ├── App.css         # Application styles
│   ├── index.js        # Application entry point
│   └── ...
├── package.json        # Project dependencies
└── README.md          # Project documentation
```

## 🎯 Key Features Explained

### State Management
- Uses React's `useState` hook for efficient form state management
- Separate state for form data and submitted data
- Automatic form reset after successful submission

### Form Validation
- HTML5 built-in validation (required fields, email format, number range)
- Client-side validation for immediate feedback
- Prevents submission of invalid data

### User Experience
- Hover effects on interactive elements
- Visual feedback for form submission
- Clean, modern design with intuitive layout

## 🤝 Contributing

Contributions are welcome! If you'd like to improve this project:

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 👨‍💻 Author

**VarunK-21**

- GitHub: [@VarunK-21](https://github.com/VarunK-21)

## 🙏 Acknowledgments

- Built with [Create React App](https://github.com/facebook/create-react-app)
- React community for excellent documentation and resources

---

<div align="center">

**⭐ If you found this project helpful, please consider giving it a star! ⭐**

Made with ❤️ using React

</div>
