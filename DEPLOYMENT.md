# Company PC Import Checklist

Use this guide after you copy/import the `Paperless_Skf_Project` folder to the company PC.

## 1. Install prerequisites on company PC

Install:
- Node.js 18+
- MySQL Server 8+
- PM2 and serve

Commands:

```powershell
npm install -g pm2
npm install -g serve
```

## 2. Install project dependencies

From project root:

```powershell
npm install
cd server
npm install
cd ..
```

## 3. Update `.env` (required changes)

Create/update `.env` in project root with company PC values:

```env
DB_HOST=localhost
DB_USER=<your_mysql_user>
DB_PASSWORD=<your_mysql_password>
DB_NAME=paperless_skf

JWT_SECRET=<strong_random_secret>

# Optional:
# Leave this unset if frontend and backend run on SAME company PC.
# Set this only if backend is hosted on a DIFFERENT machine.
# VITE_API_URL=http://<BACKEND_HOST_OR_IP>:5000/api
```

Notes:
- If both frontend and backend run on the same company PC, you do not need to update `VITE_API_URL` when PC IP changes.
- App auto-detects host at runtime and calls `http://<current-host>:5000/api`.

## 4. Initialize database

```powershell
node server/init_db.js
```

## 5. Build frontend

```powershell
npm run build
```

Build again only when frontend code changes, or when you explicitly change `VITE_API_URL`.

## 6. Start services with PM2

```powershell
pm2 start ecosystem.config.cjs
pm2 save
```

Check status:

```powershell
pm2 list
```

## 7. Open firewall ports (important)

```powershell
netsh advfirewall firewall add rule name="SKF Frontend" dir=in action=allow protocol=TCP localport=5173
netsh advfirewall firewall add rule name="SKF Backend" dir=in action=allow protocol=TCP localport=5000
```

## 8. Find company PC LAN IP and share URL

```powershell
ipconfig
```

Share this URL to users in company network:

- `http://<COMPANY_PC_LAN_IP>:5173`

Examples of LAN IPs: `192.168.x.x` or `10.x.x.x`.

## 9. Quick verification from another device

1. Open `http://<COMPANY_PC_LAN_IP>:5173`
2. Try Sign Up / Sign In
3. Submit one record
4. Test Download All Data

## If something fails

- Backend logs:

```powershell
pm2 logs paperless-backend --lines 100
```

- Frontend logs:

```powershell
pm2 logs paperless-frontend --lines 100
```

- Restart all:

```powershell
pm2 restart all
```
