# WKU-Library-Releases

WKU Library Gate — Compiled Windows Installer Releases Only.

## 1. Download & Install (Windows x64)

Download the latest release from the [Releases](https://github.com/digitalibrarywku/WKU-Library-Releases/releases/latest) page:

- **Installer**: `WKU-Library-Gate-<version>-x64.exe` (recommended for standard Windows desktop installation)
- **Portable**: `WKU-Library-Gate-<version>-x64-portable.exe` (runs directly without installation)
- **Checksums**: `SHA256SUMS.txt` (verify downloaded files with `certutil -hashfile <file> SHA256` or PowerShell `Get-FileHash`)

---

## 2. First-Run Setup (New PC)

For security, real PostgreSQL and Koha credentials are **not** bundled in the Windows installer.

### Option A: Built-In Connection Setup Window (Recommended)
1. Launch **WKU Library Gate**.
2. On first run (when configuration is missing), the **Connection Setup** window opens automatically.
3. Enter your PostgreSQL and Koha server settings.
4. Click **Test PostgreSQL** and **Test Koha** to verify each service independently.
5. Click **Save & Connect**. Settings are saved securely to `%APPDATA%\WKU Library Gate\.env`.

> You can reopen this window anytime by right-clicking the Windows system tray icon and choosing **Connection Setup...**.

### Option B: Manual `.env` Configuration

Create a plain text file named `.env` with the following template and fill in your PostgreSQL and Koha server details:

```env
# PostgreSQL Configuration
# DATABASE_URL takes precedence over the individual DB_* fields if set.
DATABASE_URL=
DB_HOST=10.194.1.110
DB_PORT=5432
DB_NAME=lab_manager
DB_USER=postgres
DB_PASSWORD=YOUR_POSTGRES_PASSWORD
DB_MAINTENANCE_DB=postgres
DB_SSL=false
DB_POOL_MAX=10
DB_CONNECTION_TIMEOUT_MS=5000

# Koha REST API Service-Principal Configuration
KOHA_BASE_URL=https://your-koha-server
KOHA_AUTH_METHOD=basic

# Basic credentials (when KOHA_AUTH_METHOD=basic)
KOHA_USERNAME=YOUR_KOHA_SERVICE_USERNAME
KOHA_PASSWORD=YOUR_KOHA_SERVICE_PASSWORD

# OAuth2 credentials (when KOHA_AUTH_METHOD=oauth2)
KOHA_CLIENT_ID=
KOHA_CLIENT_SECRET=

# Request timeout in milliseconds (1000 - 120000)
KOHA_API_TIMEOUT=10000
```

> **Windows Tip:** If using Notepad, choose **Save as type: All Files (`*.*`)** and enter `.env` as the filename so Windows does not save it as `.env.txt`.

#### `.env` Placement Priority
1. **`LABPC_ENV_FILE`** environment variable (if explicitly set)
2. **Current working directory** (`.env`)
3. **Next to the `.exe`** *(recommended for portable `.exe`)* — place `.env` in the same folder as `WKU Library Gate.exe` or `WKU-Library-Gate-<version>-x64-portable.exe`
4. **Electron `resources` folder** inside the installation directory
5. **Windows AppData** *(default writable location)*:
   - Press `Win + R`, type `%APPDATA%\WKU Library Gate`, and press **Enter**
   - Place `.env` at `C:\Users\<YourUser>\AppData\Roaming\WKU Library Gate\.env`

*(Upgrades automatically migrate existing `.env` and preferences from legacy `%APPDATA%\LabManager` when missing.)*

---

## 3. Verify Connection
1. Fully **close and reopen** WKU Library Gate (if minimized to the system tray, right-click the tray icon and select **Exit**, then launch it again).
2. On the Login screen, click the connection status pill (**Connected** / **Backend unavailable**) to open **Service Diagnostics**.
3. Confirm that **Backend API**, **PostgreSQL**, and **Koha REST API** all show **Connected**.
