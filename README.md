# Food Order

A food ordering web app built with React. The goal is to let customers browse a menu, add meals to a cart and place an order through a small Express API.

## Tech stack

- **Frontend:** React 19, Vite
- **Backend:** Node.js, Express
- **Storage:** JSON files (no database needed)

## Getting started

You need [Node.js](https://nodejs.org/) and npm. The backend and frontend run in separate terminals.

**1. Clone the repository**

```bash
git clone https://github.com/blinnagavcii/food-order.git
cd food-order
```

**2. Start the backend** (http://localhost:3000)

```bash
cd backend
npm install
npm start
```

**3. Start the frontend** (http://localhost:5173), in a second terminal from the project root

```bash
npm install
npm run dev
```

## API

| Method | Endpoint  | Description                         |
| ------ | --------- | ----------------------------------- |
| `GET`  | `/meals`  | Returns the list of available meals |
| `POST` | `/orders` | Validates and saves an order        |

Example body for `POST /orders`:

```json
{
  "order": {
    "items": [{ "id": "m1", "name": "Mac & Cheese", "price": "8.99", "quantity": 2 }],
    "customer": {
      "name": "Jane Doe",
      "email": "jane@example.com",
      "street": "1 Example Street",
      "postal-code": "12345",
      "city": "Example City"
    }
  }
}
```

## Project structure

```
food-order/
├── backend/
│   ├── app.js          # Express API
│   ├── data/           # Meals and saved orders
│   └── public/images/  # Meal photos
├── public/             # Static frontend files
└── src/                # React app
```
