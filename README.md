# Ice Machine → Alexa Alerts

Simple static website that lets you push ice-machine status alerts (out of water, bin full, cleaning needed, etc.) to your Amazon Echo devices using the free **Notify Me** Alexa skill.

Built for Ecozy / EcozyHome smart ice makers (and any other ice machine).

## Live site

After enabling GitHub Pages (Settings → Pages → Source: Deploy from branch → `main` / root), the site will be at:

**https://aross197.github.io/ice-machine-alexa-alerts/**

## Quick setup

1. **Enable the Notify Me skill**
   - Alexa app → Skills & Games → search “Notify Me” (by Thomptronics) → Enable.
   - Say “Alexa, open Notify Me” on any Echo.
   - Check the email linked to your Amazon account for the long **access code**.

2. Open the website, paste the access code, and tap any of the preset buttons (or type a custom message).

3. Your Echo will chime and the notification will appear in the Alexa app. Say “Alexa, what are my notifications?” to hear it.

## About EcozyHome

Ecozy ice makers already support:
- Alexa / Google for basic on/off control
- Push notifications to the EcozyHome phone app when the ice bin is full or water is low

There is **no public API, IFTTT channel, or webhook** from EcozyHome at this time, so fully automatic status alerts to Alexa are not possible natively. This site gives you a one-tap (or automation-friendly) way to send the same alerts as Alexa notifications.

## Calling the API from other tools (recommended for automation)

The Notify Me endpoint is simple:

```
POST https://api.notifymyecho.com/v1/NotifyMe
Content-Type: application/json

{
  "notification": "Ice machine is out of water",
  "accessCode": "YOUR_ACCESS_CODE",
  "title": "Ice Machine"
}
```

You can call this from:
- IFTTT Webhooks
- Home Assistant
- A smart plug / power monitor (if the machine’s power draw changes noticeably)
- Any script or serverless function

**Note on browser CORS:** Some browsers block direct calls from a static page. If the “Send” button fails with a network/CORS error, use one of the server-side methods above or a free proxy/serverless function.

## Rate limits

Amazon limits notifications to roughly 5 per 5-minute window per user. The skill returns HTTP 429 when exceeded.

## License

MIT – do whatever you want with it.
