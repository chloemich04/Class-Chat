# ClassChat

A multithreaded TCP client-server chat application developed in Python for **CSCE 513 — Computer Networking** at the University of Louisiana at Lafayette.

ClassChat allows multiple users to connect to a centralized server and exchange private messages in real time through a command-line interface.

## Features

- TCP client-server communication
- Unique username registration and duplicate username rejection
- Multiple simultaneous client connections using server-side threading
- Asynchronous message receiving using `select()`
- Private client-to-client messaging using JSON
- Newline-delimited TCP message framing
- Thread-safe client management and socket writes
- Input validation, error handling, and disconnection handling

## System Architecture

```text
Client (Alice)   <-- TCP -->  +------------------+
Client (Bob)     <-- TCP -->  | ClassChat Server |
Client (Charlie) <-- TCP -->  +------------------+
```

Each client maintains its own TCP connection to the server. The server assigns a dedicated handler thread to each connection and forwards messages to their intended recipients.

The client uses a keyboard input thread, a thread-safe queue, and a socketpair to notify the main `select()` loop of outgoing messages or disconnection requests. This allows incoming messages to be processed while the user is entering text on Windows.

## Project Structure

| File | Description |
| --- | --- |
| `server.py` | Handles connections, registration, validation, and message routing. |
| `client.py` | Handles user input, sending, and asynchronous receiving. |
| `protocol.py` | Shared message framing and extraction functions. |
| `test_validation.py` | Tests invalid message formats and field validation. |
| `test_framing.py` | Tests fragmented and combined TCP messages. |
| `README.md` | Project documentation and usage instructions. |

## Requirements

- Python 3 (developed and tested using Python 3.13)
- Git, if cloning the repository
- A terminal such as Windows PowerShell

No third-party Python packages are required. The application uses Python standard-library modules, including `socket`, `threading`, `select`, `queue`, and `json`.

## Installation

Clone the repository and navigate to the project directory:

```bash
git clone https://github.com/chloemich04/Class-Chat.git
cd Class-Chat
```

Alternatively, download and extract the repository ZIP file.

## Running ClassChat

### 1. Start the server

Open a terminal in the project directory and run:

```bash
python server.py
```

The server listens on `127.0.0.1:5000` by default. Keep this terminal open while running clients.

### 2. Connect clients

Open a second terminal in the same directory and run:

```bash
python client.py
```

Enter a unique username when prompted. Open additional terminals and repeat this command to connect more users.

### 3. Send a private message

For example, register two clients as `Alice` and `Bob`. In Alice's terminal, enter:

```text
Who would you like to message: Bob
What do you want to say -> Hello Bob!
```

Bob's terminal will display:

```text
<Alice>: Hello Bob!
```

Bob can receive messages even while waiting to enter a recipient or message. Usernames are case-sensitive, and the intended recipient must be connected.

### 4. Disconnect

To disconnect a client, enter `bye` at the message prompt. To stop the server, press `Ctrl+C` in the server terminal.

## Communication Protocol

Clients send their username upon connecting. The server responds with `REGISTERED` or `USERNAME_TAKEN` before messaging begins.

Private messages use the following JSON format:

```json
{
  "sender": "Alice",
  "receiver": "Bob",
  "message": "Hello Bob!"
}
```

The server assigns the sender field using the registered username rather than trusting the supplied sender value.

TCP is a byte-stream protocol and does not preserve application message boundaries. ClassChat uses UTF-8 encoding and newline delimiters to separate messages. Incomplete messages remain in a receiving buffer until a complete frame is available.

## Testing

### Manual integration testing

The application was tested locally using multiple terminal windows.

| Scenario | Result |
| --- | --- |
| Server unavailable | Passed |
| Successful registration | Passed |
| Duplicate username rejection | Passed |
| Multiple simultaneous connections | Passed |
| Private messaging | Passed |
| Asynchronous message receiving | Passed |
| Concurrent messaging | Passed |
| Unavailable recipient | Passed |
| Input and JSON validation | Passed |
| Fragmented and combined messages | Passed |
| Voluntary disconnection | Passed |
| Username reuse | Passed |
| Keyboard input closure (EOF) | Expected response observed |
| Server shutdown and connection loss | Expected response observed |

### Testing scripts

Start the server and connect a regular client using the username `Bob`. From another terminal in the project directory, run the following scripts individually:

```bash
python test_validation.py
```

This script tests malformed JSON, missing fields, incorrect data types, and valid message delivery after invalid requests.

```bash
python test_framing.py
```

This script sends a fragmented message followed by two combined messages to verify that the application correctly reconstructs message boundaries.

These are local functional tests, not large-scale performance or stress tests.

## Known Limitations

- The default loopback address limits connections to the local machine.
- Incoming messages may visually interrupt terminal input prompts.
- Usernames identify active connections but are not password-authenticated.
- Messages are not encrypted or stored for offline recipients.

## Future Improvements

- Group chat
- File transfers
- Offline message storage
- Encrypted communication
- Improved user interface

## AI Assistance Disclosure

ChatGPT was used to clarify networking concepts, discuss architecture, review code, troubleshoot implementation issues, provide code suggestions and testing scripts, and assist with documentation. The majority of the application was implemented independently, with suggested solutions reviewed and tested during development.

## Author

**Chloe’ Robinson**  
CSCE 513 — Computer Networking  
University of Louisiana at Lafayette
