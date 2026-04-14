# Serenity - AI Mental Health Companion 🌿

## Background
In today's fast-paced world, many people experience daily stress, anxiety, or loneliness but hesitate to share their feelings due to fear of judgment or the unavailability of a listener. While professional therapy is essential for serious conditions, there is a lack of immediate, accessible, and private outlets for everyday emotional venting. We created "Serenity" to solve this problem by providing a safe, 24/7 available, and non-judgmental virtual space where users can freely express their thoughts and receive immediate emotional comfort.

## Purpose
The main function of this application is to serve as an empathetic conversational AI companion. It actively listens to the user's text inputs, processes the underlying emotional context, and generates warm, compassionate, and supportive responses. It also allows users to tag their current mood (Happy, Tired, Stressed, Sad) to help the AI tailor its comforting messages. 

*(Note: Serenity is designed for emotional support and explicitly reminds users that it is not a licensed medical therapist).*

---

## Technologies Used
**Backend: Python**
* **Flask:** A lightweight WSGI web application framework used to build the server and manage routing (`/` and `/chat`).
* **requests:** A required Python library used to send HTTP POST requests from the Flask server to the local AI engine.

**Frontend: HTML5, CSS3, JavaScript**
* **Fetch API:** Used for asynchronous requests.
* **Bootstrap 5.3:** A CSS framework used for responsive layout and UI components.

**AI Engine:** * **Ollama** running locally, utilizing the `deepseek-r1:8b` Large Language Model to generate human-like, empathetic text.

---

## Instructions on how to use the application
1. **Prerequisites:** Ensure that the Ollama application is installed and running on your local machine, and the `deepseek-r1:8b` model has been downloaded.
2. **Start the Server:** Open your terminal/command prompt, navigate to the project folder, and run the command: `python app.py`.
3. **Access the Application:** Open your preferred web browser and go to `http://127.0.0.1:5000`.
4. **Interact:** * *(Optional)* Click on one of the emotion buttons (Happy, Tired, Stressed, Sad) to set your current mood.
   * Type your feelings or thoughts into the chat input box at the bottom of the screen.
   * Click the **"Send"** button (or press Enter).
   * Wait a few moments (indicated by the "typing..." animation) for Serenity to process and reply with a comforting message.
5. **Clear Conversation:** If you want to start a fresh conversation, simply click the provided "Clear Chat" function to wipe the current chat history.

---

## Roles and responsibilities of each group member

**1. Nguyen Quynh Anh (2025243216) - Backend Developer & System Architecture (Contribution: 20%)**
* **Responsibilities:** Set up the Python environment and configure the Flask web framework.
* Develop the server-side logic and routing (e.g., handling `/` and `/chat` endpoints).
* Manage the connection between the Python backend and the local Ollama API to ensure smooth data transmission.

**2. Islam Mozahidul (2025243227) - Frontend Developer & UI/UX Designer (Contribution: 20%)**
* **Responsibilities:** Design the user interface using HTML5, CSS3, and Bootstrap 5.3.
* Implement the calming color palette (sage, cream, blush) and ensure the web design is responsive on different devices.
* Build the chat interface, message bubbles, and interactive emotion buttons.

**3. Gurung Sumira (2025243255) - API Integrator & JavaScript Developer (Contribution: 20%)**
* **Responsibilities:** Write the client-side JavaScript to handle asynchronous data fetching (Fetch API).
* Process JSON payloads and implement DOM manipulation to display user messages dynamically and AI replies.
* Develop the "typing..." animation and handle frontend error displays.

**4. Anik (2025243187) - AI Prompt Engineer & QA Tester (Contribution: 20%)**
* **Responsibilities:** Design and refine the `SYSTEM_PROMPT` to ensure the DeepSeek-R1 model maintains a warm, gentle, and non-judgmental tone.
* Implement logic to strip out AI internal thinking tags (e.g., `<think>`) before displaying text to the user.
* Conduct Quality Assurance (QA) testing to handle edge cases, empty responses, and connection errors.

**5. Kunwar Sofia (2025243251) - Technical Writer & Documentation Lead (Contribution: 20%)**
* **Responsibilities:** Write and compile the final project report, including the project background, purpose, and technology stack.
* Design system flowcharts (using standardized symbols like terminators, decisions, and processes) to map out the application's logic.
* Create user instructions and ensure the final documentation meets academic standards.

**Total Contribution: 100%**
