# DREAM FX deployment bundle

Includes your original main dashboard (`public/index.html`), original key generator (`public/keys.html`), and a Node.js/Express + PostgreSQL licence API.

## Important behaviour
- Keys are `DRX-123456`, expire based on duration starting at first activation, and are bound to the activating request's public IP.
- IP binding can reject legitimate users when their mobile carrier/VPN/network changes their public IP. This implementation follows the supplied UI's stated IP-binding rule; consider device-token binding instead before broad release.
- Admin password is held only in the server environment. Never put it in HTML, GitHub, or a client-side setting.
- The original dashboard says its scanner remains idle until a separate candle feed is configured. Hosting does not create a market-data feed or guarantee signal accuracy. The dashboard is paper-trading only.

## Deploy on Render
1. Create a private GitHub repository and upload the contents of this folder.
2. Create a PostgreSQL database on Render. Copy its **Internal Database URL**.
3. Create a Render Web Service connected to the repository.
4. Runtime: Node. Build command: `npm install`. Start command: `npm start`.
5. Add environment variables:
   - `DATABASE_URL` = Render PostgreSQL Internal Database URL
   - `ADMIN_PASSWORD` = a new, unique password of at least 16 characters
   - `NODE_ENV` = `production`
6. Deploy. The server creates its database table automatically.
7. Open the service URL. Main site: `/`. Admin key generator: `/admin` (or `/keys.html`).
8. In the main site's Licence server setting, enter the Render service URL if it is not already using the same origin. In the key generator's server field, enter the same URL.
9. Test `/api/health`, then log into `/admin` with the `ADMIN_PASSWORD` value and generate a test key.

## Security checklist
- Keep the GitHub repository private.
- Use HTTPS (Render provides it).
- Use a unique admin password; rotate it if exposed.
- Do not commit `.env` or database credentials.
- Back up PostgreSQL and restrict access to the Render team.
