# Welcome to the litepg-rs Wiki!

**litepg-rs** is a minimal PostgreSQL driver written in Rust, created as a collaborative project to explore and understand the inner workings of database drivers. This project is ideal for anyone curious about how databases (backend) and their drivers (frontend) communicate at a low level. While we primarily focus on developing the driver (frontend), we will also delve into fundamental database concepts to provide a comprehensive understanding.

Our main objectives are:

- **Learning Essential Features**: Together, we will explore all the key features required for a functional database driver.

- **System Design from Specifications**: We aim to understand how to design a system based on formal specifications, enhancing our problem-solving skills.

- **Encouraging Creative Thinking**: We'll challenge ourselves to think outside the box and approach problems innovatively.

Although the driver we develop won't be production-ready, it will serve as a valuable educational tool for learning and experimentation. By participating in this project, we will gain hands-on experience with network programming, protocol implementation, and system design in **Rust**.

Let's start with a fundamental question:
### Why Do We Need a Database Driver?

While it's true that a PostgreSQL server operates over TCP and uses SQL queries to store and retrieve data, directly sending queries as a simple TCP client isn't sufficient. Here's why:

1. **Protocol Complexity**: PostgreSQL uses a specific wire protocol for communication, which involves more than just sending plain SQL strings over a TCP connection. This protocol includes message framing, authentication mechanisms, data type encoding, and session management.

2. **Message Formatting**: The server expects messages in a particular binary format, with specific headers, message types, and payload structures. Crafting these messages manually would be error-prone and inefficient.

3. **Authentication and Security**: PostgreSQL supports various authentication methods (e.g., password, MD5, SCRAM-SHA-256) and can enforce SSL/TLS encryption. A database driver handles these security requirements seamlessly.

4. **Data Type Handling**: PostgreSQL supports a wide range of data types, including custom types. A driver maps these to the programming language's native types, handling serialization and deserialization.

5. **Error Handling**: The driver interprets error messages from the server and translates them into exceptions or error codes that can be programmatically handled.

6. **Connection Management**: Drivers manage connection pooling, transaction handling, and resource cleanup, which are crucial for robust applications.

7. **Performance Optimizations**: Drivers implement optimizations like query caching, prepared statements, and batching, which improve performance.

8. **API Convenience**: They provide a high-level API that abstracts the low-level protocol details, making it easier for developers to interact with the database using familiar constructs.

By using a database driver, we avoid reinventing the wheel and ensure that our applications communicate with the database efficiently, securely, and reliably. In this project, we'll delve into how a driver implements these functionalities, providing both a practical and theoretical understanding of database communication.

This wiki is a work in progress, and parts of it may still be under construction.

- [Architecture](./Architecture.md) : Provides a high-level overview of the system's structure, describing the main components and their interactions, and explaining the design principles and architectural patterns used.

- [System Design](./SystemDesign.md) : Offers technical specifications for implementation, explaining how each component works internally.
