#  Kletos: The Everyday AI

## Overview

**Kletos** is an interactive AI chatbot built using JavaFX and the Google Gemini API. It allows users to communicate with an AI through a user-friendly interface, where they can send text inputs and receive responses. This project is designed to demonstrate how JavaFX can be used to build a desktop application that communicates with an AI service for natural language processing.

This application uses the **Google Gemini API** to generate content based on user input. The chatbot interface is built using JavaFX components such as TextArea, TextField, Button, and WebView. 

---

## Features

- **Chat Interface**: Users can interact with Kletos by typing messages and receiving responses from the AI.
- **Responsive Design**: Built with JavaFX for a smooth user experience and modern design.
- **WebView**: Displays an embedded HTML page with styling and information about Kletos.
- **Real-Time AI Responses**: Communicates with the Google Gemini API to generate AI responses to user inputs.
- **Custom Styling**: Customizable styles via external CSS.

---

## Requirements

To run **Kletos**, you need the following:

- **Java 17+**: This project requires Java 17 or later to run.
- **Maven**: This project uses Maven as the build tool to manage dependencies (e.g., JavaFX and the HTTP client).
- **Internet Connection**: Since Kletos uses the Google Gemini API, an active internet connection is required to fetch AI responses.

---

## Setup and Installation

1. **Clone the Repository**:
   Clone the repository to your local machine using Git:
   ```bash
   git clone https://github.com/your-username/kletos.git
   ```

2. **Setup Maven Dependencies**:
   Ensure that Maven is installed on your system. If it’s not installed, you can download it from [[here](https://maven.apache.org/download.cgi)](https://maven.apache.org/download.cgi).

   To install dependencies:
   ```bash
   mvn clean install
   ```

3. **API Key**:
   Replace the existing API key in the `UIBuild.java` file with your own **Google Gemini API key**:
   ```java
   private static final String API_KEY = "YOUR_API_KEY";
   ```

   You can obtain the API key by following the instructions in the [[Google Gemini API documentation](https://cloud.google.com/ai)](https://cloud.google.com/ai).

4. **Running the Application**:
   After setting up the API key and dependencies, you can run the application using the following command:
   ```bash
   mvn javafx:run
   ```

   Alternatively, you can run the `UIBuild.java` class directly from your IDE.

---

## Project Structure

The project structure is as follows:

```
/Kletos
├── /src
│   ├── /main
│   │   ├── /java
│   │   │   ├── /org/example/kletos
│   │   │   │   └── UIBuild.java
│   │   ├── /resources
│   │   │   └── K1.css
├── pom.xml
└── README.md
```

- **`UIBuild.java`**: Main JavaFX application class where the UI is created and where interaction with the Google Gemini API happens.
- **`K1.css`**: The CSS file for styling the application interface (used to style the chat interface, buttons, etc.).
- **`pom.xml`**: Maven configuration file that manages dependencies and build configurations.

---

## How It Works

1. **User Interface**:
   The application provides a simple interface:
   - **TextArea**: Displays the conversation history between the user and the AI.
   - **TextField**: Accepts user input for messages.
   - **Button**: Sends the user's message to the AI and triggers a response.

2. **WebView**:
   Displays a small webpage in the app that introduces Kletos with custom HTML content.

3. **AI Communication**:
   When a user sends a message, the application uses a separate thread to send the message to the **Google Gemini API** and fetches the response. The response is then displayed in the `TextArea`.

4. **Asynchronous Behavior**:
   The AI response is retrieved asynchronously so that the user interface remains responsive while waiting for the response.

---

## Example Workflow

1. **Launch the application**.
2. **Enter a message** in the text field (e.g., "Hello, Kletos!").
3. **Click the send button** or press `Enter`.
4. The application sends the message to the Gemini API, waits for a response, and then displays the AI's reply in the conversation area.

Example of a conversation:

```
You: Hello, Kletos!
Kletos: Hello! How can I assist you today?
```

---

<img width="1440" alt="Screenshot 2024-12-19 at 8 39 04 PM" src="https://github.com/user-attachments/assets/ae9c13c8-3e62-49b7-9c57-42a4fb7d391e" />

---

## Troubleshooting

- **"Error: Unable to communicate with the AI."**: This error indicates a problem connecting to the Google Gemini API. Double-check your API key and ensure your internet connection is stable.
- **Missing `K1.css` file**: If the CSS file isn't found, the application will still run, but it will not have the custom styling.

---

## Contributing

Contributions are welcome! If you’d like to help improve **Kletos**, feel free to fork the repository and submit a pull request. Please follow these steps:

1. Fork the repository.
2. Create a new branch (`git checkout -b feature/your-feature`).
3. Commit your changes (`git commit -am 'Add new feature'`).
4. Push to the branch (`git push origin feature/your-feature`).
5. Open a pull request.

---

### Contact

For any questions or inquiries, please contact me at Cbeasle35@gmail.com.

---
