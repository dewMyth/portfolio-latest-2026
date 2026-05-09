# Dewmith Akalanka — Portfolio

Built with React. Designed for Railway deployment.

## Local Development
```bash
npm install
npm start
```

## Build for Production
```bash
npm run build
```

## Deploy to Railway
1. Push this folder to a GitHub repo
2. Connect Railway to the repo
3. Railway auto-detects Node and runs `npm run build`
4. Start command: `npx serve -s build -l $PORT`

## Customization

### Update GitHub links
In `src/components/Projects.js`, update the `github` field for each project:
```js
github: 'https://github.com/YOUR_USERNAME/YOUR_REPO',
```

### Add blog posts
In `src/components/Blog.js`, update the `posts` array with real titles, excerpts, dates, and href links to your Medium/Dev.to/personal blog.

### Update social links
In `src/components/Hero.js` and `src/components/Contact.js`, update the hrefs to your actual profiles.
