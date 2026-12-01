Null & Void – Peer Tutoring & Study Groups
CSC443 – Web Programming, Fall 2026 – Final Project (Phase 1 Frontend + Phase 2 Full-Stack)
	Link
Live frontend	https://peer-tutoring-platform-five.vercel.app/
Live backend API	https://peer-tutoring-api.onrender.com/
Swagger API docs	https://peer-tutoring-api.onrender.com/api-docs
Repository	https://github.com/MouhamadHotait/Peer-Tutoring-Platform
Demo account: `demo@lau.edu` / `demo1234`
> The backend runs on Render's free plan, which sleeps when idle. The first request after a while can take about 50 seconds; after that it is fast.
Team
Mouhamad K. Hotait (team leader)
Talal A. Jaafar
Mohamad A. Moubarak
Jad A. Yazbek
Topic and Entities
Topic: Peer Tutoring & Study Groups. Students offer tutoring or open study sessions for specific courses, and other students join them. The demo is limited to Computer Science and Mathematics courses.
Sessions (primary entity): tutoring or study-group sessions for a course. Each session belongs to a host (a user) and a course, and has a list of attendees (users).
Courses: university courses the sessions are about.
Users / Tutors: students who host or join sessions. A tutor is simply a user who hosts sessions.
Tech Stack
Frontend: React (Vite), React Router, Tailwind CSS, deployed on Vercel
Backend: Node.js, Express.js, deployed on Render
Database: MongoDB Atlas with Mongoose
Authentication: JSON Web Tokens (jsonwebtoken), password hashing with bcrypt (bcryptjs)
API documentation: Swagger (swagger-jsdoc, swagger-ui-express)
Version control: Git & GitHub (one repository: frontend in the root, backend in `backend/`)
Database Schema
```
User                         Session                              Course
-----------------------      -----------------------------------  ----------------------
_id                          _id                                  _id
name        (required)       title        (required)              code     (required, unique)
email       (required,       course   ──► Course (required)       name     (required)
             unique)         host     ──► User   (required)       subject  (required)
password    (bcrypt hash)    attendees ─► [User]
major                        type     ('tutoring' | 'study-group')
bio                          mode     ('online' | 'in-person')
createdAt, updatedAt         date, time, location, capacity, description
                             createdAt, updatedAt
```
Run Locally
Requirements: Node.js, Git, and a MongoDB database (for example a free MongoDB Atlas cluster).
1. Clone
```bash
git clone https://github.com/MouhamadHotait/Peer-Tutoring-Platform.git
cd Peer-Tutoring-Platform
```
2. Backend
```bash
cd backend
npm install
```
Create a file `backend/.env`:
```
MONGO_URI=mongodb+srv://<user>:<password>@<cluster>/peer-tutoring
JWT_SECRET=any_long_random_secret
JWT_EXPIRES_IN=7d
PORT=5000
```
Start it:
```bash
npm run dev
```
The API runs on http://localhost:5000 and the Swagger docs on http://localhost:5000/api-docs.
> Courses are read from the `courses` collection. Our hosted database already contains them. If you use your own database, insert course documents (`code`, `name`, `subject`) into `courses` so the course dropdowns are filled.
3. Frontend
Open a second terminal in the project root:
```bash
npm install
```
Create a file `.env` in the project root:
```
VITE_API_URL=http://localhost:5000/api
```
Start it:
```bash
npm run dev
```
Then open http://localhost:5173
API Documentation
Base URL: `https://peer-tutoring-api.onrender.com/api` (locally `http://localhost:5000/api`).
All bodies are JSON. Interactive docs: Swagger.
Authentication: protected routes need the header `Authorization: Bearer <token>`, using the token returned by register or login. Errors are always returned as `{ "message": "..." }`.
Code	Meaning
400	Invalid or missing data, or invalid id
401	Not logged in, or invalid/expired token
403	Logged in but not allowed (not the owner)
404	Not found
409	Email already registered
Overview
Method	Endpoint	Auth	Description
GET	`/health`	Public	Check that the API is running
POST	`/auth/register`	Public	Create an account, returns user + token
POST	`/auth/login`	Public	Log in, returns user + token
GET	`/courses`	Public	All courses
GET	`/sessions`	Public	All sessions
GET	`/sessions/:id`	Public	One session
GET	`/sessions/mine`	JWT	Sessions I host and sessions I joined
POST	`/sessions`	JWT	Create a session (I become the host)
PUT	`/sessions/:id`	JWT + host only	Edit a session
DELETE	`/sessions/:id`	JWT + host only	Cancel a session
POST	`/sessions/:id/join`	JWT	Join a session
POST	`/sessions/:id/leave`	JWT	Leave a session
GET	`/users/:id`	Public	A user's profile and the sessions they host
PUT	`/users/:id`	JWT + own account only	Update my profile
DELETE	`/users/:id`	JWT + own account only	Delete my account
Auth
POST `/auth/register`: Public
Request:
```json
{ "name": "Sara Mansour", "email": "sara@lau.edu", "password": "sara12345", "major": "Computer Science", "bio": "optional" }
```
Response `201`:
```json
{ "user": { "_id": "...", "name": "Sara Mansour", "email": "sara@lau.edu", "major": "Computer Science", "bio": "" }, "token": "eyJhbGciOi..." }
```
Errors: `400` missing field or password shorter than 8 characters, `409` email already in use.
POST `/auth/login`: Public
Request:
```json
{ "email": "demo@lau.edu", "password": "demo1234" }
```
Response `200`: same shape as register (`{ user, token }`).
Errors: `400` missing email or password, `401` incorrect email or password.
> Passwords are hashed with bcrypt before being saved, and are never returned in any response.
Courses
GET `/courses`: Public. Response `200`: array of courses sorted by code.
```json
[ { "_id": "...", "code": "CSC443", "name": "Web Programming", "subject": "Computer Science" } ]
```
Sessions
A session object looks like this (course and host are attached):
```json
{
  "_id": "...",
  "title": "Web Programming Final Review",
  "course": { "_id": "...", "code": "CSC443", "name": "Web Programming", "subject": "Computer Science" },
  "host": { "_id": "...", "name": "Demo Student", "major": "Computer Science" },
  "type": "tutoring",
  "date": "2026-12-10",
  "time": "17:00",
  "mode": "online",
  "location": "https://meet.google.com/abc-defg-hij",
  "capacity": 10,
  "attendees": ["..."],
  "description": "We go over Express, MongoDB and JWT before the final."
}
```
GET `/sessions`: Public. Response `200`: array of sessions, soonest first.
GET `/sessions/:id`: Public. Response `200`: one session, with attendee names attached. Errors: `404`.
GET `/sessions/mine`: JWT. Response `200`:
```json
{ "hosting": [ /* sessions I host */ ], "joined": [ /* sessions I joined */ ] }
```
POST `/sessions`: JWT. The host is taken from the token, never from the body.
Request:
```json
{ "title": "Calculus II Study Group", "course": "<courseId>", "type": "study-group", "date": "2026-12-12", "time": "14:30", "mode": "in-person", "location": "Library, Room 204", "capacity": 8, "description": "Practice integrals and series before the final." }
```
Response `201`: the created session. Errors: `400` invalid field, unknown course, or capacity not between 2 and 50; `401`.
PUT `/sessions/:id`: JWT, host only. Request: same body as create. Response `200`: the updated session.
Errors: `400` (also if capacity is lower than the number of attendees), `401`, `403` not the host, `404`.
DELETE `/sessions/:id`: JWT, host only. Response `200`: `{ "message": "Session cancelled" }`. Errors: `401`, `403`, `404`.
POST `/sessions/:id/join`: JWT. No body. Response `200`: the updated session.
Errors: `400` you are the host, already joined, or session full; `401`; `404`.
POST `/sessions/:id/leave`: JWT. No body. Response `200`: the updated session. Errors: `400` not joined, `401`, `404`.
Users
GET `/users/:id`: Public. Response `200`:
```json
{ "user": { "_id": "...", "name": "...", "email": "...", "major": "...", "bio": "..." }, "sessions": [ /* sessions this user hosts */ ] }
```
Errors: `404`.
PUT `/users/:id`: JWT, own account only. Only `name`, `major` and `bio` can change.
Request:
```json
{ "name": "Sara Mansour", "major": "Mathematics", "bio": "Happy to help with Calculus." }
```
Response `200`: the updated user. Errors: `400`, `401`, `403`.
DELETE `/users/:id`: JWT, own account only. Also deletes the sessions the user hosts and removes them from sessions they joined. Response `200`: `{ "message": "Account deleted" }`. Errors: `401`, `403`.
How the Frontend Talks to the Backend
All requests go through one helper, `src/api/client.js` (`apiRequest`). It adds the JWT from `localStorage` to every request and turns backend errors into readable messages.
`AuthContext` handles register, login and logout, and keeps the logged-in user and token after a refresh.
Every page loads its data from the API and shows a loading indicator while waiting and an error message (with "Try again" where useful) if a request fails. Forms show "Saving...", "Creating..." or "Logging in..." while submitting.
Pages also hide actions the user is not allowed to do (for example, Edit and Cancel only appear for the host), and the backend enforces the same rules.
Contributions
Member	Pages	Phase 1 (frontend)	Phase 2 (backend + integration)
Hotait	Homepage, Session List	Project setup, routing, navbar, theme toggle, mock data, contexts, shared components, Aero design system, Vercel deployment, Homepage and Session List pages	Shared backend: Express server, MongoDB connection, User/Session/Course models, bcrypt and JWT, `protect` and ownership middleware, logger, error handler, Swagger setup, frontend API client and AuthContext, Render deployment. `GET /sessions` and `GET /courses`, and connected Homepage and Session List to the API
Jaafar	Session Details, Tutor Profile	Session Details and Tutor Profile pages	`GET /sessions/:id`, join and leave, `GET`/`PUT`/`DELETE /users/:id`, and connected Session Details and Tutor Profile to the API
Moubarak	Create/Edit Session, My Sessions	Session Form and My Sessions dashboard	`POST`/`PUT`/`DELETE /sessions`, `GET /sessions/mine`, and connected Session Form and My Sessions to the API
Yazbek	Login, Register	Login and Register pages	`POST /auth/register` and `POST /auth/login`, and connected Login and Register to the API
Technical Challenges
Route order conflict. `GET /sessions/mine` was being caught by `GET /sessions/:id`, which treated `"mine"` as a session id. We fixed it by registering the routes that contain `/sessions/mine` before the routes with `/sessions/:id` in `server.js`.
From mock ids to MongoDB ids. In Phase 1, every item had a numeric `id` (1, 2, 3), and pages looked up related data with helpers. MongoDB uses string `_id`s and returns the course and host already attached (`populate`). Every page had to be updated to use `_id` and the attached objects, and the old mock data and helpers were removed.
Passwords hashed twice. Hashing the password both in the register route and in the User model would hash it twice, so login would always fail. We hash only once, in the model's `pre('save')` hook, and compare with `bcrypt.compare` at login.
Four people working on one backend. To avoid merge conflicts, each member got their own route file (`homeSessionList.js`, `detailsProfile.js`, `sessionForm.js`, `auth.js`) and their own branch, while the leader built the shared parts (models, middleware, Swagger, API client) first.
Team Rules
Never push to `main`. Work on your branch and open a pull request; the leader reviews and merges.
Only edit your own page and route files. Ask the leader before changing shared files (`App.jsx`, `Navbar`, `context/`, `api/`, `index.css`, backend `models/`, `middleware/`, `config/`).
Pages call the backend through `apiRequest` in `src/api/client.js`, never with a raw `fetch`.
Use the shared `Button`, `Input`, `Loading` and `Alert` components, the Aero classes from `index.css` (`aero-glass`, `aero-pane`, `aero-glass-text`, `aero-badge`...), and the palette colors (`brand-...`, `accent-...`). Never hard-code colors.
Mobile-first: phone styles first, then `md:` and `lg:`. Add `dark:` classes. Test on phone, iPad, and laptop sizes before a pull request.
Every input has a label, every image has alt text.
Never commit `.env` files or secrets.
Small commits with clear messages.
Screenshots
Homepage
![Homepage](screenshots/home.png)
Session List with filters
![Session list filtered to online sessions](screenshots/session-list.png)
Session Details
![Session details page](screenshots/session-details.png)
Tutor Profile
![Tutor profile page](screenshots/tutor-profile.png)
Form validation
![Host a session form showing validation errors](screenshots/form-validation.png)
My Sessions dashboard
![My Sessions dashboard](screenshots/my-sessions.png)
Dark mode
![Homepage in dark mode](screenshots/dark-mode.png)
Mobile
![Mobile view in dark mode](screenshots/mobile-dark.png)
![Mobile view with the menu open](screenshots/mobile-menu.png)
Swagger API documentation
![Swagger API documentation](screenshots/swagger.png)
