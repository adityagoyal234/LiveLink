# Deployment Guide

## 1. Prepare Your Own GitHub Repository

This project is currently split into:

- `client`: React/Vite frontend
- `server`: Express, Socket.IO, MongoDB, Cloudinary backend

Before pushing, keep these files private:

- `.env`
- `client/.env`
- `server/.env`
- `node_modules`
- `client/dist`

The root `.gitignore` already excludes them.

Create and push your own repository:

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```

## 2. Create External Services

### MongoDB Atlas

Create an Atlas cluster and database user. Use a connection string with the database name included:

```txt
mongodb+srv://USERNAME:PASSWORD@CLUSTER_HOST/chat-app?retryWrites=true&w=majority
```

For network access during first deploy, allow access from anywhere with `0.0.0.0/0`, or configure Atlas with Render outbound IPs after the Render backend service exists.

### Cloudinary

Create a Cloudinary account and copy:

- Cloud name
- API key
- API secret

## 3. Deploy Backend on Render

Create a Render Web Service:

- Root Directory: `server`
- Runtime: Node
- Build Command: `npm install`
- Start Command: `npm start`

Environment variables:

```txt
MONGODB_URI=your-full-mongodb-atlas-uri
JWT_SECRET=your-long-random-secret
CLOUDINARY_CLOUD_NAME=your-cloud-name
CLOUDINARY_API_KEY=your-api-key
CLOUDINARY_API_SECRET=your-api-secret
```

After deploy, test:

```txt
https://YOUR-BACKEND.onrender.com/api/status
```

It should return:

```txt
Server is live
```

## 4. Deploy Frontend on Render

Create a Render Static Site:

- Root Directory: `client`
- Build Command: `npm install && npm run build`
- Publish Directory: `dist`

Environment variables:

```txt
VITE_BACKEND_URL=https://YOUR-BACKEND.onrender.com
```

Redeploy the frontend after setting `VITE_BACKEND_URL`, because Vite reads this during build.

## 5. Optional Blueprint

This repo includes `render.yaml`, so you can also create a Render Blueprint. You will still need to fill in the secret values in Render because they are intentionally not stored in Git.
