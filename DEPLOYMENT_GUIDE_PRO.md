# Pro Deployment Guide: EduSmart AI Ultimate

This guide will help you deploy the **Ultimate Pro Version** of your app to your GitHub account (`bishnuprasadrijalofficial@gmail.com`).

## 1. Quick Setup for GitHub
1.  Go to [github.com/new](https://github.com/new).
2.  Name your repository `edusmart-pro`.
3.  Upload all files from your `cloud-app` folder.

## 2. Setting Up the AI Sync (Gemini)
To make the "Auto-Sync" work, you need a Gemini API Key:
1.  Go to [Google AI Studio](https://aistudio.google.com/).
2.  Click **"Get API Key"**.
3.  Open `cloud-app/api/sync.js` and ensure it uses your key.

## 3. How to Use the "Pro" Features
Once the app is live:
- **Coding Class**: Your children will see a "Coding" subject automatically if they are in Class 2 or higher.
- **Code Playground**: They can tap the "Code" icon in the bottom menu to write real HTML/CSS/JS and see it running instantly.
- **AI Sync Engine**: 
    - Go to the **Parent Hub** (Shield icon).
    - Tap **"Sync AI Now"**.
    - The AI will crawl the Nepal textbook sites and your provided links to find the latest model questions and updates.
- **Bilingual Switch**: During any lesson, tap the **Language** icon in the top right to switch between English and Nepalese voices.

## 4. GitHub Connection Tips
- Since you provided your email, you can even use **GitHub Actions** to automatically update the app every month. 
- The AI Sync Engine is designed to run locally in the browser for now, but can be moved to a "Cloud Function" for automatic background updates.

---

**Your children are now equipped with a world-class educational tool!**
