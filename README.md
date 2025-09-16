# file_automation
.

🚀 Features

Automatically sorts files into folders based on their extensions.

Supported categories:

Images → .jpg, .jpeg, .png, .gif

Documents → .pdf, .docx, .txt, .xlsx

Videos → .mp4, .mov, .avi

Audio → .mp3, .wav

Archives → .zip, .rar

Others → Any unsupported file type.

Creates folders if they don’t exist.

Prevents clutter by moving files into the right place.

📋 Requirements

Python 3.x

No external dependencies (only built-in libraries os and shutil).

⚙️ Installation & Usage

Clone this repository or copy the script.

git clone https://github.com/Dev-Bolu/file_automation.git
cd file-organizer


Run the script:

python organize_files.py


Enter the folder path you want to organize when prompted.

Enter the folder path to organize: C:\Users\YourName\Downloads


Files will be sorted automatically into subfolders.

📝 Example

Before running:

Downloads/
 ├── image1.jpg
 ├── resume.docx
 ├── video.mp4
 ├── song.mp3
 └── randomfile.xyz


After running:

Downloads/
 ├── Images/
 │    └── image1.jpg
 ├── Documents/
 │    └── resume.docx
 ├── Videos/
 │    └── video.mp4
 ├── Audio/
 │    └── song.mp3
 └── Others/
      └── randomfile.xyz

⚠️ Error Handling & Limitations

Nonexistent folder: If the entered folder path does not exist, the script prints an error message and exits safely.

File conflicts: If two files with the same name exist in the same category, the script will overwrite the existing file when moving. To avoid data loss, rename files before organizing.

Read/Write permissions: The script requires permission to access and move files. If the folder is protected, run the script with the necessary privileges.

Unsupported extensions: Files with extensions not listed in the predefined categories will be placed in the "Others" folder.

Large directories: For directories with thousands of files, execution may take some time since each file is processed individually.

🤝 Contribution

Feel free to fork this project and add:

More file types (e.g., code files, presentations).

Logging instead of simple print statements.

GUI support for easier use.
