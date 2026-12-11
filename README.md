# 🍽️ Digital Restaurant Menu & WhatsApp Ordering

A simple, mobile-friendly digital restaurant menu built using **HTML, Tailwind CSS, and Vanilla JavaScript**.

Customers can browse food items, select quantities, add special instructions, and place orders directly through WhatsApp. No backend or database required!

## ✨ Features

- 📱 Mobile-first, responsive design
- 🍛 Multiple food categories
- 🔍 Search menu items
- ➕ Add and remove items from cart
- 🛒 Live shopping cart with quantity management
- 💰 Automatic total price calculation
- 🪑 Automatic table detection using URL parameters
- 🔒 Lock table number when provided in URL
- 📝 Special instructions for orders
- 💬 WhatsApp ordering with formatted messages
- 💳 Optional UPI ID display in order messages
- 🎨 Clean interface with warm restaurant-inspired colors
- ⚡ No backend or database required

## 🛠️ Tech Stack

- HTML5
- Tailwind CSS (CDN)
- Vanilla JavaScript

## 📂 Project Structure

```text
digital-restaurant-menu/
│
├── index.html
└── README.md
```

Everything is contained in a single HTML file.

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/digital-restaurant-menu.git
```

### 2. Open the project

Navigate to the project directory:

```bash
cd digital-restaurant-menu
```

### 3. Run the application

Open `index.html` in your browser.

You can also use the VS Code Live Server extension for local testing.

## ⚙️ Configuration

Open `index.html` and find the `CONFIG` object near the top of the JavaScript section.

```javascript
const CONFIG = {
  restaurantName: "Patil Misal Counter",
  whatsappNumber: "919876543210",
  upiId: "patilmisal@upi",
  currency: "₹"
};
```

Update the values according to your restaurant.

| Configuration | Description |
|---|---|
| `restaurantName` | Your restaurant name |
| `whatsappNumber` | WhatsApp number with country code, without `+` |
| `upiId` | Optional UPI ID |
| `currency` | Currency symbol |

## 🍲 Customizing the Menu

The menu is managed through a JavaScript array.

Example:

```javascript
const MENU = [
  {
    category: "Misal & Pav",
    emoji: "🍲",
    items: [
      {
        id: 1,
        name: "Misal Pav",
        price: 80,
        description: "Traditional spicy Kolhapuri misal."
      },
      {
        id: 2,
        name: "Special Misal",
        price: 100,
        description: "Extra farsan and spicy tarri."
      }
    ]
  }
];
```

You can:

- Add new categories.
- Add or remove food items.
- Change item prices.
- Update descriptions.
- Customize category emojis.

Make sure every menu item has a unique `id`.

## 🪑 Table Number Integration

The application supports table numbers through URL parameters.

**Example:**

```text
https://yourwebsite.com/?table=5
```

When customers scan a QR code assigned to Table 5:

- Table number is automatically detected.
- Table number is locked.
- Customers cannot change the assigned table number.
- The table number is included in the WhatsApp order.

If no table parameter is provided, customers can manually enter their table number.

## 💬 WhatsApp Ordering

Customers can add items to their cart and submit their orders through WhatsApp.

Example order message:

```text
New Order - Table 5

• 2 × Misal Pav - ₹160

• 1 × Solkadhi - ₹40

Total: ₹200

Notes: Less spicy please

Pay via UPI: patilmisal@upi

Please confirm.
```

The order is sent to the WhatsApp number configured in the `CONFIG` object.

**Note:** WhatsApp opens with a pre-filled message. The customer must press Send in WhatsApp to submit the order.

## 🌐 Deployment

You can host this project for free using:

- [GitHub Pages](https://pages.github.com/)
- [Netlify](https://www.netlify.com/)
- [Vercel](https://vercel.com/)

Since this is a static HTML project, no backend hosting is required.

## 📌 Future Improvements

Potential features for future versions:

- [ ] Restaurant admin dashboard
- [ ] Multiple restaurant support
- [ ] Product images
- [ ] Veg and non-veg filters
- [ ] Availability management
- [ ] Order management dashboard
- [ ] Online payment integration
- [ ] QR code generator for individual tables
- [ ] Order history and analytics
- [ ] Backend and database integration

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome!

Feel free to fork the repository and submit a pull request.

## 📄 License

This project is open-source and available under the MIT License.

---

**Built with ❤️ for small restaurants, cafes, and local food businesses.**
