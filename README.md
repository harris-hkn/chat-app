# Study Buddy

Live demo: Replace this line with the production URL from Vercel.

A chat app extended from the [course starter](https://github.com/saqibbedar/WAD-324-TA/tree/main/Session-4/ai-app).

## Features

1. The system prompt gives Gemini a tutoring role with simple examples and practice questions.
2. MongoDB stores each question and answer. The app sends the latest 20 exchanges in order with the next question. A browser cookie identifies the conversation for 30 days. Clearing the cookie loses access to earlier chats. Records remain in MongoDB.
3. The dropdown lets you switch Gemini models. Each answer displays the model used.

## Tech stack

Node.js, Express, EJS, Mongoose, MongoDB Atlas, Vercel AI SDK, Google Gemini and Vercel.

## Environment variables

* MONGO_URI
* GOOGLE_GENERATIVE_AI_API_KEY

## Run locally

1. Install Node.js 24 and open the folder containing package.json.
2. Run `npm ci`.
3. Copy .env.example to .env and fill in your MongoDB connection string and Gemini key. Allow your current IP in Atlas.
4. Run `npm start` and visit http://localhost:3000.
5. Run `npm test` for offline checks with simulated services.

## Deployment

Import the repository into Vercel, set both environment variables, allow database access from the deployment and deploy. Test both models using the production link. This is a classroom demo without login or usage limits. Avoid sensitive data and monitor API usage.
