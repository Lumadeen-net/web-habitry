# HABITRY Web - Netlify Deployment Guide

This folder contains the web version of HABITRY ready for deployment to Netlify.

## Quick Start

### 1. Clone or Upload to GitHub
```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin <your-github-repo-url>
git push -u origin main
```

### 2. Deploy to Netlify

#### Option A: Connect GitHub Repository (Recommended)
1. Go to [Netlify](https://netlify.com)
2. Click "New site from Git"
3. Choose GitHub and authorize
4. Select this repository
5. Build settings should auto-fill:
   - Build command: `npm run build`
   - Publish directory: `dist`
6. Add environment variables in Netlify dashboard:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`
   - `GEMINI_API_KEY`
7. Click "Deploy site"

#### Option B: Drag & Drop (Quick Test)
1. Run `npm install && npm run build`
2. Go to [Netlify Drop](https://app.netlify.com/drop)
3. Drag the `dist` folder to deploy
4. ⚠️ Note: Environment variables won't work with this method

### 3. Configure Environment Variables

In Netlify Dashboard:
1. Go to Site settings → Build & deploy → Environment
2. Add your variables:
   ```
   VITE_SUPABASE_URL=https://your-project.supabase.co
   VITE_SUPABASE_ANON_KEY=your_anon_key_here
   GEMINI_API_KEY=your_api_key_here
   ```

### 4. Redeploy
After adding environment variables, trigger a new deploy:
- Push to main branch, OR
- Click "Trigger deploy" in Netlify dashboard

## Getting Your Keys

### Supabase
1. Go to [Supabase](https://supabase.com)
2. Create a new project or select existing
3. Go to Settings → API Keys
4. Copy `URL` and `anon key`

### Google Gemini
1. Go to [Google AI Studio](https://ai.google.dev)
2. Create API key
3. Copy and add to Netlify

## Local Testing

```bash
# Install dependencies
npm install

# Create .env.local file with your variables
echo "VITE_SUPABASE_URL=..." > .env.local
echo "VITE_SUPABASE_ANON_KEY=..." >> .env.local
echo "GEMINI_API_KEY=..." >> .env.local

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

## Project Structure

```
HABITRY-Web/
├── src/                    # React source code
│   ├── components/        # React components
│   ├── lib/              # Utility libraries
│   ├── services/         # Business logic
│   ├── store/            # Zustand state management
│   ├── utils/            # Helper functions
│   ├── App.tsx           # Main app component
│   └── main.tsx          # Entry point
├── index.html            # HTML template
├── package.json          # Dependencies
├── vite.config.ts        # Vite configuration
├── tsconfig.json         # TypeScript configuration
├── netlify.toml          # Netlify configuration
├── .env.example          # Environment variable template
└── README.md             # Original project README
```

## Features

✅ React 19 with TypeScript
✅ Tailwind CSS styling
✅ Supabase authentication & database
✅ Habit tracking with streaks
✅ AI-powered habit suggestions (Google Gemini)
✅ Real-time notifications
✅ Responsive design for mobile & desktop
✅ Dark mode support

## Troubleshooting

### Blank page after deploy
- Check that environment variables are set in Netlify
- Check browser console for errors
- Verify Supabase URL and keys are correct

### Build fails
- Run `npm install` locally to check for dependency issues
- Check Node.js version (should be 18+)
- Review Netlify build logs for specific errors

### API calls failing
- Ensure Supabase project is active
- Check Supabase API keys are correct
- Verify RLS policies allow public access if needed
- Check browser CORS in network tab

## Support

For more information:
- [Netlify Docs](https://docs.netlify.com)
- [Vite Docs](https://vitejs.dev)
- [React Docs](https://react.dev)
- [Supabase Docs](https://supabase.com/docs)

---

**Ready to deploy!** Push this folder to GitHub and connect it to Netlify. 🚀
