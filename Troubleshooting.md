# Troubleshooting PollMasters

This page lists common issues you might encounter while using PollMasters and potential solutions.

* **Issue: QR Code Not Showing in GUI or Backend Terminal**
    * **Cause:** Backend server might not have started correctly, or there might be an issue with Baileys initialization.
    * **Solution:**
        1.  Check the terminal where you ran `node server.js` for any error messages.
        2.  Ensure Node.js (version >= 20) is installed correctly.
        3.  Make sure no other application is using port 3000 (or the port configured for the backend).
        4.  Verify that the Python GUI can connect to the backend via Socket.IO (check Python console for connection messages).

* **Issue: GUI shows "WhatsApp Client is READY!", but polls cannot be sent ("WhatsApp client is not ready to send polls." error)**
    * **Cause:** This might indicate a brief synchronization issue between the backend's readiness state and the frontend's check, or an underlying Baileys issue not immediately reflected.
    * **Solution:**
        1.  Wait a few seconds after the "READY" status appears and try sending the poll again.
        2.  Check the Node.js backend terminal for any Baileys-related errors or warnings that might have occurred after the initial connection.
        3.  Ensure the `client_is_ready()` function in `app.py` is correctly reflecting the state based on the `whatsapp_client_actually_ready` flag which is set by Socket.IO events from the server.

* **Issue: Polls are Sent, but Results Don't Update in the GUI**
    * **Cause:**
        * The backend might be encountering an error when processing poll updates (e.g., the `TypeError` previously discussed if not fixed).
        * Socket.IO connection between backend and frontend might be disrupted.
        * Logic error in how `activePolls` is updated or how results are calculated/emitted in `server.js`.
    * **Solution:**
        1.  **Check Backend Logs:** Carefully examine the Node.js server terminal for any errors, especially around "Poll Update for Poll ID" messages or `TypeError`s. The `level: 'debug'` for Pino logger in `server.js` should provide detailed Baileys logs.
        2.  **Check Frontend Logs:** Look at the Python console (where you ran `python app.py`) for any Socket.IO disconnection messages or errors when handling `poll_update_to_gui` events.
        3.  **Verify Poll ID Matching:** Ensure the `pollMsgId` used to store the poll when sending is the same ID used to retrieve and update it when a `pollUpdateMessage` comes in.

* **Issue: "Cannot fetch chats" or Chat List is Empty**
    * **Cause:** The WhatsApp client on the backend might not be fully initialized or connected, even if the GUI shows a partially ready state.
    * **Solution:**
        1.  Ensure the status label in the GUI truly indicates "WhatsApp Client is READY!".
        2.  Check the backend (Node.js) terminal for any errors during the Baileys connection or group metadata fetching.
        3.  Try clicking "Refresh Chats" again after a few moments.

* **Issue: Python GUI crashes with `_tkinter.TclError: unknown color name "..."`**
    * **Cause:** An invalid color name string was used in a `.config(fg="...")` call for a Tkinter widget. (The specific "info" color error should be fixed now).
    * **Solution:** Identify the line in `app.py` causing the error (from the traceback) and change the color name to a valid Tkinter color (e.g., "blue", "red", "black", or a hex code like "#FF0000").

* **Issue: `baileys_auth_info` folder issues / Constant QR Scans**
    * **Cause:** Problems reading or writing to the session folder, or the session becoming invalid.
    * **Solution:**
        1.  Try deleting the `backend_node/baileys_auth_info/` folder.
        2.  Restart the Node.js backend server. You will need to scan a new QR code.
        3.  Ensure the application has write permissions to the `backend_node` directory.

* **General Debugging Tips:**
    * **Backend:** Increase pino log level in `server.js` to `'trace'` for extremely detailed Baileys logs if needed: `logger: pino({ level: 'trace' })`.
    * **Frontend:** Add more `print()` statements in `app.py` within Socket.IO event handlers and relevant functions to trace the flow of data and identify where issues occur.
    * **Restart:** When in doubt, try restarting both the backend server and the frontend application in the correct order (backend first).

If you encounter issues not listed here, please provide detailed error messages from both the Node.js terminal and the Python console, along with steps to reproduce the problem.