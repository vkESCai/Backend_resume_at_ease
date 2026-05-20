# Resume at Ease — Backend

A REST API for the Resume at Ease app. Handles user auth, resume management, and AI-powered content generation.

---

## Tech Stack

- **Node.js + Express** — Server & routing
- **MongoDB + Mongoose** — Database
- **JWT + bcrypt** — Authentication & password hashing
- **OpenAI API** — AI content enhancement & resume parsing
- **ImageKit** — Profile image upload & transformation
- **Multer** — File upload handling

---

## Project Structure

```
backend/
├── configs/         # OpenAI, ImageKit, Multer setup
├── controllers/     # Business logic (ai, resume, user)
├── middlewares/     # JWT auth middleware
├── models/          # Mongoose schemas (User, Resume)
├── routes/          # Route definitions
└── server.js        # Entry point
```

---

## Getting Started

```bash
npm install
npm run dev
```

Create a `.env` file:

```env
PORT=5000
MONGODB_URI=your_mongodb_uri
JWT_SECRET=your_jwt_secret
OPENAI_API_KEY=your_openai_key
OPENAI_MODEL=gpt-4o-mini
IMAGEKIT_PUBLIC_KEY=your_key
IMAGEKIT_PRIVATE_KEY=your_key
IMAGEKIT_URL_ENDPOINT=your_endpoint
```

---

## API Routes

### Users `/api/users`

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/register` | ❌ | Register new user |
| POST | `/login` | ❌ | Login & get token |
| GET | `/data` | ✅ | Get current user |
| GET | `/resumes` | ✅ | Get all user resumes |

### Resumes `/api/resumes`

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/create` | ✅ | Create blank resume |
| PUT | `/update` | ✅ | Update resume + image upload |
| DELETE | `/delete/:resumeId` | ✅ | Delete a resume |
| GET | `/get/:resumeId` | ✅ | Get resume (private) |
| GET | `/public/:resumeId` | ❌ | Get resume (public) |

### AI `/api/ai`

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/enhance-pro-sum` | ✅ | Enhance professional summary |
| POST | `/enhance-job-desc` | ✅ | Enhance job description |
| POST | `/upload-resume` | ✅ | Parse resume text & extract data |

---

## Authentication

Protected routes require a JWT token in the request header:

```
Authorization: <your_token>
```

---

## GitHub

[https://github.com/vkESCai/Backend_resume_at_ease](https://github.com/vkESCai/Backend_resume_at_ease)
