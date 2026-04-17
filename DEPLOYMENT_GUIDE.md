# Deployment Guide: Moving EduSmart AI to the Cloud

Follow these steps to host your app in the cloud for free so it works on any mobile phone and stores everything in your Google/Supabase account.

## Step 1: Create a GitHub Repository
1.  Login to [GitHub.com](https://github.com).
2.  Create a new **Private Repository** named `edusmart-ai`.
3.  Upload all the files from the `cloud-app` folder on your computer to this repository.

## Step 2: Setup Database (Supabase)
1.  Go to [Supabase.com](https://supabase.com) and create a free project.
2.  Go to **Project Settings** -> **API**.
3.  Copy your **Project URL** and **anon public Key**.
4.  Open `cloud-app/public/app.js` and paste them into these lines:
    ```javascript
    supabaseUrl: 'PASTE_HERE',
    supabaseKey: 'PASTE_HERE',
    ```

## Step 3: Deploy to Vercel (Free Hosting)
1.  Go to [Vercel.com](https://vercel.com) and connect your GitHub account.
2.  Click **"Import"** on your `edusmart-ai` repository.
3.  Click **"Deploy"**.
4.  Vercel will give you a link like `https://edusmart-ai.vercel.app`. **This is your app!**

## Step 4: Automating PDF Reading
1.  In your app, go to the **Parent** tab (the shield icon).
2.  Paste any link to a school PDF from the internet.
3.  Tap **"Start AI Reading"**.
4.  The AI (Gemini) will read the PDF, extract the lessons, and save them to your Cloud Database automatically. Your children will see the new lessons on their Home screen immediately!

---

> [!IMPORTANT]
> **Gemini API Key**: To make the "AI Reading" work, ensure you have your Gemini API key from [Google AI Studio](https://aistudio.google.com/).
