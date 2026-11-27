# ITE183 Lab 2 - WebSocket Server

This project contains a simple WebSocket server and browser client built with Bonezegei. It serves an HTML chat-style interface on port `8000`, accepts WebSocket messages, and broadcasts each message to every connected client.

## Features

- HTTP server on port `8000`
- WebSocket server for real-time messaging
- Browser-based WebSocket test client
- Welcome message when a client connects
- Message broadcasting to all connected clients
- Custom 404 page for unknown routes

## Requirements

- The `bonezegei` runtime/CLI
- A modern web browser

## Installation

Install the project dependencies:

```powershell
bzg install
```

## Running the Application

Start the server with:

```powershell
bzg run
```

Then open:

```text
http://localhost:8000
```

The WebSocket client connects to:

```text
ws://localhost:8000
```

Keep the terminal open while using the application. Press `Ctrl+C` to stop the server.

## Using the Client

1. Open `http://localhost:8000` in a browser.
2. Wait for the status to show that the client is connected.
3. Enter a message in the input field.
4. Click **Send** or press **Enter**.
5. The message appears in the log and is sent to all connected WebSocket clients.

Open the page in multiple browser windows or tabs to test message broadcasting.

## HTTP Routes

| Route | Result |
| --- | --- |
| `/` | Displays the WebSocket test client |
| Any other route | Displays the custom 404 page |

## Project Structure

```text
public/
  index.html  - WebSocket browser client
  404.html    - Custom 404 page
app.bzg       - HTTP and WebSocket server configuration
lib/
  http.bzg    - Loads the native HTTP library
package.json  - scripts and project metadata
```

## How It Works

The server is created on port `8000` in [app.bzg](app.bzg). It:

- Sends `public/index.html` for the `/` route
- Sends `public/404.html` for unknown routes
- Sends a welcome message after a WebSocket connection
- Broadcasts received messages to every connected client
