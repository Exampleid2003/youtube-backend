<<<<<<< HEAD
# Chai aur Code - Backend Project (Complete)

A complete production-ready backend for a YouTube-like video hosting platform, built following the [Chai aur Code](https://www.youtube.com/@chaiaurcode) YouTube series — including all assignments.

## 🚀 Tech Stack

- **Node.js** + **Express.js** — Server
- **MongoDB** + **Mongoose** — Database & ODM
- **JWT** — Authentication (Access + Refresh Tokens)
- **Bcrypt** — Password hashing
- **Cloudinary** — Media storage (videos, images)
- **Multer** — File upload handling

---

## 📁 Project Structure

```
src/
├── controllers/
│   ├── comment.controller.js
│   ├── dashboard.controller.js
│   ├── healthcheck.controller.js
│   ├── like.controller.js
│   ├── playlist.controller.js
│   ├── subscription.controller.js
│   ├── tweet.controller.js
│   ├── user.controller.js
│   └── video.controller.js
├── db/
│   └── index.js
├── middlewares/
│   ├── auth.middleware.js
│   └── multer.middleware.js
├── models/
│   ├── comment.model.js
│   ├── like.model.js
│   ├── playlist.model.js
│   ├── subscription.model.js
│   ├── tweet.model.js
│   ├── user.model.js
│   └── video.model.js
├── routes/
│   ├── comment.routes.js
│   ├── dashboard.routes.js
│   ├── healthcheck.routes.js
│   ├── like.routes.js
│   ├── playlist.routes.js
│   ├── subscription.routes.js
│   ├── tweet.routes.js
│   ├── user.routes.js
│   └── video.routes.js
├── utils/
│   ├── ApiError.js
│   ├── ApiResponse.js
│   ├── asyncHandler.js
│   └── cloudinary.js
├── app.js
├── constants.js
└── index.js
```

---

## ⚙️ Setup Instructions

### 1. Clone the repo
```bash
git clone https://github.com/YOUR_USERNAME/chai-backend.git
cd chai-backend
```

### 2. Install dependencies
```bash
npm install
```

### 3. Create `.env` file
Copy `.env.sample` to `.env` and fill in your values:
```bash
cp .env.sample .env
```

```env
PORT=8000
MONGODB_URI=mongodb+srv://<username>:<password>@cluster.mongodb.net
CORS_ORIGIN=*
ACCESS_TOKEN_SECRET=your_access_token_secret
ACCESS_TOKEN_EXPIRY=1d
REFRESH_TOKEN_SECRET=your_refresh_token_secret
REFRESH_TOKEN_EXPIRY=10d
CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
```

### 4. Run the server
```bash
npm run dev
```

Server will start at: `http://localhost:8000`

---

## 📡 API Endpoints

### Healthcheck
| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/v1/healthcheck` | Check server status |

### Users
| Method | Route | Auth | Description |
|--------|-------|------|-------------|
| POST | `/api/v1/users/register` | ❌ | Register new user |
| POST | `/api/v1/users/login` | ❌ | Login user |
| POST | `/api/v1/users/logout` | ✅ | Logout user |
| POST | `/api/v1/users/refresh-token` | ❌ | Refresh access token |
| POST | `/api/v1/users/change-password` | ✅ | Change password |
| GET | `/api/v1/users/current-user` | ✅ | Get current user |
| PATCH | `/api/v1/users/update-account` | ✅ | Update account details |
| PATCH | `/api/v1/users/avatar` | ✅ | Update avatar |
| PATCH | `/api/v1/users/cover-image` | ✅ | Update cover image |
| GET | `/api/v1/users/c/:username` | ✅ | Get channel profile |
| GET | `/api/v1/users/history` | ✅ | Get watch history |

### Videos
| Method | Route | Auth | Description |
|--------|-------|------|-------------|
| GET | `/api/v1/videos` | ✅ | Get all videos |
| POST | `/api/v1/videos` | ✅ | Publish a video |
| GET | `/api/v1/videos/:videoId` | ✅ | Get video by ID |
| PATCH | `/api/v1/videos/:videoId` | ✅ | Update video |
| DELETE | `/api/v1/videos/:videoId` | ✅ | Delete video |
| PATCH | `/api/v1/videos/toggle/publish/:videoId` | ✅ | Toggle publish status |

### Tweets
| Method | Route | Auth | Description |
|--------|-------|------|-------------|
| POST | `/api/v1/tweets` | ✅ | Create tweet |
| GET | `/api/v1/tweets/user/:userId` | ✅ | Get user tweets |
| PATCH | `/api/v1/tweets/:tweetId` | ✅ | Update tweet |
| DELETE | `/api/v1/tweets/:tweetId` | ✅ | Delete tweet |

### Subscriptions
| Method | Route | Auth | Description |
|--------|-------|------|-------------|
| POST | `/api/v1/subscriptions/c/:channelId` | ✅ | Toggle subscription |
| GET | `/api/v1/subscriptions/c/:channelId` | ✅ | Get channel subscribers |
| GET | `/api/v1/subscriptions/u/:subscriberId` | ✅ | Get subscribed channels |

### Comments
| Method | Route | Auth | Description |
|--------|-------|------|-------------|
| GET | `/api/v1/comments/:videoId` | ✅ | Get video comments |
| POST | `/api/v1/comments/:videoId` | ✅ | Add comment |
| PATCH | `/api/v1/comments/c/:commentId` | ✅ | Update comment |
| DELETE | `/api/v1/comments/c/:commentId` | ✅ | Delete comment |

### Likes
| Method | Route | Auth | Description |
|--------|-------|------|-------------|
| POST | `/api/v1/likes/toggle/v/:videoId` | ✅ | Toggle video like |
| POST | `/api/v1/likes/toggle/c/:commentId` | ✅ | Toggle comment like |
| POST | `/api/v1/likes/toggle/t/:tweetId` | ✅ | Toggle tweet like |
| GET | `/api/v1/likes/videos` | ✅ | Get liked videos |

### Playlists
| Method | Route | Auth | Description |
|--------|-------|------|-------------|
| POST | `/api/v1/playlist` | ✅ | Create playlist |
| GET | `/api/v1/playlist/:playlistId` | ✅ | Get playlist by ID |
| PATCH | `/api/v1/playlist/:playlistId` | ✅ | Update playlist |
| DELETE | `/api/v1/playlist/:playlistId` | ✅ | Delete playlist |
| PATCH | `/api/v1/playlist/add/:videoId/:playlistId` | ✅ | Add video to playlist |
| PATCH | `/api/v1/playlist/remove/:videoId/:playlistId` | ✅ | Remove video from playlist |
| GET | `/api/v1/playlist/user/:userId` | ✅ | Get user playlists |

### Dashboard
| Method | Route | Auth | Description |
|--------|-------|------|-------------|
| GET | `/api/v1/dashboard/stats` | ✅ | Get channel stats |
| GET | `/api/v1/dashboard/videos` | ✅ | Get channel videos |

---

## ✅ Features Completed (including all assignments)

- [x] User Authentication (Register, Login, Logout)
- [x] JWT Access + Refresh Tokens
- [x] Avatar & Cover Image upload via Cloudinary
- [x] Video Upload, Update, Delete
- [x] Toggle Video Publish Status
- [x] Watch History
- [x] **Tweet CRUD** *(Assignment)*
- [x] **Subscription System** *(Assignment)*
- [x] **Like System** (Videos, Comments, Tweets) *(Assignment)*
- [x] **Comment System** *(Assignment)*
- [x] **Playlist Management** *(Assignment)*
- [x] **Dashboard Stats** *(Assignment)*

---

=======
# youtube-backend
>>>>>>> ead7fc333c9ba792c7e0f8026a6192c100bd8d46
