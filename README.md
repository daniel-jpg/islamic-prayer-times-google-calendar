# Islamic Prayer Times → Google Calendar

Simple Google Apps Script that keeps your Google Calendar in sync with **weekly Islamic prayer times** (Fajr, Dhuhr, Asr, Maghrib, Isha).

- Creates a separate calendar called **"Prayer Times"**
- Uses the [Aladhan Prayer Times API](https://aladhan.com/prayer-times-api) for accurate times
- Only shows **today → Saturday** so your calendar doesn’t get flooded
- Adds a popup reminder before each prayer

---

## Quick setup (no coding needed)

1. Go to https://script.google.com/ and create a **New project**.
2. Replace the default code with `Code.gs` from this repo.
3. At the top of the file, edit:

   ```js
   const CITY = 'Berkeley';          // your city
   const COUNTRY = 'United States';  // your country
   const REMINDER_MINUTES = 10;      // minutes before each prayer
