# 💕 Made For You — Romantic Gift Website

A beautiful, interactive romantic gift website built with React.js, React Router, and Framer Motion.

## 🚀 Quick Start

```bash
# 1. Install dependencies
npm install

# 2. Start the dev server
npm start

# 3. Open http://localhost:3000
```

## 🎨 Customize It

### 1. Anniversary Date
Open `src/pages/Menu.js` and change this line:
```js
const ANNIVERSARY_DATE = new Date('2020-06-15');
```

### 2. Photo Memories
Open `src/pages/Photos.js` and edit the `MEMORIES` array.
To use **real photos**, add your images to `public/photos/` folder, then:
```js
// Change this:
{ emoji: '🌅', caption: 'Our first sunrise together' }

// To this:
{ img: '/photos/sunrise.jpg', caption: 'Our first sunrise together' }
```
Then update the polaroid render in `Photos.js`:
```jsx
{mem.img
  ? <img src={mem.img} alt={mem.caption} style={{ width:'100%', height:'148px', objectFit:'cover' }} />
  : <div ...>{mem.emoji}</div>
}
```

### 3. Love Letter
Open `src/pages/Letter.js` and replace the text in:
```js
const LETTER_PARA1 = "Your first paragraph...";
const LETTER_PARA2 = "Your second paragraph...";
const LETTER_PARA3 = "Your third paragraph...";
```

### 4. Flower Quotes
Open `src/pages/Flowers.js` and edit the `BOUQUETS` array — change quotes, names, and meanings.

## 📁 Project Structure

```
src/
├── App.js                  # Router + auth guard
├── index.js / index.css    # Entry + global styles
├── pages/
│   ├── Welcome.js          # Landing page with yes/no
│   ├── Menu.js             # Main menu + countdown
│   ├── Photos.js           # Polaroid memory gallery
│   ├── Letter.js           # Typewriter love letter
│   └── Flowers.js          # Flower bouquets
└── components/
    ├── Navbar.js           # Top navigation
    ├── FloatingHearts.js   # Ambient heart particles
    └── CustomCursor.js     # Heart-shaped cursor
```

## 🌐 Deploy (Free)

**Netlify (easiest):**
1. Run `npm run build`
2. Drag the `build/` folder to [netlify.com/drop](https://netlify.com/drop)

**Vercel:**
```bash
npm install -g vercel
vercel
```

**GitHub Pages:**
```bash
npm install gh-pages --save-dev
# Add "homepage": "https://yourusername.github.io/made-for-you" to package.json
# Add scripts: "predeploy": "npm run build", "deploy": "gh-pages -d build"
npm run deploy
```

## ✨ Features

- 💖 Animated welcome page with "No" button that runs away
- 💕 Floating hearts ambient background on all pages
- 🖱️ Custom romantic cursor
- 📸 Polaroid photo gallery with hover animations
- 💌 Typewriter love letter animation
- 💐 Flower bouquets with falling petal effects on hover
- ⏱️ Live anniversary countdown (years + months + days)
- 📱 Fully responsive (mobile, tablet, desktop)
- 🔒 Pages locked until "Yes" is clicked
