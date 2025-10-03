# Contact Manager Application

A single-page application (SPA) built with **React** for managing a list of contacts. It uses a mock REST API provided by `json-server` for development.

## Features

* **View All Contacts:** Display a list of all contacts.
* **View Single Contact:** Detailed view of a specific contact.
* **Add New Contact:** Form to create and save a new contact.
* **Edit Existing Contact:** Form to modify contact details.
* **Delete Contact:** Ability to remove a contact from the list.

## Getting Started

### Prerequisites

You need to have **Node.js** and **npm** installed on your machine.

### Installation

1.  **Clone the Repository** (or navigate to the created directory):
    ```bash
    cd contact-manager
    ```

2.  **Install Frontend Dependencies:**
    ```bash
    npm install
    ```

3.  **Setup and Install Backend Dependencies (JSON Server):**
    ```bash
    cd server
    npm install
    # (Optional: create a db.json file with {"contacts": []} if it doesn't exist)
    cd ..
    ```

### Running the Application

This application requires **two separate terminals** to run simultaneously: one for the mock backend and one for the React frontend.

1.  **Start the Mock Backend Server:**
    Open a terminal, navigate to the **`server`** directory, and run the command specified in your `package.json` (or the generic command):
    ```bash
    cd server
    npx json-server --watch db.json --port 8000
    ```
    The API will be available at `http://localhost:8000/contacts`.

2.  **Start the React Frontend:**
    Open a second terminal, navigate to the **root** `contact-manager` directory, and run:
    ```bash
    npm start
    ```
    The application will open in your browser at `http://localhost:3000`.

## Tech Stack

* **Frontend:** React.js
* **Styling:** Bootstrap
* **Icons:** Font Awesome
* **Routing:** React Router DOM
* **API Client:** Axios
* **Mock Backend:** JSON Server