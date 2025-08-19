# usePuter

`usePuter` is a React hook and utility package that simplifies working with **PuterJS**. It provides a clean API for authentication, file system operations, AI features, and key-value storage.

---

## Installation

```bash
npm install use-puter
# or
yarn add use-puter


Setup

Before using the usePuter hook, initialize the client in your app by importing ClientInit at the root of your React or Next.js project.
import React from "react";
import ReactDOM from "react-dom";
import { ClientInit } from "use-puter";
import App from "./App";

ReactDOM.render(
  <ClientInit>
    <App />
  </ClientInit>,
  document.getElementById("root")
);

Nextjs
import { ClientInit } from "use-puter";

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html>
      <body>
        <ClientInit>{children}</ClientInit>
      </body>
    </html>
  );
}

Usage

Import the hook wherever you need access to PuterJS functionality:

import { usePuter } from "use-puter";

function MyComponent() {
  const puter = usePuter();

  const handleSave = async () => {
    await puter.fs.write("/notes.txt", "Hello PuterJS!");
  };

  return (
    <div>
      {puter.isLoading ? "Loading..." : "Ready!"}
      <button onClick={handleSave}>Save</button>
    </div>
  );
}


API

usePuter returns an object with the following properties:

General

isLoading: boolean — Whether the client is loading.

error: any — Any error from PuterJS operations.

puterReady: boolean — Whether PuterJS is initialized.

init(): Initializes PuterJS manually.

clearError(): Clears the current error.

puter.auth.
user: Current authenticated user.

isAuthenticated: boolean — True if logged in.

signIn(): Sign in a user.

signOut(): Sign out.

refreshUser(): Refresh the current user data.

checkAuthStatus(): Check authentication status.

getUser(): Returns user.

puter.fs.
write(path, data) — Write a file (string | File | Blob).

read(path) — Read a file.

readDir(path) — List files in a directory.

upload(files) — Upload multiple files.

delete(path) — Delete a file.

puter.ai.
chat(prompt, imageURL?, testMode?, options?) — Chat with AI.

feedback(path, message) — Send feedback for a file or chat.

img2txt(image, testMode?) — Convert an image to texr

puter.kv.
get(key) — Get a value by key.

set(key, value) — Set a key-value pair.

delete(key) — Delete a key.

list(pattern, returnValues?) — List keys matching a pattern.

flush() — Clear all key-value entries.

Example

function Notes() {
  const puter = usePuter();

  const saveNote = async () => {
    await puter.fs.write("/notes.txt", "My new note");
  };

  const readNote = async () => {
    const content = await puter.fs.read("/notes.txt");
    console.log(content);
  };

  return (
    <div>
      <button onClick={saveNote}>Save Note</button>
      <button onClick={readNote}>Read Note</button>
    </div>
  );
}


