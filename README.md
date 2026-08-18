# WhatsApp Testing UI

This is a web-based testing interface for WhatsApp Chatbots. It allows developers and testers to simulate WhatsApp conversations easily without interacting with actual devices.

## Requirements
- Node.js (v14 or higher)

## Setup

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Environment Variables:**
   Create a `.env` file in the root of this project and add any required configuration variables. For example:
   ```env
   PORT=3000
   ```

3. **Run the server:**
   ```bash
   npm start
   ```

4. **Access the UI:**
   Open your browser and navigate to `http://localhost:3000` (or whatever port you specified).

## Usage
Simply type your messages in the chat interface to simulate WhatsApp webhook events. The responses from your webhook/bot will appear in the chat window.
