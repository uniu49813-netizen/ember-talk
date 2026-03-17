# Ember Talk Chat Server

## Overview
This repository contains the chat server for the Ember Talk application. The chat server is designed to provide real-time messaging capabilities, allowing users to communicate in various channels.

## Features
- **Real-time messaging**: Supports instant message delivery using WebSocket.
- **Channel support**: Create and join different channels to facilitate group conversations.
- **User authentication**: Secure your chat server with user authentication.
- **Message history**: Keeps track of messages sent in each channel for a defined period.

## Installation Instructions
To set up the chat server, follow these steps:

1. Clone the repository:
   ```bash
   git clone https://github.com/uniu49813-netizen/ember-talk.git
   cd ember-talk
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Configure environment variables:
   Create a `.env` file in the root of the project and include the following:
   ```env
   PORT=3000
   DB_CONNECTION_STRING=mongodb://localhost:27017/chat
   JWT_SECRET=your_jwt_secret
   ```

4. Start the server:
   ```bash
   npm start
   ```

The server will now be running on `http://localhost:3000`.

## API Documentation
### Endpoints
- **POST /api/login**: Login a user and receive a JWT token.
- **GET /api/channels**: Retrieve a list of channels.
- **POST /api/channels**: Create a new channel.
- **GET /api/channels/:id/messages**: Retrieve messages from a specific channel.
- **POST /api/channels/:id/messages**: Send a message to a specific channel.

### Example Request
To send a message to a channel, use the following cURL command:
```bash
curl -X POST http://localhost:3000/api/channels/{channelId}/messages \
-H "Authorization: Bearer {your_jwt_token}" \
-H "Content-Type: application/json" \
-d '{"text":"Hello World!"}'
```

## Conclusion
This README should help you understand how to set up and interact with the Ember Talk chat server. For further assistance, please refer to the [documentation](https://your.documentation.link).