# 📚 Vocabulary MCP Client

A simple and lightweight MCP (Model Context Protocol) client for managing your personal vocabulary collection.

## ✨ Features

- **Add Words**: Build your personal vocabulary database
- **Random Practice**: Get random words for practice sessions
- **Local Storage**: All data stays on your machine
- **MCP Compatible**: Works seamlessly with Claude and other MCP clients

## 🚀 Quick Start
```bash
# Clone the repository
git clone https://github.com/abipriya-rajendran/vocab-mcp-client.git
cd vocab-mcp-client

# Install dependencies
mvn clean install

# Change the server configuration
MCP Server: https://github.com/abipriya-rajendran/vocab-mcp-server
Generate ther MCP server jar file and make sure to update the path in mcp-servers-config.json

# Run the application
mvn spring-boot:run
```

## 🎯 Usage

### Get a random word for practice along with the meaning and simple sentences to practice
```curl --location 'http://localhost:8080/v1/chat?query=Get%20me%20a%20random%20vocabulary%20from%20my%20list%20and%20give%20it%27s%20meaning%20and%203%20simple%20sentences%20using%20the%20fetched%20vocabulary'```
<img width="1050" height="680" alt="image" src="https://github.com/user-attachments/assets/022b17e4-d65c-49df-be99-cd9df8cc7a21" />

### Add a new word
```curl --location 'http://localhost:8080/v1/chat?query=Add%20social%20butterfly%20and%20stay%20in%20to%20my%20vocabulary%20list'```
<img width="1052" height="620" alt="image" src="https://github.com/user-attachments/assets/fd07b7b7-7e32-4536-bfd7-bae79a53b885" />

## 📝 Perfect For

- Language learners expanding their vocabulary
- Students preparing for standardized tests
- Anyone building a personal word collection
- Practice sessions with spaced repetition




