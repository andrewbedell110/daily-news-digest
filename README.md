# Daily News Digest

Automated daily email digest powered by Claude AI. Runs every morning via GitHub Actions, fetches live headlines from RSS feeds, formats them with Claude, and sends to andrewb@sensorhubb.com.

## Sections
- Tech News
- US News
- Worldwide News
- SensorHubb / IoT Industry Updates

## Schedule
Runs daily at 9 AM Eastern. Trigger manually via Actions → Daily News Digest → Run workflow.

## Secrets required
| Secret | Description |
|--------|-------------|
| `ANTHROPIC_API_KEY` | Claude API key for digest formatting |
| `GMAIL_APP_PASSWORD` | Gmail App Password for sending |
