# TaskMatrix

TaskMatrix is an Agile project management web app for small software teams. Teams create projects, assign and prioritise tasks, move them across a Kanban board and see changes in a live activity feed.

**Track:** Fullstack

## Tech stack
- Frontend: React (Vite), Tailwind CSS, shadcn/ui, React Router, dnd-kit
- Backend: Node.js, Express, Socket.io, node-cron
- Database: MongoDB Atlas, Mongoose
- Auth: JWT, bcrypt
- Deployment (planned): Vercel (frontend), Render (backend)

## Core features
**P0 (MVP)**
1. Signup and login
2. Project creation and member management with Admin and Member roles
3. Task create, view, edit and delete
4. Drag-and-drop Kanban board (To do, In progress, Done)
5. Task assignment and priority tags

**P1**
1. Real-time activity feed
2. Due dates with a scheduled job that flags overdue tasks
3. Task comments and filters

**P2 (later)**
- AI help with writing task descriptions

**Out of scope:** payments, video calls, chat.

## Roles
| Action | Admin | Member |
|---|---|---|
| Manage members, delete project | Yes | No |
| Create and edit tasks | Yes | Yes |
| Delete tasks | Yes | Only own |

Roles are stored per project in `projects.members`.

## Wireframes
Figma: **ADD_PUBLIC_FIGMA_LINK_HERE**

![Login](docs/01-login.png)
![Kanban board](docs/02-board.png)
![Task details](docs/03-task.png)

## Database design (ERD)
![ERD](docs/erd.png)

- Four collections: `users`, `projects`, `tasks`, `activities`.
- Members are embedded in a project because teams are small and always loaded with it.
- Tasks are a separate collection because they grow in number and change often.
- Comments are embedded in tasks for the MVP.

## Planned API
| Method | Endpoint |
|---|---|
| POST | /api/auth/signup, /api/auth/login |
| GET, POST | /api/projects |
| PATCH, DELETE | /api/projects/:id |
| GET, POST | /api/projects/:id/tasks |
| PATCH, DELETE | /api/tasks/:id |
| POST | /api/tasks/:id/comments |
| GET | /api/projects/:id/activity |

## Roadmap
Sprint 14: MVP. Sprint 15: full CRUD. Sprint 16: AI and UX polish. Sprint 17: CI/CD and go-live.
