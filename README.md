# Primary School Website with LocalStorage Auth

A modern, responsive primary school website featuring a built-in authentication system powered entirely by **LocalStorage**. This project demonstrates how to manage user sessions and persistence in a Single Page Application (SPA) architecture without the need for a backend database.

## 🚀 Features

- **Interactive Landing Page**: Includes Home, About, and Services sections with smooth-scrolling navigation.
- **Single Page Application (SPA) Logic**: Transitions between landing content and authentication forms without page reloads.
- **LocalStorage Authentication**:
  - **Signup**: Securely store user credentials locally.
  - **Login**: Validate credentials and manage sessions.
  - **Dashboard**: A personalized student portal that displays the user's name.
- **Session Persistence**: Users stay logged in even after refreshing the page until they explicitly click "Logout".
- **Responsive Design**: Clean and professional aesthetic using the school's signature green and orange color palette.

## 🛠️ Tech Stack

- **HTML5**: Semantic structure for multi-page sections.
- **CSS3**: Custom styling with a focus on usability and professional aesthetics.
- **Javascript (ES6+)**: Handles dynamic UI toggling, form validation, and LocalStorage interactions.

## 📂 File Structure

```text
├── index.html   # Main structure with all page sections
├── style.css    # Core styling and animations
├── script.js     # Authentication and navigation logic
└── logo.jfif    # School favicon and branding
```

## ⚙️ How It Works

1. **State Management**: The `script.js` file monitors the `isLoggedIn` key in your browser's LocalStorage.
2. **Dynamic UI**: Based on the login state, the browser toggles the `.hidden` class on different sections.
3. **Registration**: When a user signs up, a JSON object containing the username, email, and password is saved to the browser.
4. **Validation**: During login, the script compares the input credentials against the stored JSON object.

## 📝 Setup and Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/your-username/primary-school-auth.git
   ```
2. **Open the project**:
   Simply open `index.html` in any modern web browser or use a "Live Server" extension in your IDE.

## ⚖️ License
This project is open-source and available under the MIT License.

---
*Created as part of a Web Technology assignment.*
