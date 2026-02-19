# 🐍 Snake Game - GitHub Pages Deployment

A standalone version of the snake game, ready to deploy to GitHub Pages.

## 🚀 Quick Deployment

### Method 1: Manual Setup
1. **Create a new repository** on GitHub named `snake-game`
2. **Upload these files** to the repository
3. **Enable GitHub Pages**:
   - Go to repository Settings → Pages
   - Set "Source" to "GitHub Actions"
   - Save changes
4. **Push to trigger deployment**:
   ```bash
   git init
   git add .
   git commit -m "Initial commit: Snake game"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/snake-game.git
   git push -u origin main
   ```
5. **Access your game** at: `https://YOUR_USERNAME.github.io/snake-game/`

### Method 2: Using GitHub CLI
```bash
# Create repository
gh repo create snake-game --public --clone

# Copy these files to the repository
cp -r /path/to/snake-game-standalone/* snake-game/

# Commit and push
cd snake-game
git add .
git commit -m "Add snake game"
git push

# Enable GitHub Pages via API
gh api -X PATCH /repos/YOUR_USERNAME/snake-game \
  -f pages_build_type="workflow" \
  -f source_branch="main"
```

## 🌐 Expected URL

Your game will be available at:
```
https://YOUR_USERNAME.github.io/snake-game/
```

Replace `YOUR_USERNAME` with your GitHub username.

## 🔧 GitHub Actions Workflow

The `.github/workflows/deploy.yml` file automatically:
- Deploys on every push to `main` branch
- Can be manually triggered from Actions tab
- Deploys all files in the repository root
- Provides a live URL in workflow output

## 🤖 Telegram Notifications (Optional)

To receive notifications when deployment completes:

### 1. Create Telegram Bot
1. Message `@BotFather` on Telegram
2. Send `/newbot`
3. Name it "Snake Game Deployer"
4. Get the bot token

### 2. Get Chat ID
1. Start a chat with your bot
2. Visit: `https://api.telegram.org/bot<TOKEN>/getUpdates`
3. Find `chat.id` in the response

### 3. Add GitHub Secrets
1. Go to repository Settings → Secrets and variables → Actions
2. Add secrets:
   - `TELEGRAM_BOT_TOKEN`: Your bot token
   - `TELEGRAM_CHAT_ID`: Your chat ID

### 4. Test Notifications
Next deployment will send:
- Success: URL and status
- Failure: Error details

## 🎮 Game Features

- **Keyboard controls**: Arrow keys or WASD
- **Touch controls**: On-screen buttons for mobile
- **Score tracking**: Local high score storage
- **Pause/Resume**: Space bar
- **Visual effects**: Glowing snake and food
- **Responsive design**: Works on desktop and mobile

## 📁 Files Included

```
snake-game-standalone/
├── index.html              # Main game file
├── .github/workflows/
│   └── deploy.yml         # GitHub Actions workflow
└── README.md              # This file
```

## 🛠️ Customization

### Change Game Speed
Edit `gameSpeed` variable in `index.html` (line ~80):
```javascript
let gameSpeed = 100; // Lower = faster
```

### Change Colors
Modify CSS variables in `<style>` section:
- Snake: `#00ff88`
- Food: `#ff4757`
- Background: `#1a1a2e` to `#16213e`

### Add More Features
- Power-ups
- Different difficulty levels
- Multiplayer mode
- Sound effects

## 🧪 Testing Locally

1. **Open `index.html`** in any browser
2. **Test controls** and game mechanics
3. **Check mobile view** using browser dev tools

## 🚨 Troubleshooting

### GitHub Pages Not Showing
- Check Actions tab for workflow runs
- Verify repository has GitHub Pages enabled
- Ensure workflow file is in `.github/workflows/`

### Game Not Loading
- Check browser console for errors
- Verify all files are in repository root
- Test with a simpler HTML file first

### Telegram Notifications Not Working
- Verify bot token and chat ID are correct
- Check secrets are properly set
- Test with curl command in workflow

## 📊 Deployment Status

Monitor deployment in:
- **Actions tab**: See workflow progress
- **Settings → Pages**: Check deployment status
- **Telegram**: Receive notifications (if configured)

## 🔄 Update Instructions

To update the game:
1. Modify `index.html`
2. Commit changes
3. Push to `main` branch
4. Deployment triggers automatically
5. Game updates live in 1-2 minutes

## 🎯 Success Checklist

- [ ] Repository created on GitHub
- [ ] Files uploaded to repository
- [ ] GitHub Pages enabled (Source: GitHub Actions)
- [ ] First push completed
- [ ] Workflow run succeeded
- [ ] Game accessible at expected URL
- [ ] Telegram notifications working (optional)

## 🤝 Contributing

Feel free to:
- Report bugs or issues
- Suggest new features
- Submit pull requests
- Share your deployed game

## 📞 Support

For deployment issues:
- Check GitHub Actions logs
- Review GitHub Pages documentation
- Contact repository maintainer

For game issues:
- Test in different browsers
- Check JavaScript console
- Review game code for errors

---

**Happy gaming!** 🐍🎮