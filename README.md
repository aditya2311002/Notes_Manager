📚 Notes Manager (Java)

A simple, console-based PDF Notes Manager built using Java. It allows users to store, retrieve, open, and delete PDF notes directly from the terminal.

The application also supports dragging and dropping PDF files into the terminal, making it easy to add notes without manually entering file paths.

✨ Features
Store PDF Notes – Add PDF files to your notes collection using drag and drop.
Custom Titles – Give your saved PDFs custom names for easy identification.
Retrieve Notes – View a numbered list of all saved PDF notes and open the selected file.
Delete Notes – Remove unwanted PDF notes with a confirmation prompt.
Automatic Directory Creation – Creates a notes directory automatically if it doesn't exist.
Duplicate File Handling – Asks for confirmation before overwriting an existing note.
Cross-Platform Path Handling – Handles common drag-and-drop path formats from Windows, macOS, and Linux terminals.
🛠️ Technologies Used
Java – Core programming language.
Java AWT Desktop API – Opens PDF files using the system's default PDF viewer.
Java NIO (New I/O) – Handles file operations, directory creation, and file copying.
Java Collections & Streams – Lists and sorts saved PDF files.
Java Scanner – Handles console input.
📋 Prerequisites

Before running the application, make sure you have:

Java Development Kit (JDK) 11 or later.
A terminal or command prompt.
A PDF reader installed on your system.
A terminal that supports drag-and-drop file paths (for the drag-and-drop feature).
🚀 Getting Started
1. Clone the Repository
bash
git clone https://github.com/your-username/notes-manager.git


Navigate to the project directory:

bash
cd notes-manager

2. Compile the Java Program

If your source file is named Main.java, compile it using:

bash
javac Main.java

3. Run the Application
bash
java Main

📖 How to Use

Once the application starts, you will see the following menu:

text
===== Notes Manager =====
1. Retrieve a note (open PDF)
2. Store a PDF (drag & drop)
3. Delete a note
4. Exit

Enter your choice:

1. Retrieve a Note
Select option 1.
The application displays all saved PDF notes.
Enter the number corresponding to the note you want to open.
The PDF opens using your system's default PDF viewer.
Enter 0 to cancel.
2. Store a PDF
Select option 2.
Drag and drop a PDF file into the terminal.
Press Enter.
Enter a custom title for the PDF.
The file is copied into the notes directory with the specified title.

Example:

text
1. Drag and drop your PDF file into this window and press Enter:
"C:\Users\User\Downloads\Java_Notes.pdf"

2. Enter a custom title/name for this note:
Java Programming

Note saved successfully as: .../notes/Java Programming.pdf


If no custom title is entered, the original PDF filename is used.

If a note with the same name already exists, the application asks whether you want to overwrite it.

3. Delete a Note
Select option 3.
View the list of saved notes.
Enter the number of the note you want to delete.
Confirm the deletion by entering y.
Entering anything else cancels the operation.

Note: Deleted files cannot be recovered through the application.

4. Exit

Select option 4 to close the application.

📁 Project Structure
text
Notes-Manager/
│
├── Main.java
│
└── notes/
    ├── Java Programming.pdf
    ├── Data Structures.pdf
    └── Operating Systems.pdf


Note: The notes/ directory is automatically created when the application first accesses it. You do not need to create it manually.

🧩 Code Organization

The project is divided into multiple classes, each responsible for a specific task.

Class	Responsibility
NotesConfig	Manages the notes directory and retrieves saved PDF files.
RetrieveNotes	Displays saved notes and opens selected PDFs.
StoreNotes	Processes drag-and-drop paths, sanitizes titles, and saves PDF files.
DeleteNotes	Handles deletion of saved PDF notes.
Main	Provides the menu-driven interface and coordinates application operations.
⚙️ How It Works
All PDF notes are stored inside a local notes/ directory.
When a PDF is added, the application copies it into this directory.
Each PDF is saved using the custom title provided by the user.
When retrieving notes, the application scans the directory and displays all PDF files in alphabetical order.
The selected PDF is opened using Java's Desktop API.
When deleting a note, the corresponding file is permanently removed from the directory.
⚠️ Limitations
Only PDF files are supported.
The application is terminal-based and does not have a graphical user interface.
Opening PDFs requires desktop support and an available default PDF viewer.
Drag-and-drop behavior depends on terminal support.
Notes are stored locally and are not synchronized across devices.
Deleting a note permanently removes the file.
The application does not currently support searching, categorizing, or editing notes.
🔮 Future Improvements

Possible enhancements for future versions:

Add a graphical user interface using Java Swing or JavaFX.
Implement a search feature to find notes by title.
Support additional document formats.
Add categories and tags for organizing notes.
Add the ability to rename existing notes.
Implement note backups and recovery.
Add password protection for private notes.
🤝 Contributing

Contributions, suggestions, and improvements are welcome!

Fork the repository.
Create a new branch for your feature.
Commit your changes.
Push the branch to your fork.
Open a Pull Request.
📄 License

This project is open-source. You are free to use, modify, and distribute it.
Built with Java ☕

A simple way to organize and manage your PDF notes.
