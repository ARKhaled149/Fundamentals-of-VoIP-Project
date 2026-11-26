# Fundamentals of VoIP Project

A Java SIP user agent with a desktop GUI that registers to a VoIP server and makes, receives and ends voice calls. The goal of the project was to implement at least one side of a User Agent. A user agent is software that acts as a client when it requests a voice session call and acts as a server when it responds to such a request from a distant user agent, using Java. The project is built on the Mizu Java VoIP SDK (JVoIP) and the VoIP server `voip.mizu-voip.com`.

## Project goals

Develop a Java application that is capable of performing the following set of functionalities:

1. **Requesting a voice session**: constructing correct and acceptable INVITE and ACK requests according to RFC 3261.
2. **Tearing down a voice session**: constructing valid and acceptable BYE requests and 200 OK responses according to RFC 3261.

## Key features

- **Sign in and register**: the user enters a username and password and clicks **Start**, which starts the SIP stack and registers to the server.
- **Make a call**: type the username of the peer in the destination field and click **Call** (audio-only call).
- **Incoming calls**: **Answer call** or **Reject call** while the line is ringing.
- **Hang up** an ongoing call.
- **Voice recording**: when the **Voice Record** box is checked, calls are recorded and saved to a set folder. This was used to confirm that voice was sent and received on both ends.
- **End session**: stops the SIP stack, unregisters, stops the notification listener and exits.
- **SIP notifications thread**: a background thread reads the SIP stack notifications and tracks the call state (Registered, Ringing, Speaking), which the GUI uses to enable the right action.
- **Transport over TLS** (`transport = 2`).

## Tech stack

- Java
- Mizu JVoIP SDK (`JVoIP.jar`), a SIP client library
- Java Swing / AWT for the GUI
- Eclipse project (`.project`, `.classpath`)

## Repository structure

```
.
├── ProjectJVOIP/                     # Eclipse project
│   ├── src/test/
│   │   ├── VoIPProject.java          # Entry point: creates the JVoIP instance and sets SIP parameters
│   │   ├── MyFrame.java              # GUI: login, call, answer, reject, hang up, record, start, end
│   │   ├── SIPNotifications.java     # Thread that reads and processes SIP notifications
│   │   └── SIPNotificationsUDP.java  # Older alternative: receives notifications over UDP
│   ├── JVoIP.jar                     # Mizu JVoIP SDK
│   ├── ring.wav                      # Ring tone
│   ├── mwphonedata/                  # JVoIP runtime data (configuration, logs, media libraries)
│   └── bin/                          # Compiled classes
├── Techincal Report.docx             # Technical report (functions used, code flow, performance, testing)
└── Presentation.pptx                 # Project presentation
```

## How to run

Requires Java and an IDE that opens Eclipse projects (the repository contains an Eclipse project).

1. Import `ProjectJVOIP` into Eclipse as an existing project. `JVoIP.jar` is already on the project's build path.
2. In `MyFrame.java`, set `recordsPath` to the folder where call records should be saved (the default is `D:\`).
3. Run `test.VoIPProject`.
4. In the window, enter a SIP username and password for the server, choose whether to record calls, and click **Start**. The console prints "SIP client registered." once registration succeeds.
5. Enter a destination username and click **Call**, or wait for an incoming call and use **Answer call** or **Reject call**. Click **Hangup** to end a call and **End** to close the session.

## Testing

From the technical report:

- Outgoing calls to `testivr3`, a test user provided by JVoIP that plays recorded music when the call connects.
- The project was run on a laptop and a PC, each signed in with a different account, and voice calls were made between the two devices.
- Calls were made in both directions between the project and the JVoIP softphone (`JVoIP.jar`), including starting and ending sessions.
- The report notes that sound quality was not very good, possibly due to the headphones and microphones used or the VoIP server.

## References

- JVoIP documentation: https://www.mizu-voip.com/Portals/0/Files/documentation/jvoip/index.html
- RFC 3261 (SIP): https://datatracker.ietf.org/doc/html/rfc3261
- Session Initiation Protocol: https://en.wikipedia.org/wiki/Session_Initiation_Protocol
- Java AWT: https://docs.oracle.com/javase/7/docs/api/java/awt/package-summary.html

## Team

Youssef Abdelrahman Ahmed Abdelrazek, Ramez Mohamed Elmasry, Abdelrahman Khaled Ahmed Hussin and Youssef Ayman Abdelsabour Abdelmoamen.

## Author

Abdelrahman Abdelrahman — https://abdelrahman.eu
