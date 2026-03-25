# 🔐 AuthSystem — Authentication UI

A clean, modern, fully responsive Authentication System UI built with **HTML**, **Bootstrap 5**, and custom **CSS**.

---

## 📸 Pages

| Page | File | Description |
|------|------|-------------|
| Login | `index.html` | Email + password sign-in |
| Register | `register.html` | New account creation |
| Forgot Password | `forgot-password.html` | Request a reset link |
| Reset Password | `reset-password.html` | Set a new password |
| Dashboard | `dashboard.html` | Post-login overview |

---

## ✨ Features

- **Responsive** — works on mobile, tablet, and desktop
- **Dark Mode** — toggle persisted via `localStorage`
- **Password Strength Indicator** — real-time Weak / Fair / Good / Strong feedback
- **Show / Hide Password** — Bootstrap Icons eye toggle on all password fields
- **Form Validation** — HTML5 + custom error messages
- **Loading Spinner** — button feedback on async actions
- **Animated Cards** — smooth slide-up entrance animation
- **Dashboard** — stat cards, recent activity feed, profile summary, logout

---

## 🛠 Tech Stack

- [Bootstrap 5.3](https://getbootstrap.com/)
- [Bootstrap Icons 1.11](https://icons.getbootstrap.com/)
- [Google Fonts — Poppins](https://fonts.google.com/specimen/Poppins)
- Vanilla JavaScript (no frameworks)

---

## 📁 Project Structure

```
authentication-system-styled/
├── index.html            # Login
├── register.html         # Registration
├── forgot-password.html  # Forgot Password
├── reset-password.html   # Reset Password
├── dashboard.html        # Dashboard
├── styles.css            # All custom styles
└── README.md
```

---

## 🚀 Getting Started

1. Clone or download the repository.
2. Open `index.html` in any modern browser — no build step required.
3. Navigate between pages using the on-screen links.

> All CDN assets are loaded from jsDelivr / Google Fonts — an internet connection is required.

---

## 🎨 Design Highlights

- Gradient background: `#667eea → #764ba2`
- Card box-shadow with entrance animation
- Hover lift effect on buttons and stat cards
- Consistent 10 px border-radius on inputs and buttons
- Poppins font throughout
