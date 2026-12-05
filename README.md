# Void Labs admin (separate from the main site)

Run: `python3 main.py`

Tabs: Prices, Ranks, Zombie Skins, Users. Visiting `/` goes to `/admin`. The main site is a separate static site.

Required environment variables: ADMIN_PASSWORD, SESSION_SECRET (long random), PRICES_KEY (same as the plugin's economy.prices-key), SITE_URL (this site's public address), SERVER_PORT.
Keep these files on a folder that survives restarts: PRICES_FILE, USERS_FILE, RANKS_FILE, SKINS_DIR (and the settings/messages/updates files next to main.py).
Plugin: economy.prices-url = https://<this site>/prices.json
