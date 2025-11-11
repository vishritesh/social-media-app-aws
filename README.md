# 🌐 Social Media App with AWS Deployment

[![AWS](https://img.shields.io/badge/AWS-Cloud-orange)](https://aws.amazon.com/)
[![React](https://img.shields.io/badge/React-18.x-blue)](https://reactjs.org/)
[![Node.js](https://img.shields.io/badge/Node.js-18.x-green)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-4.x-lightgrey)](https://expressjs.com/)

A full-stack social media application featuring user authentication, post management, real-time interactions, and scalable AWS cloud deployment.

## 📋 Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [API Endpoints](#api-endpoints)
- [AWS Deployment](#aws-deployment)
- [Environment Variables](#environment-variables)
- [Code Examples](#code-examples)

## ✨ Features

### User Management
- 🔐 Secure user registration and login
- 🎫 JWT-based authentication
- 👤 User profiles with customizable information
- 🔒 Password hashing with bcrypt

### Post Management
- 📝 Create, edit, and delete posts
- 🖼️ Image upload support (AWS S3)
- 📱 Real-time post feed
- 🔍 Post filtering and search

### Social Interactions
- ❤️ Like/unlike posts
- 💬 Comment on posts
- 🔄 Real-time updates
- 📊 Engagement statistics

### Cloud Infrastructure
- ☁️ AWS EC2/ECS deployment
- 🗄️ Amazon RDS/DynamoDB for data storage
- 📦 S3 for media storage
- 🔒 HTTPS with SSL certificates
- ⚖️ Load balancing for scalability

## 🛠️ Tech Stack

### Frontend
- **React** (or Next.js) - UI framework
- **React Router** - Navigation
- **Axios** - HTTP client
- **React Context/Redux** - State management
- **Tailwind CSS** - Styling

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **JWT** - Authentication
- **Bcrypt** - Password hashing
- **Multer** - File upload handling

### Database
- **PostgreSQL** (Amazon RDS) or
- **DynamoDB** - NoSQL option
- **Redis** - Caching (optional)

### AWS Services
- **EC2/ECS** - Application hosting
- **RDS/DynamoDB** - Database
- **S3** - Static files and images
- **CloudFront** - CDN
- **Route 53** - DNS management
- **Certificate Manager** - SSL/TLS
- **Elastic Load Balancer** - Traffic distribution

## 🏗️ Architecture

```
┌─────────────────┐
│   CloudFront    │
│      (CDN)      │
└────────┬────────┘
         │
┌────────▼────────────────────────┐
│   Application Load Balancer     │
└────────┬────────────────────────┘
         │
    ┌────┴────┐
    │         │
┌───▼───┐ ┌──▼────┐
│  EC2  │ │  EC2  │  (Auto Scaling Group)
│ Node  │ │ Node  │
│ API   │ │ API   │
└───┬───┘ └──┬────┘
    │        │
    └────┬───┘
         │
    ┌────┴────────────────┐
    │                     │
┌───▼────┐        ┌──────▼──────┐
│  RDS   │        │     S3      │
│  DB    │        │   Images    │
└────────┘        └─────────────┘
```

## 📁 Project Structure

```
social-media-app-aws/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   │   ├── Auth/
│   │   │   │   ├── Login.jsx
│   │   │   │   ├── Register.jsx
│   │   │   │   └── ProtectedRoute.jsx
│   │   │   ├── Post/
│   │   │   │   ├── PostCard.jsx
│   │   │   │   ├── PostForm.jsx
│   │   │   │   ├── PostFeed.jsx
│   │   │   │   └── Comment.jsx
│   │   │   └── Layout/
│   │   │       ├── Navbar.jsx
│   │   │       └── Footer.jsx
│   │   ├── context/
│   │   │   └── AuthContext.jsx
│   │   ├── services/
│   │   │   └── api.js
│   │   ├── App.jsx
│   │   └── index.jsx
│   ├── package.json
│   └── README.md
│
├── backend/
│   ├── src/
│   │   ├── config/
│   │   │   ├── database.js
│   │   │   └── aws.js
│   │   ├── controllers/
│   │   │   ├── authController.js
│   │   │   ├── postController.js
│   │   │   ├── commentController.js
│   │   │   └── likeController.js
│   │   ├── middleware/
│   │   │   ├── auth.js
│   │   │   ├── errorHandler.js
│   │   │   └── upload.js
│   │   ├── models/
│   │   │   ├── User.js
│   │   │   ├── Post.js
│   │   │   ├── Comment.js
│   │   │   └── Like.js
│   │   ├── routes/
│   │   │   ├── authRoutes.js
│   │   │   ├── postRoutes.js
│   │   │   ├── commentRoutes.js
│   │   │   └── likeRoutes.js
│   │   ├── utils/
│   │   │   ├── jwt.js
│   │   │   └── s3Upload.js
│   │   └── app.js
│   ├── package.json
│   └── README.md
│
├── infrastructure/
│   ├── terraform/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   └── docker/
│       ├── Dockerfile
│       └── docker-compose.yml
│
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- Node.js 18.x or higher
- npm or yarn
- PostgreSQL/MySQL (for local development)
- AWS Account (for deployment)
- Git

### Local Development Setup

#### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/social-media-app-aws.git
cd social-media-app-aws
```

#### 2. Backend Setup

```bash
cd backend
npm install

# Create .env file
cat > .env << EOF
PORT=5000
NODE_ENV=development
DATABASE_URL=postgresql://user:password@localhost:5432/socialdb
JWT_SECRET=your-secret-key-here
JWT_EXPIRE=7d
AWS_REGION=us-east-1
AWS_ACCESS_KEY_ID=your-access-key
AWS_SECRET_ACCESS_KEY=your-secret-key
S3_BUCKET_NAME=your-bucket-name
EOF

# Run migrations
npm run migrate

# Start development server
npm run dev
```

#### 3. Frontend Setup

```bash
cd frontend
npm install

# Create .env file
cat > .env << EOF
REACT_APP_API_URL=http://localhost:5000/api
EOF

# Start development server
npm start
```

### Database Schema

```sql
-- Users Table
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  username VARCHAR(50) UNIQUE NOT NULL,
  email VARCHAR(100) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  profile_image VARCHAR(255),
  bio TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Posts Table
CREATE TABLE posts (
  id SERIAL PRIMARY KEY,
  user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
  content TEXT NOT NULL,
  image_url VARCHAR(255),
  likes_count INTEGER DEFAULT 0,
  comments_count INTEGER DEFAULT 0,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Comments Table
CREATE TABLE comments (
  id SERIAL PRIMARY KEY,
  post_id INTEGER REFERENCES posts(id) ON DELETE CASCADE,
  user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
  content TEXT NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Likes Table
CREATE TABLE likes (
  id SERIAL PRIMARY KEY,
  post_id INTEGER REFERENCES posts(id) ON DELETE CASCADE,
  user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  UNIQUE(post_id, user_id)
);
```

## 🔌 API Endpoints

### Authentication

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/auth/register` | Register new user | No |
| POST | `/api/auth/login` | Login user | No |
| GET | `/api/auth/me` | Get current user | Yes |
| PUT | `/api/auth/profile` | Update profile | Yes |

### Posts

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/posts` | Get all posts (paginated) | No |
| GET | `/api/posts/:id` | Get single post | No |
| POST | `/api/posts` | Create new post | Yes |
| PUT | `/api/posts/:id` | Update post | Yes |
| DELETE | `/api/posts/:id` | Delete post | Yes |

### Comments

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/posts/:id/comments` | Get post comments | No |
| POST | `/api/posts/:id/comments` | Add comment | Yes |
| DELETE | `/api/comments/:id` | Delete comment | Yes |

### Likes

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/posts/:id/like` | Like/unlike post | Yes |
| GET | `/api/posts/:id/likes` | Get post likes | No |

## ☁️ AWS Deployment

### Step 1: Set Up RDS Database

```bash
# Create RDS PostgreSQL instance
aws rds create-db-instance \
  --db-instance-identifier socialmedia-db \
  --db-instance-class db.t3.micro \
  --engine postgres \
  --master-username admin \
  --master-user-password YourPassword123 \
  --allocated-storage 20
```

### Step 2: Create S3 Bucket

```bash
# Create S3 bucket for images
aws s3 mb s3://socialmedia-images-bucket

# Set bucket policy
aws s3api put-bucket-policy \
  --bucket socialmedia-images-bucket \
  --policy file://bucket-policy.json
```

### Step 3: Deploy Backend to EC2

```bash
# Launch EC2 instance
aws ec2 run-instances \
  --image-id ami-0c55b159cbfafe1f0 \
  --instance-type t2.micro \
  --key-name your-key-pair \
  --security-groups socialmedia-sg

# SSH into instance and deploy
ssh -i your-key.pem ec2-user@your-instance-ip

# Install Node.js and PM2
curl -sL https://rpm.nodesource.com/setup_18.x | sudo bash -
sudo yum install -y nodejs
sudo npm install -g pm2

# Clone and start application
git clone your-repo
cd backend
npm install
pm2 start src/app.js --name socialmedia-api
pm2 startup
pm2 save
```

### Step 4: Configure Load Balancer

```bash
# Create Application Load Balancer
aws elbv2 create-load-balancer \
  --name socialmedia-alb \
  --subnets subnet-12345 subnet-67890 \
  --security-groups sg-12345

# Create target group
aws elbv2 create-target-group \
  --name socialmedia-targets \
  --protocol HTTP \
  --port 5000 \
  --vpc-id vpc-12345
```

### Step 5: Deploy Frontend to S3 + CloudFront

```bash
# Build frontend
cd frontend
npm run build

# Deploy to S3
aws s3 sync build/ s3://your-frontend-bucket --delete

# Create CloudFront distribution
aws cloudfront create-distribution \
  --origin-domain-name your-frontend-bucket.s3.amazonaws.com
```

## 🔑 Environment Variables

### Backend (.env)

```env
# Server Configuration
PORT=5000
NODE_ENV=production

# Database
DATABASE_URL=postgresql://user:password@rds-endpoint:5432/socialdb

# JWT
JWT_SECRET=your-super-secret-jwt-key
JWT_EXPIRE=7d

# AWS Configuration
AWS_REGION=us-east-1
AWS_ACCESS_KEY_ID=your-access-key
AWS_SECRET_ACCESS_KEY=your-secret-key
S3_BUCKET_NAME=socialmedia-images

# CORS
CLIENT_URL=https://yourdomain.com
```

### Frontend (.env)

```env
REACT_APP_API_URL=https://api.yourdomain.com/api
REACT_APP_S3_URL=https://s3.amazonaws.com/socialmedia-images
```

## 💻 Code Examples

### Backend: User Authentication Controller

```javascript
// backend/src/controllers/authController.js
const bcrypt = require('bcryptjs');
const jwt = require('jsonwebtoken');
const User = require('../models/User');

// Register new user
exports.register = async (req, res) => {
  try {
    const { username, email, password } = req.body;

    // Check if user exists
    const existingUser = await User.findOne({ where: { email } });
    if (existingUser) {
      return res.status(400).json({ message: 'User already exists' });
    }

    // Hash password
    const salt = await bcrypt.genSalt(10);
    const passwordHash = await bcrypt.hash(password, salt);

    // Create user
    const user = await User.create({
      username,
      email,
      password_hash: passwordHash
    });

    // Generate JWT token
    const token = jwt.sign(
      { id: user.id, email: user.email },
      process.env.JWT_SECRET,
      { expiresIn: process.env.JWT_EXPIRE }
    );

    res.status(201).json({
      success: true,
      token,
      user: {
        id: user.id,
        username: user.username,
        email: user.email
      }
    });
  } catch (error) {
    res.status(500).json({ message: 'Server error', error: error.message });
  }
};

// Login user
exports.login = async (req, res) => {
  try {
    const { email, password } = req.body;

    // Find user
    const user = await User.findOne({ where: { email } });
    if (!user) {
      return res.status(401).json({ message: 'Invalid credentials' });
    }

    // Check password
    const isMatch = await bcrypt.compare(password, user.password_hash);
    if (!isMatch) {
      return res.status(401).json({ message: 'Invalid credentials' });
    }

    // Generate token
    const token = jwt.sign(
      { id: user.id, email: user.email },
      process.env.JWT_SECRET,
      { expiresIn: process.env.JWT_EXPIRE }
    );

    res.json({
      success: true,
      token,
      user: {
        id: user.id,
        username: user.username,
        email: user.email
      }
    });
  } catch (error) {
    res.status(500).json({ message: 'Server error', error: error.message });
  }
};
```

### Backend: Post Controller with S3 Upload

```javascript
// backend/src/controllers/postController.js
const Post = require('../models/Post');
const { uploadToS3 } = require('../utils/s3Upload');

// Create post with image
exports.createPost = async (req, res) => {
  try {
    const { content } = req.body;
    const userId = req.user.id;

    let imageUrl = null;

    // Upload image to S3 if provided
    if (req.file) {
      imageUrl = await uploadToS3(req.file);
    }

    // Create post
    const post = await Post.create({
      user_id: userId,
      content,
      image_url: imageUrl
    });

    res.status(201).json({
      success: true,
      post
    });
  } catch (error) {
    res.status(500).json({ message: 'Server error', error: error.message });
  }
};

// Get all posts with pagination
exports.getPosts = async (req, res) => {
  try {
    const page = parseInt(req.query.page) || 1;
    const limit = parseInt(req.query.limit) || 10;
    const offset = (page - 1) * limit;

    const posts = await Post.findAndCountAll({
      limit,
      offset,
      include: ['user', 'comments', 'likes'],
      order: [['created_at', 'DESC']]
    });

    res.json({
      success: true,
      posts: posts.rows,
      totalPages: Math.ceil(posts.count / limit),
      currentPage: page
    });
  } catch (error) {
    res.status(500).json({ message: 'Server error', error: error.message });
  }
};
```

### Backend: S3 Upload Utility

```javascript
// backend/src/utils/s3Upload.js
const AWS = require('aws-sdk');
const { v4: uuidv4 } = require('uuid');

const s3 = new AWS.S3({
  accessKeyId: process.env.AWS_ACCESS_KEY_ID,
  secretAccessKey: process.env.AWS_SECRET_ACCESS_KEY,
  region: process.env.AWS_REGION
});

exports.uploadToS3 = async (file) => {
  const fileExtension = file.originalname.split('.').pop();
  const fileName = `${uuidv4()}.${fileExtension}`;

  const params = {
    Bucket: process.env.S3_BUCKET_NAME,
    Key: `posts/${fileName}`,
    Body: file.buffer,
    ContentType: file.mimetype,
    ACL: 'public-read'
  };

  const result = await s3.upload(params).promise();
  return result.Location;
};
```

### Backend: JWT Authentication Middleware

```javascript
// backend/src/middleware/auth.js
const jwt = require('jsonwebtoken');
const User = require('../models/User');

module.exports = async (req, res, next) => {
  try {
    // Get token from header
    const token = req.header('Authorization')?.replace('Bearer ', '');

    if (!token) {
      return res.status(401).json({ message: 'No authentication token, access denied' });
    }

    // Verify token
    const decoded = jwt.verify(token, process.env.JWT_SECRET);

    // Find user
    const user = await User.findByPk(decoded.id);
    if (!user) {
      return res.status(401).json({ message: 'User not found' });
    }

    req.user = user;
    next();
  } catch (error) {
    res.status(401).json({ message: 'Token is not valid' });
  }
};
```

### Frontend: API Service

```javascript
// frontend/src/services/api.js
import axios from 'axios';

const API = axios.create({
  baseURL: process.env.REACT_APP_API_URL
});

// Add token to requests
API.interceptors.request.use((config) => {
  const token = localStorage.getItem('token');
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

export const authAPI = {
  register: (data) => API.post('/auth/register', data),
  login: (data) => API.post('/auth/login', data),
  getProfile: () => API.get('/auth/me'),
  updateProfile: (data) => API.put('/auth/profile', data)
};

export const postAPI = {
  getPosts: (page = 1) => API.get(`/posts?page=${page}`),
  getPost: (id) => API.get(`/posts/${id}`),
  createPost: (data) => API.post('/posts', data, {
    headers: { 'Content-Type': 'multipart/form-data' }
  }),
  updatePost: (id, data) => API.put(`/posts/${id}`, data),
  deletePost: (id) => API.delete(`/posts/${id}`),
  likePost: (id) => API.post(`/posts/${id}/like`),
  addComment: (id, data) => API.post(`/posts/${id}/comments`, data)
};

export default API;
```

### Frontend: React Post Component

```javascript
// frontend/src/components/Post/PostCard.jsx
import React, { useState } from 'react';
import { postAPI } from '../../services/api';

const PostCard = ({ post, currentUser, onUpdate }) => {
  const [liked, setLiked] = useState(post.userLiked);
  const [likesCount, setLikesCount] = useState(post.likes_count);
  const [showComments, setShowComments] = useState(false);

  const handleLike = async () => {
    try {
      await postAPI.likePost(post.id);
      setLiked(!liked);
      setLikesCount(liked ? likesCount - 1 : likesCount + 1);
    } catch (error) {
      console.error('Error liking post:', error);
    }
  };

  const handleDelete = async () => {
    if (window.confirm('Are you sure you want to delete this post?')) {
      try {
        await postAPI.deletePost(post.id);
        onUpdate();
      } catch (error) {
        console.error('Error deleting post:', error);
      }
    }
  };

  return (
    <div className="post-card">
      <div className="post-header">
        <img src={post.user.profile_image} alt={post.user.username} />
        <div>
          <h4>{post.user.username}</h4>
          <span>{new Date(post.created_at).toLocaleDateString()}</span>
        </div>
        {currentUser.id === post.user_id && (
          <button onClick={handleDelete}>Delete</button>
        )}
      </div>

      <div className="post-content">
        <p>{post.content}</p>
        {post.image_url && <img src={post.image_url} alt="Post" />}
      </div>

      <div className="post-actions">
        <button onClick={handleLike}>
          {liked ? '❤️' : '🤍'} {likesCount}
        </button>
        <button onClick={() => setShowComments(!showComments)}>
          💬 {post.comments_count}
        </button>
      </div>

      {showComments && (
        <CommentSection postId={post.id} comments={post.comments} />
      )}
    </div>
  );
};

export default PostCard;
```

### Frontend: Authentication Context

```javascript
// frontend/src/context/AuthContext.jsx
import React, { createContext, useState, useEffect } from 'react';
import { authAPI } from '../services/api';

export const AuthContext = createContext();

export const AuthProvider = ({ children }) => {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);
  const [token, setToken] = useState(localStorage.getItem('token'));

  useEffect(() => {
    if (token) {
      loadUser();
    } else {
      setLoading(false);
    }
  }, [token]);

  const loadUser = async () => {
    try {
      const response = await authAPI.getProfile();
      setUser(response.data.user);
    } catch (error) {
      console.error('Error loading user:', error);
      logout();
    } finally {
      setLoading(false);
    }
  };

  const login = async (credentials) => {
    const response = await authAPI.login(credentials);
    const { token, user } = response.data;
    localStorage.setItem('token', token);
    setToken(token);
    setUser(user);
    return response;
  };

  const register = async (userData) => {
    const response = await authAPI.register(userData);
    const { token, user } = response.data;
    localStorage.setItem('token', token);
    setToken(token);
    setUser(user);
    return response;
  };

  const logout = () => {
    localStorage.removeItem('token');
    setToken(null);
    setUser(null);
  };

  return (
    <AuthContext.Provider value={{ user, loading, login, register, logout }}>
      {children}
    </AuthContext.Provider>
  );
};
```

## 📊 Performance Optimization

### Caching Strategy
- **CloudFront CDN**: Cache static assets and images
- **Redis**: Cache frequently accessed data (user sessions, popular posts)
- **Database Indexing**: Index foreign keys and frequently queried columns

### Security Best Practices
- 🔒 HTTPS everywhere with SSL certificates
- 🔐 JWT tokens with expiration
- 🛡️ Input validation and sanitization
- 👮 CORS configuration
- 🔑 Environment variables for secrets
- 📊 Rate limiting on API endpoints

## 📦 Docker Configuration

```dockerfile
# Dockerfile for Backend
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install --production

COPY . .

EXPOSE 5000

CMD ["node", "src/app.js"]
```

## 📝 Testing

```bash
# Run backend tests
cd backend
npm test

# Run frontend tests
cd frontend
npm test

# Run E2E tests
npm run test:e2e
```

## 📈 Monitoring & Logging

- **CloudWatch**: Monitor AWS resources and application logs
- **Application Insights**: Track user behavior and performance
- **Error Tracking**: Implement Sentry or similar for error monitoring

## 👥 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🚀 Future Enhancements

- [ ] Real-time notifications with WebSockets
- [ ] Direct messaging between users
- [ ] User following/followers system
- [ ] Advanced search and filtering
- [ ] Mobile app (React Native)
- [ ] Video post support
- [ ] Stories feature
- [ ] Admin dashboard
- [ ] Analytics and insights

## 📞 Support

For support and questions:
- 📧 Email: support@yourdomain.com
- 🐛 Issues: [GitHub Issues](https://github.com/yourusername/social-media-app-aws/issues)
- 💬 Discussions: [GitHub Discussions](https://github.com/yourusername/social-media-app-aws/discussions)

## 🚀 Live Demo

**Coming Soon**: Deployed application link will be added here once the AWS deployment is complete.

---

Made with ❤️ by [Your Name]

**Note**: This is a learning project demonstrating full-stack development with AWS cloud deployment. Remember to follow AWS best practices and security guidelines when deploying to production.
