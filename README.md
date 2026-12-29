# 3W Chat App 2.0

Full-stack real-time chat project with a React/Vite client and an Express backend. The API mounts authentication and messaging routes; Socket.IO supports real-time communication.

## Project structure

- `backend/` — Backend API
- `client/` — Client application

## Run locally

Install Node.js and npm. Use the repository's existing lockfiles and configure any required services before starting.


```bash
git clone https://github.com/sumitkshatrya/3W-Chat-App-2.0.git
cd 3W-Chat-App-2.0
```
### backend


```bash
cd backend
npm install
npm run dev
```
Run this component in its own terminal from the repository root.

### client


```bash
cd client
npm install
npm run dev
```
Run this component in its own terminal from the repository root.

Available checks: `npm run build`, `npm run lint`, `npm run preview`.

### Configuration

Before starting the application, create local environment files from the checked-in placeholder templates (run from the repository root in Git Bash):

```bash
cp backend/.env.example backend/.env
```

On Windows PowerShell, use `Copy-Item` instead of `cp`. Fill the local files with your own development configuration. Set the equivalent environment variables in the deployment provider's environment/secret settings before deploying. Do not commit `.env` files or paste real credentials into documentation.

## Technology

`react` · `react-router-dom` · `vite` · `express` · `mongoose` · `socket.io` · `cloudinary` · `zustand` · `jsonwebtoken`

## Verification

Start the backend and client, register or log in using test accounts, then check message delivery between two sessions.

The commands above are defined by the repository. Build and runtime results should be checked in the target environment before deployment.

## Maintenance

Keep changes focused, document configuration requirements, and follow the [commit and review conventions](https://github.com/sumitkshatrya/sumitkshatrya/blob/main/CONTRIBUTING.md). Report reproducible bugs through the repository's issue tracker without including credentials or personal data.
