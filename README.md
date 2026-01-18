# FNDTN Tracker - Generic Version

**Live App**: https://ptonagh.github.io/fndtn-tracker-generic/

A Progressive Web App (PWA) for comprehensive performance tracking with personalized recovery monitoring, supplement scheduling, workout logging, and nutrition analysis.

---

## Features

### 🎯 Setup Wizard
- **Basic Path** (4 steps): Quick setup in ~2 minutes
  - Welcome
  - Profile (name, age, gender, height, weight, goal)
  - HRV baseline
  - Setup choice

- **Advanced Path** (7 steps): Full customization in ~5 minutes
  - All basic steps PLUS:
  - Genetic variant configuration
  - Recovery formula customization
  - Supplement schedule builder

### 📊 Recovery Tracking
- Personalized recovery formula using your HRV baseline
- Multi-device support: **Fitbit** and **Whoop**
- Automatic daily sync
- Status system: GREEN (75%+), AMBER (60-74%), RED (<60%)

### 💊 Supplement Tracking
- Custom supplement schedules with time blocks
- Tap-to-check interface with progress tracking
- Automatic daily reset at midnight

### 🏋️ Workout Logging
- Image upload → OCR → AI parsing
- Round-by-round exercise tracking
- Recovery-based intensity recommendations

### 🍽️ Nutrition Analysis
- Meal photo analysis with macro tracking
- Menu recommendations optimized for your profile
- Daily macro targets based on recovery status

### 📈 Analytics Dashboard
- Weekly summary statistics
- Historical trend charts
- CSV data export
- Meal history browser

---

## Getting Started

1. **Open the app**: https://ptonagh.github.io/fndtn-tracker-generic/

2. **Complete setup wizard**:
   - Choose Basic (fast) or Advanced (comprehensive)
   - Enter your profile details
   - Set your HRV baseline

3. **Optional: Connect tracking device**:
   - **For Fitbit**: Register app at [dev.fitbit.com](https://dev.fitbit.com), enter credentials in Settings
   - **For Whoop**: Just click Connect (credentials built-in)

4. **Add to Home Screen** (iPhone):
   - Tap Share button in Safari
   - Select "Add to Home Screen"
   - Enjoy full-screen app experience

---

## Device Setup

### Fitbit
Each user needs their own Fitbit Developer credentials:

1. Go to https://dev.fitbit.com/ and log in
2. Click "Register an App"
3. Set **OAuth 2.0 Application Type** to **"Personal"**
4. Set **Callback URL** to: `https://ptonagh.github.io/fndtn-tracker-generic/callback.html`
5. Copy your **Client ID** and **Client Secret**
6. Open app → Settings → Device OAuth Credentials
7. Paste your credentials
8. Go to Connected Device → Click Fitbit → Authorize

See [FITBIT-SETUP.md](FITBIT-SETUP.md) for detailed instructions.

### Whoop
1. Go to Settings → Connected Device
2. Click Whoop card
3. Log in to Whoop and authorize
4. Done!

---

## API Keys Required

### Google Cloud Vision API
**Purpose**: OCR text extraction from workout/meal photos
**Cost**: First 1,000 images/month FREE
**Setup**: console.cloud.google.com → Enable Cloud Vision API → Create API key
**Configure**: Settings → API Keys → Google Vision API

### Anthropic Claude API
**Purpose**: Intelligent workout parsing, meal analysis, AI recommendations
**Cost**: ~$0.01 per analysis (~$1/month estimated)
**Setup**: console.anthropic.com → Generate API key (starts with sk-ant-api03-)
**Configure**: Settings → API Keys → Claude API

Both API keys are stored locally in your browser only.

---

## Privacy & Security

- **No backend servers**: All data stored in browser localStorage
- **Your data only**: No sharing, no cloud storage, no accounts
- **API keys private**: Stored locally, never sent to any FNDTN servers
- **OAuth secure**: Credentials encrypted, tokens refresh automatically
- **Open source**: All code visible in index.html

---

## Technical Details

- **Technology**: React 18 (CDN), Vanilla JavaScript, Single HTML file
- **Storage**: Browser localStorage (~5-10MB available)
- **Hosting**: GitHub Pages (static hosting)
- **APIs**: Google Vision OCR, Claude AI, Fitbit API, Whoop API
- **Proxy**: Cloudflare Worker (CORS proxy for API calls)
- **PWA**: Works offline, installable, full-screen mode

---

## Browser Support

- **Recommended**: Safari on iOS (best PWA support)
- **Supported**: Chrome, Safari, Edge on desktop
- **Mobile**: iOS Safari (primary target), Android Chrome

---

## Updating Your Profile

- **Edit Profile**: Settings → User Profile → ✏️ Edit Profile
- **Reset Profile**: Settings → User Profile → 🔄 Reset Profile (restarts wizard)
- **Export Data**: Analytics menu → Export Data (CSV files)

---

## Support & Documentation

- **Setup Guide**: See FITBIT-SETUP.md for Fitbit connection instructions
- **Issues**: Check browser console (F12) for error messages
- **Clear Data**: Settings → Clear localStorage to start fresh

---

## Version History

### v1.0 (January 2026)
- Initial release with setup wizard
- Multi-device support (Fitbit + Whoop)
- 7-step setup wizard (basic + advanced)
- User-entered OAuth credentials for Fitbit
- Profile management in Settings
- All features parameterized for any user

---

## Credits

Built with:
- React 18
- Google Cloud Vision API
- Anthropic Claude API
- Fitbit Web API
- Whoop Developer API
- Cloudflare Workers

---

**Live App**: https://ptonagh.github.io/fndtn-tracker-generic/

**Questions?** Check the documentation files in this repository or open an issue.
