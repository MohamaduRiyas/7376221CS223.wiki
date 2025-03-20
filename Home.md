Social Media Analytics Platform Wiki
Home
Welcome to the Social Media Analytics Platform wiki! This project is a comprehensive tool for analyzing and visualizing social media data. Use this wiki to understand the project’s purpose, technologies, setup, and contributions.

[Overview](https://github.com/MohamaduRiyas/7376221CS223/wiki/_new#overview)
[Setup Guide](https://github.com/MohamaduRiyas/7376221CS223/wiki/_new#setup-guide)
[Features](https://github.com/MohamaduRiyas/7376221CS223/wiki/_new#features)
[API Documentation](https://github.com/MohamaduRiyas/7376221CS223/wiki/_new#api-documentation)
[Contributions](https://github.com/MohamaduRiyas/7376221CS223/wiki/_new#contributions)
Overview
The Social Media Analytics Platform aims to provide real-time insights into user behavior by analyzing trends, top contributors, and post engagement.

Technologies Used
Frontend: React.js
Backend: Node.js, Express.js
Database: MongoDB
Goals
Monitor and analyze social media trends.
Provide user-friendly visualizations for data insights.
Setup Guide
Follow these steps to set up and run the project locally.

Prerequisites
Node.js (v16 or above)
MongoDB (ensure the service is running)
Steps
Clone the repository:
bash
Copy
Edit
git clone https://github.com/MohamaduRiyas/7376221CS223.git
cd 7376221CS223
Install dependencies:
bash
Copy
Edit
npm install
cd backend && npm install
Start the backend server:
bash
Copy
Edit
node server.js
Start the frontend server:
bash
Copy
Edit
npm start
Open the app in your browser at http://localhost:3000.
Features
Trending Posts: View the most engaging posts.
Top Users: Analyze the users with the highest engagement.
Interactive UI: Responsive and intuitive design.
API Documentation
Endpoints
GET /api/posts
Fetches all posts.

POST /api/posts
Adds a new post.

GET /api/analytics/top-users
Retrieves top users by engagement.

GET /api/analytics/trending-posts
Lists trending posts based on metrics.

Sample Response
json
Copy
Edit
{
  "posts": [
    {
      "id": "12345",
      "title": "Post Title",
      "likes": 150,
      "comments": 25
    }
  ]
}