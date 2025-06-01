# Setup and Installation Guide for PollMasters

This guide provides step-by-step instructions to set up and run the PollMasters application on your local machine.

## Prerequisites

Before you begin, ensure you have the following installed on your system:

* **Node.js:** Version 20.0.0 or higher is recommended, as Baileys (the WhatsApp API library used) requires it. You can download Node.js from [nodejs.org](https://nodejs.org/).
* **Python:** Version 3.x. Tkinter, which is used for the GUI, is typically included with standard Python installations. You can download Python from [python.org](https://www.python.org/).
* **pip:** The Python package installer. It usually comes with Python. If not, follow instructions on [pip-installation.pyvec.org](https://pip-installation.pyvec.org/) to install it.
* **Git:** For cloning the repository (if you're getting the code from a Git source).

## Installation Steps

1.  **Clone the Repository (if applicable):**
    If you have a Git URL for the project, clone it to your local machine:
    ```bash
    git clone <your-repository-url>
    cd PollMasters # Or your specific project directory name
    ```
    If you have the files as a ZIP, extract them to a suitable location. The main project folder will be referred to as `PollMasters/`.

2.  **Set up the Backend (Node.js):**
    The backend handles communication with WhatsApp.
    * Open your terminal or command prompt.
    * Navigate to the backend directory:
        ```bash
        cd PollMasters/backend_node 
        ```
    * Install the required Node.js dependencies:
        ```bash
        npm install
        ```
        This command reads the `package.json` file and installs libraries like Baileys, Express, and Socket.IO.

3.  **Set up the Frontend (Python):**
    The frontend provides the graphical user interface.
    * It's highly recommended to use a Python virtual environment for managing dependencies.
        * Navigate to the `PollMasters/` root directory (or `PollMasters/frontend_python/`).
        * Create a virtual environment (e.g., named `venv`):
            ```bash
            python -m venv venv
            ```
        * Activate the virtual environment:
            * On Windows:
                ```bash
                venv\Scripts\activate
                ```
            * On macOS/Linux:
                ```bash
                source venv/bin/activate
                ```
    * Install the required Python packages:
        ```bash
        pip install requests python-socketio Pillow qrcode
        ```
        These packages are used for HTTP requests, Socket.IO client functionality, image processing for QR codes, and QR code generation.

## Running the Application

After completing the setup, you need to run both the backend and frontend components.

1.  **Start the Backend Server:**
    * Open a terminal.
    * Navigate to the backend directory: `PollMasters/backend_node/`.
    * Start the Node.js server:
        ```bash
        node server.js
        ```
    * Keep this terminal window open. You should see logs indicating the server is starting and attempting to connect to WhatsApp. If not logged in, it will eventually print a QR code here (and also send it to the GUI).

2.  **Start the Frontend GUI:**
    * Open a *new* terminal window.
    * If you created a virtual environment, activate it as described in Step 3 of Installation.
    * Navigate to the frontend directory: `PollMasters/frontend_python/`.
    * Run the Python application:
        ```bash
        python app.py
        ```
    * The PollMasters GUI window should appear. It will attempt to connect to the backend server.

You should now be ready to use the PollMasters application! Refer to the User Guide for instructions on how to connect to WhatsApp and use the features.