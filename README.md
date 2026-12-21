HEAD
# FSD Practical - Set 5: Task Manager

## Requirements
- Node.js installed
- MongoDB running locally on port 27017

## Run in VS Code terminal
1. Open this folder in VS Code.
2. Start MongoDB service / MongoDB Community Server.
3. Run: `npm install`
4. Run: `npm start`
5. Open: `http://localhost:3000`

## API endpoints
- `POST /api/tasks` - add task (JSON: `{ "title": "Study", "priority": "High" }`)
- `GET /api/tasks` - list all tasks
- `PUT /api/tasks/:id` - update task fields, e.g. `{ "done": true }`
- `DELETE /api/tasks/:id` - delete task

Database: `task_manager`, collection: `tasks`.

# FSD_MT2_SUMIT_AWASTHI_1195_SET5
9d1e4583758fa76d6a9b370e7aab2a575d0a09f8
