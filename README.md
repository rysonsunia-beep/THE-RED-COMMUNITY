# THE RED COMMUNITY

A persistent, modern comment website using MongoDB Atlas and Vercel!

## Folder Structure
- **/api/comments.js** – Vercel serverless API for persistent comments
- **/public/log.png** – your logo (replace with your real image!)
- **/public/default-theme.jpg** – default theme photo
- **/src/App.jsx** – main React code (use as entry file for Vite/React app)
- **/src/main.jsx** – standard React Vite entry point

## How to Run Locally

1. Clone the repo, then:
    ```
    npm install
    npm run dev
    ```
2. Open http://localhost:5173

## Persistent Comments (MongoDB Atlas Setup)
1. Sign up at https://mongodb.com/cloud/atlas/register (FREE tier).
2. Create cluster, add DB user "redcommunity" (or anything), allow access from anywhere for testing.
3. In Vercel project dashboard, set environment variable:
    ```
    MONGODB_URI=mongodb+srv://USER:PASSWORD@cluster0.abcde.mongodb.net/?retryWrites=true&w=majority
    ```
   Replace USER, PASSWORD with your credentials.

4. Deploy on [vercel.com/import](https://vercel.com/import) and enjoy!

## NOTE
- Comments are persistent and shared from anywhere!