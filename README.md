# ITE183 Lab 2 - WebSocket Server

A real-time WebSocket chat application built using Bonezegei Script Language (BSL) and the HTTP library.

## Project Description

This project demonstrates full-duplex communication using WebSocket technology. Multiple clients can connect to the server and exchange messages in real time.

## Features

- HTTP server running on port 8000
- WebSocket client connections
- Unique client IDs
- Welcome message for connected clients
- Real-time message broadcasting to all connected clients
- Client disconnection handling
- Custom 404 error page

## Technologies Used

- Bonezegei Script Language (BSL)
- WebSocket
- HTML
- CSS
- JavaScript
- GitHub Codespaces

## Project Structure

\`\`\`text
ITE183_Lab2_Websocket/
├── app.bzg
├── package.json
├── .gitattributes
├── LICENSE
├── README.md
├── lib/
│   ├── http.bzg
│   ├── http.json
│   └── http/
│       └── http.so
└── public/
    ├── index.html
    └── 404.html
\`\`\`

## Installation and Setup

1. Install Bonezegei Script Language.
2. Install the project dependencies:

   \`\`\`bash
   bzg install
   \`\`\`

3. Start the WebSocket server:

   \`\`\`bash
   bzg run
   \`\`\`

4. Open the forwarded port 8000 in your browser.

## Testing

1. Open the application in two or more browser windows.
2. Connect each browser to the WebSocket server.
3. Send a message from one browser.
4. Verify that the message appears in all connected browsers.
5. Visit an invalid route to check the custom 404 page.

## License

This project is licensed under the MIT License.
