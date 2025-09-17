# Code Walkthrough: RAG-Powered News Chatbot

This document provides a detailed, end-to-end explanation of the system architecture, data flow, and key components of the Voosh RAG Chatbot, as required by the assignment deliverables.

## 1. How Embeddings are Created, Indexed, and Stored

The core of this chatbot's knowledge lies in its vector database. The process of populating this database is a carefully orchestrated, one-time script (`ingest.js`) designed for efficiency and robustness.

1.  **Data Ingestion:** The pipeline begins by fetching raw data from a public news RSS feed (e.g., BBC News). We use the `rss-parser` library in Node.js for this task, which reliably parses the XML feed into a structured JavaScript object. We extract key information for each article, including its title, a content snippet, and a source link.

2.  **Embedding Generation:** To enable semantic search, we convert the textual content of each article into a numerical representation (an embedding). This is achieved by making API calls to the **Google `embedding-001` model** via the `@google/generative-ai` SDK. This powerful model transforms each article snippet into a 768-dimension vector. To handle API rate limits and improve performance, the ingestion script processes articles in **batches of 10**, sending 10 articles to the embedding API in a single request.

3.  **Indexing and Storage:** The generated embeddings are stored in a **Pinecone** serverless index. For each article, a vector object is constructed containing three key parts:
    * A `unique ID` (derived from the article's GUID or link).
    * The `values`, which is the 768-dimension embedding array itself.
    * `Metadata`, which is a JSON object containing the original text snippet, the article title, and the source URL. This metadata is crucial as it's retrieved along with the vector during a search.

    A sample vector object looks like this:
    ```json
    {
        "id": "unique-article-guid-123",
        "values": [0.012, -0.045, ..., 0.089],
        "metadata": {
            "title": "Article Title Here",
            "text": "The snippet of the article content...",
            "link": "[https://news.example.com/article-123](https://news.example.com/article-123)"
        }
    }
    ```
    These vector objects are then "upserted" in batches into the Pinecone index, which is configured to use a `cosine` similarity metric for comparing vectors.

## 2. How Redis Caching & Session History Works

To create a seamless and stateful conversational experience, we use **Upstash Redis** as a high-speed, in-memory database for caching session data.

1.  **Session Management:** Every user conversation is treated as a unique session. When a user first connects, the frontend calls the `GET /api/session/new` endpoint. The backend then uses the `uuid` library to generate a unique v4 identifier, which acts as the `sessionId` for the entire conversation.

2.  **Storage Strategy:** All interactions within a session are handled by the `sessionService.js` file. We made a design decision to store the entire chat history (an array of user and bot message objects) as a single **JSON string** in a Redis key. While Redis offers list data structures, this approach simplifies the application logic: the backend reads the full conversation history, modifies it in memory, and writes the complete, updated history back in a single operation.

3.  **Data Flow:** The Redis **key** is the unique `sessionId` prefixed with `chat:` for namespacing (e.g., `chat:<session-id>`). The **value** is the stringified JSON array. The `@upstash/redis` client library is particularly efficient here, as its `get` command automatically parses the JSON string back into a JavaScript array, which simplified our `getChatHistory` function and prevented a common class of bugs.

4.  **Performance and Memory Management (TTL):** To prevent the Redis database from filling up with old, abandoned conversations, we implemented a **Time-To-Live (TTL)** on each session key. When `updateChatHistory` saves a conversation, it includes an `ex: 604800` option in the `redis.set` command. This instructs Redis to automatically delete the key if it hasn't been modified in 7 days, ensuring the cache stays clean and performant.

## 3. How the Frontend Calls the API

The frontend is a modern React application (built with Vite) that serves as a dynamic and responsive client for the backend API.

1.  **Centralized API Logic:** All communication with the backend is handled through a dedicated service module, `src/api/chatService.js`. This module uses the **Axios** library to make asynchronous HTTP requests, keeping the API logic separate from the UI components.

2.  **State Management:** The main `App.jsx` component manages the application's state using React hooks. Key state variables include `messages` (an array of chat objects to display in the UI), `sessionId` (the unique ID for the current conversation), and `isTyping` (a boolean to control the "Bot is typing..." indicator).

3.  **Lifecycle and Data Flow:**
    * **Initialization:** A `useEffect` hook runs when the application first loads. It calls the `GET /api/session/new` endpoint to fetch a session ID, which it then stores in `sessionStorage` to maintain the session for the duration of the browser tab.
    * **Sending Messages:** When a user submits a message, the frontend immediately updates its local `messages` state to display the user's text. It then makes a `POST` request to `/api/chat`, sending the `sessionId` and `message` in the JSON body. When the bot's response arrives, the `messages` state is updated again.
    * **Resetting:** The "Reset Session" button triggers a `POST` request to `/api/session/clear`, which tells the backend to delete the history from Redis. The frontend then clears its local state.

## 4. Noteworthy Design Decisions & Potential Improvements

Several strategic decisions were made to improve the project's quality and ensure its successful completion.

* **Pivoting the Embedding Provider:** The assignment suggested Jina Embeddings. After initial attempts, we faced persistent library and versioning conflicts within the Node.js ecosystem. To mitigate risk and ensure a stable, on-time delivery, a strategic decision was made to pivot to the **Google Embedding API**. This was highly successful as it simplified the tech stack (using a single provider for both embeddings and generation) and proved to be extremely reliable.

* **Advanced Prompt Engineering:** A simple RAG prompt often yields literal and unhelpful responses for conversational queries. We evolved the prompt significantly to create a robust "system prompt" that gives the chatbot a clear persona ("Voosh News Assistant") and a detailed set of rules. This allows it to handle greetings, meta-questions ("who are you?"), off-topic questions, and vague queries gracefully. Crucially, the prompt also instructs the AI to **cite its sources** by mentioning the article title, a key feature for a trustworthy RAG system.

* **Potential Improvements:**
    * **Automatic Daily Ingestion:** A production-level improvement would be to configure a daily cron job to run the `ingest.js` script. This would keep the chatbot's knowledge base current with the latest news.
    * **Multi-Session History:** The user experience could be greatly enhanced by allowing users to manage multiple conversations. This would involve storing a list of session IDs in `localStorage` and building a UI for users to view, resume, and delete past chats.
    * **SQL Database for Long-Term Storage:** For analytics and long-term persistence, final conversation transcripts could be saved to a SQL database like PostgreSQL, as mentioned as an optional feature in the assignment.
