# MERN Stack Requirements

This directory contains the npm dependency manifest for a MERN stack project.

## Requirements

- Node.js 20.19 or newer and npm
- MongoDB Community Server running locally, or a MongoDB Atlas database

## Install packages

Run this from the directory containing `package.json`:

```sh
npm install
```

The root `package.json` is the requirements manifest. It lists React and
React DOM for the client; Express, Mongoose, CORS, and dotenv for the API;
and Vite, its React plugin, Nodemon, and Concurrently as development tools.

MongoDB is a separate service and is not installed by npm. Install/start
MongoDB Community Server or create an Atlas cluster, then use its connection
URI in the MERN app's environment configuration.
