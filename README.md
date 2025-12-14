NOVAH Messenger 🔒
Secure, Private, Invite-Only Chat PWA
NOVAH Messenger is a sleek, modern, and privacy-focused Progressive Web App (PWA) designed for secure communication. It operates on a strict Invite-Only system where users can create private channels or join existing ones via unique access codes.
> Built by Shahzaib Muzaffar
> 
🚀 Key Features
 * Private Channels: Create a unique, encrypted channel instantly.
 * Invite System: Share access via a generated 6-digit code or a direct invite link.
 * No Sign-Up Required: Uses anonymous authentication—just pick a display name and chat.
 * Real-Time Sync: Messages appear instantly across all devices.
 * Zero-AI / Pure Chat: A distraction-free environment focused solely on human-to-human connection.
 * PWA Ready: Installable on Android and iOS as a native-like app.
 * Dark Mode UI: Optimized for low-light environments and battery saving.
🛠️ Setup Instructions
This project is a Single-File Web App. You can host it anywhere (GitHub Pages, Vercel, Netlify) for free.
1. Configure Firebase (Backend)
To make the chat work, you need your own free database:
 * Go to Firebase Console.
 * Create a new project (e.g., novah-chat).
 * Enable Authentication:
   * Go to Build > Authentication > Get Started.
   * Select Anonymous and enable it.
 * Enable Database:
   * Go to Build > Firestore Database.
   * Click Create Database > Start in Test Mode.
 * Get Your Keys:
   * Go to Project Settings (Gear Icon).
   * Scroll to "Your apps", click the Web icon (</>), and register the app.
   * Copy the firebaseConfig object (API Key, Project ID, etc.).
2. Connect Your Code
 * Open index.html in a text editor (Notepad, VS Code).
 * Find the section labeled // 1. FIREBASE CONFIGURATION.
 * Replace the placeholder keys with your own keys from step 1.
 * Save the file.
🌐 How to Host (Free)
Method 1: GitHub Pages (Recommended)
 * Create a new repository on GitHub.
 * Upload your index.html file.
 * Go to Settings > Pages.
 * Under Branch, select main and click Save.
 * Your app will be live at https://yourusername.github.io/repo-name.
Method 2: Vercel / Netlify
 * Simply drag and drop the folder containing index.html into the Vercel or Netlify dashboard.
 * It will be deployed instantly.
📱 How to Use
 * Open the App: Visit your deployed link.
 * Create a Room: Click "Create New" to generate a private channel code.
 * Invite Friends: Go to Settings, copy the Invite Link, and send it to your friend.
 * Join a Room: Friends just click the link, enter their name, and start chatting!
📄 License
This project is created by Shahzaib Muzaffar.
Feel free to use and modify it for personal or educational purposes.
