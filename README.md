# Mango DB Exercise 📚

A MongoDB and Express.js application for managing a library of books, deployed on Vercel.

## 🚀 Live Demo

**Production URL:** [https://mango-db-exercise.vercel.app](https://mango-db-exercise.vercel.app)

## 📋 Features

- View all books in the library
- RESTful API endpoints
- MongoDB Atlas integration
- Serverless deployment on Vercel

## 🛠️ Tech Stack

- **Backend:** Node.js, Express.js
- **Database:** MongoDB Atlas
- **Deployment:** Vercel
- **ODM:** Mongoose

## 📦 Installation

1. Clone the repository:
```bash
git clone <your-repo-url>
cd MangoDB
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file:
```bash
MONGODB_URI=your_mongodb_atlas_connection_string
```

4. Run locally:
```bash
node index.js
```

The server will start on `http://localhost:3000`

## 🌐 API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/` | GET | Welcome message with all books |
| `/books` | GET | Get all books |
| `/api` | GET | API information |
| `/test` | GET | Test endpoint |

## 📊 Sample Response

```json
{
  "message": "Welcome to Mango DB Exercise!",
  "totalBooks": 4,
  "books": [
    {
      "_id": "...",
      "title": "The Great Gatsby",
      "author": "F. Scott Fitzgerald",
      "published_year": 1925
    }
  ]
}
```

## 🗄️ Database Schema

**Book Model:**
```javascript
{
  title: String,
  author: String,
  published_year: Number
}
```

## 🚀 Deployment

This project is deployed on Vercel. To deploy your own:

1. Install Vercel CLI:
```bash
npm install -g vercel
```

2. Deploy:
```bash
vercel --prod
```

3. Add environment variables in Vercel dashboard:
   - `MONGODB_URI`: Your MongoDB Atlas connection string

## 📝 Environment Variables

Create a `.env` file in the root directory:

```env
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/library?retryWrites=true&w=majority
```

## 🤝 Contributing

Feel free to fork this project and submit pull requests!

## 📄 License

ISC

## 👤 Author

Jenifer Nirmal Raj

---

Made with ❤️ using MongoDB, Express.js, and Vercel
