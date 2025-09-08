# 🔗 Hey there! Welcome to the URL Shortener

Hey! This is a cool, easy-to-use URL shortening app built with React and TypeScript. It lets you turn those long, messy URLs into short, snappy ones. Plus, you can keep an eye on how many clicks they're getting and manage everything with a sleek Material-UI interface. Sounds fun, right? 😊

## ✨ What You Can Do

- **🔗 Shorten URLs**: Turn long links into short, easy-to-remember codes
- **📊 Track Clicks**: See exactly how many times your shortened URLs have been clicked
- **📈 Check Stats**: Get a full dashboard of analytics for all your links
- **🧹 Auto Cleanup**: Old URLs get cleaned up automatically after 30 days
- **💾 Local Storage**: Everything's saved right in your browser
- **📱 Works Everywhere**: Looks great on your phone or computer
- **🎨 Beautiful UI**: Powered by Material-UI for that modern vibe

## 🛠️ Tech Stack

- **⚛️ Frontend**: React 19 with TypeScript
- **🎨 UI Framework**: Material-UI (MUI) for the pretty parts
- **🛤️ Routing**: React Router DOM to navigate smoothly
- **🔧 Build Tool**: Create React App to get things running
- **💾 Storage**: Your browser's local storage
- **🎭 Styling**: Emotion for that CSS-in-JS magic

## 📦 Let's Get It Running

### What You'll Need

- Node.js (version 16 or higher)
- npm or yarn (whichever you prefer)

### Quick Setup

1. **📂 Head to the project folder**:
   ```bash
   cd FrontendTestSubmission/url-shortener
   ```

2. **📥 Grab the dependencies**:
   ```bash
   npm install
   ```

3. **🚀 Fire up the dev server**:
   ```bash
   npm start
   ```

4. **🌐 Open your browser** and go to `http://localhost:3000`

Easy peasy! 🚀

## 📖 How to Use It

### Making Short URLs

1. Go to the main page
2. Pop your long URL into the input box
3. Hit "Shorten URL"
4. Copy the new short URL (it'll look like `http://localhost:3000/{shortcode}`)

### Checking Your Stats

1. Click the "Statistics" button in the nav
2. See all your shortened URLs, including:
   - The original link
   - The short code
   - How many clicks it's gotten
   - When you created it

### Redirects

- Just visit any shortened URL like `http://localhost:3000/{shortcode}`
- It'll take you straight to the original link
- We track those clicks for you automatically

## 📁 Project Layout

```
src/
├── components/
│   ├── ShortenerPage.tsx    # Where you shorten URLs
│   ├── StatsPage.tsx        # Your stats hub
│   └── RedirectHandler.tsx  # Handles those redirects
├── utils/
│   ├── storage.ts           # Manages local storage
│   └── logger.ts            # Logging stuff
├── App.tsx                  # The main app
├── App.css                  # App styles
├── index.tsx                # Entry point
└── index.css                # Global styles
```

## 🔌 API Stuff

### StorageManager

This handles all your data stuff:

- `StorageManager.shortenURL(url: string)`: Makes a short code for your URL
- `StorageManager.getURL(shortCode: string)`: Gets the original URL from a code
- `StorageManager.incrementClicks(shortCode: string)`: Bumps up the click count
- `StorageManager.getAllURLs()`: Lists all your URLs with stats
- `StorageManager.cleanupExpiredURLs()`: Clears out old links

### Logger

For logging with APIs:

- `logger.initializeFromStorage()`: Loads your saved API details
- `logger.setCredentials(url, key)`: Sets up your API endpoint and key
- `logger.info(component, message)`: Logs info messages

## 🛠️ For Developers

### Handy Scripts

- `npm start`: Runs the app in dev mode
- `npm test`: Kicks off the tests
- `npm run build`: Builds for production
- `npm run eject`: Ejects from Create React App (careful!)

### Building for Production

```bash
npm run build
```

This makes a `build` folder with all the production-ready files.

## 🌐 Browsers We Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## 🤝 Want to Contribute?

1. Fork the repo
2. Make a new branch
3. Do your thing
4. Test it out
5. Send a pull request

We'd love your help! 🙌

## 📄 License

This project's under the MIT License – go wild!

## 👤 Made By

**2201640100284**

## 🙏 Shoutouts

- Built with [Create React App](https://create-react-app.dev/)
- UI goodies from [Material-UI](https://mui.com/)
- Icons courtesy of [Material Icons](https://fonts.google.com/icons)

---

Got questions? Need help? Just reach out to the creator. Happy shortening! 🎉
