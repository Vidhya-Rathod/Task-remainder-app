# 📋 Task Reminder App

A modern, cross-platform Progressive Web App (PWA) for managing tasks with smart notifications and a clean, intuitive interface. Built with HTML, CSS, and JavaScript for seamless performance across all devices.

![Task Reminder App Preview](https://via.placeholder.com/800x400/667eea/ffffff?text=Task+Reminder+App)

## ✨ Features

### 🚀 **Core Functionality**
- ➕ **Add, Edit, Delete Tasks** with full CRUD operations
- ✅ **Mark tasks as completed** with visual feedback
- 📅 **Due date and time tracking** with smart scheduling
- 🎯 **Priority levels** (Low, Medium, High) with color coding
- 📝 **Optional descriptions** for detailed task information

### 📱 **Cross-Platform Design**
- 📲 **Responsive design** works on smartphones, tablets, and desktops
- 🎨 **Progressive Web App (PWA)** with install-to-homescreen capability
- 🌙 **Dark/Light mode** with smooth theme transitions
- ♿ **Accessibility features** with large touch targets and clear contrast

### 🔔 **Smart Notifications**
- ⏰ **Web Notifications API** for cross-platform reminders
- 📢 **Dual reminders**: 15 minutes before + at due time
- 🎯 **Clickable notifications** that open app and highlight tasks
- ⚙️ **Notification settings** with easy enable/disable toggle

### 📊 **Dashboard & Navigation**
- 📈 **Real-time statistics** (Total, Completed, Pending, Overdue)
- 🗂️ **Smart filtering**: Today, Upcoming, Completed, All Tasks
- ⚠️ **Overdue detection** with visual indicators
- 🎛️ **Intuitive navigation** with tab-based interface

### 🎨 **User Experience**
- 🎭 **Clean, modern UI** with smooth animations
- ➕ **Floating Action Button (FAB)** for quick task addition
- 🔄 **Real-time updates** with automatic refresh
- 💾 **Session-based storage** (no offline persistence)

## 🚀 Quick Start

### Option 1: Single File Setup (Easiest)
1. Download `index.html`
2. Open in any modern web browser
3. Start adding your tasks!

### Option 2: Complete PWA Setup
```bash
# Clone or download the project
mkdir task-reminder-app
cd task-reminder-app

# Add the main files
# - index.html (main app)
# - manifest.json (PWA manifest)
# - sw.js (service worker)

# Open in browser
open index.html
```

## 📂 Project Structure

```
task-reminder-app/
├── index.html              # Main application file
├── manifest.json           # PWA manifest (optional)
├── sw.js                  # Service worker (optional)
├── assets/
│   ├── icons/             # App icons for PWA
│   └── screenshots/       # App screenshots
└── README.md              # This file
```

## 🎯 How to Use

### Getting Started
1. **First Launch**: Sample tasks are included for demonstration
2. **Enable Notifications**: Click the notification banner to allow reminders
3. **Add Your First Task**: Click the ➕ button or go to "All Tasks" tab

### Navigation
- **📊 Dashboard**: Overview with stats and upcoming tasks
- **📅 Today**: Tasks due today
- **⏭️ Upcoming**: Future tasks sorted by due date
- **✅ Completed**: Finished tasks
- **📝 All Tasks**: Complete task list with add/edit functionality

### Task Management
1. **Adding Tasks**:
   - Click ➕ FAB or go to "All Tasks" tab
   - Fill in title (required), description (optional)
   - Set due date, time, and priority
   - Click "Add Task"

2. **Managing Tasks**:
   - ✅ **Complete**: Click checkmark to mark done
   - ✏️ **Edit**: Click pencil to edit title
   - 🗑️ **Delete**: Click trash to remove (with confirmation)

3. **Notifications**:
   - Get reminded 15 minutes before due time
   - Get notified again when task is due
   - Click notifications to open app

### Settings
- **🔔 Notifications**: Enable/disable task reminders
- **🌙 Theme**: Toggle between light and dark mode

## 💻 Technical Details

### Technologies Used
- **HTML5**: Semantic markup and structure
- **CSS3**: Modern styling with CSS Grid and Flexbox
- **JavaScript (ES6+)**: Interactive functionality
- **Web Notifications API**: Cross-platform notifications
- **Service Worker**: PWA caching capabilities
- **Web App Manifest**: PWA installation

### Browser Compatibility
- ✅ **Chrome/Edge**: Full feature support
- ✅ **Firefox**: Full feature support
- ✅ **Safari**: Full feature support (iOS 11.3+)
- ✅ **Mobile browsers**: Responsive design optimized

### PWA Features
- 📱 **Installable**: Add to homescreen on mobile/desktop
- 🔄 **Service Worker**: Basic caching for offline capability
- 📋 **Manifest**: Native app-like experience
- 🎨 **Theme colors**: Matches system preferences

## 🛠️ Development

### Local Development
```bash
# No build process required!
# Simply open index.html in your browser

# For local server (optional):
python -m http.server 8000
# or
npx serve .
```

### Customization
The app is built as a single HTML file for easy customization:

- **Colors**: Modify CSS custom properties in `:root`
- **Features**: Add/remove functionality in the JavaScript section
- **Styling**: Update the embedded CSS
- **Icons**: Replace emoji icons with custom SVGs or icon fonts

### Code Structure
- **HTML**: Semantic structure with accessibility in mind
- **CSS**: Modern features with CSS custom properties
- **JavaScript**: Modular functions with clear separation of concerns

## 📱 Installation

### Mobile (iOS/Android)
1. Open the app in your mobile browser
2. Look for "Add to Home Screen" or "Install App" option
3. Follow the prompts to install as PWA

### Desktop (Chrome/Edge)
1. Open the app in your browser
2. Click the install icon in the address bar
3. Click "Install" to add as desktop app

## 🤝 Contributing

This is a single-file application perfect for:
- 🎓 **Learning**: Great example of modern web development
- 🔧 **Customization**: Easy to modify and extend
- 📚 **Teaching**: Clean, well-documented code

Feel free to fork, modify, and improve!

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🆘 Support

### Common Issues
- **Notifications not working**: Ensure browser permissions are granted
- **PWA not installing**: Check browser compatibility and HTTPS requirement
- **Tasks not saving**: This app uses session storage only (by design)

### Browser Requirements
- Modern browser with JavaScript enabled
- HTTPS required for notifications and PWA features
- Local storage not used (session-based only)

## 🎉 Acknowledgments

- Built with modern web standards
- Inspired by material design principles
- Optimized for accessibility and performance

---

**🚀 Ready to get organized? Download and start using Task Reminder App today!**

[![Download](https://img.shields.io/badge/Download-HTML-blue?style=for-the-badge)](index.html)
[![PWA](https://img.shields.io/badge/PWA-Ready-green?style=for-the-badge)](#)
[![Mobile](https://img.shields.io/badge/Mobile-Friendly-orange?style=for-the-badge)](#)
[![License](https://img.shields.io/badge/License-MIT-purple?style=for-the-badge)](#)
