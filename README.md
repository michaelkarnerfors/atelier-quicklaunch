# Atelier — Your Writing Studio

Welcome to **Atelier**, a self-contained writing environment for independent authors. Everything you need to write, format, and export your book is already here — no writing tools to install, no configuration to fiddle with.

Follow the steps below to get your studio up and running.

---

## Prerequisites

You need two pieces of software installed before you begin. Both are free.

### 1. A Docker engine

Docker runs the writing studio in the background.

**Windows:** Download and install [Docker Desktop](https://www.docker.com/products/docker-desktop).
During or after installation you will be asked to register a free account — do that, and sign in.

**macOS:** [OrbStack](https://orbstack.dev) is the recommended option — it is lighter and faster than Docker Desktop, and requires no account. [Docker Desktop](https://www.docker.com/products/docker-desktop) also works if you prefer it.

### 2. Visual Studio Code

Download and install [VS Code](https://code.visualstudio.com) with default options.

Then open VS Code, press ``Ctrl+Shift+X`` (Windows) or ``Cmd+Shift+X`` (macOS) to open the Extensions panel, and search for **Container Tools** by Microsoft. Install it.

### 3. Download this folder

If you are reading this on GitHub: click the green **Code** button at the top of the page at [github.com/michaelkarnerfors/atelier-books](https://github.com/michaelkarnerfors/atelier-books), choose **Download ZIP**, and unzip the folder somewhere on your computer — for example, rename it after your book and place it in your Documents folder.

---

## Do this to continue

1. **Make sure your Docker engine is running.**

   On Windows, open Docker Desktop. On macOS, start OrbStack or Docker Desktop.

2. **Open this folder in Visual Studio Code.**

   Right-click the folder and select ``Open with Code``, or use ``File → Open Folder…`` inside VS Code.

   You should now see a prompt to *"Reopen in Container"*. Click it.

---

## "The prompt did not show up, or I missed it."

Press ``Ctrl+Shift+P`` (Windows) or ``Cmd+Shift+P`` (macOS), type...

```
Dev Containers: Reopen in Container
```

...and press Return.

---

## "Nothing is happening. The command is not showing up."

``Dev Containers: Reopen in Container`` does not appear as an option? You may not have the extension installed yet.

Press ``Ctrl+Shift+X`` and search for **Container Tools** by Microsoft. Install it, then close VS Code and open this folder again.

---

## "How do I know if it is working?"

You are not seeing *this* page any more. Instead you will see the welcome page telling you how to begin writing.

---

## "It is still not working. I need more help!"

The Atelier project lives at **[github.com/michaelkarnerfors/atelier](https://github.com/michaelkarnerfors/atelier)**. There you will find:

- **[Discussions](https://github.com/michaelkarnerfors/atelier/discussions)** — questions, tips, and conversation with other authors and the Atelier team. If you are stuck, this is the first place to ask.
- **[Issue board](https://github.com/michaelkarnerfors/atelier/issues)** — if something is broken or behaving unexpectedly, open an issue and we will look into it.
