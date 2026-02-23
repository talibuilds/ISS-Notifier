# ISS Notifier

A lightweight Python daemon that tracks the International Space Station in real time and fires an email alert the moment it passes overhead — but only when it is dark enough to actually see it with the naked eye.

---

## How It Works

Two independent conditions must both evaluate to `True` before any notification is dispatched:

1. **ISS Proximity Check**
   Queries the [Open Notify ISS Now API](http://api.open-notify.org/iss-now.json) to pull the station's live latitude and longitude. The position is compared against a configurable ±5-degree bounding box centered on the observer's coordinates. If the ISS falls within that window, condition one is satisfied.

2. **Darkness Check**
   Queries the [Sunrise-Sunset API](https://api.sunrise-sunset.org/json) for the current day's sunrise and sunset hours at the observer's location. The local system hour is compared against those values. If the current time falls outside daylight hours, condition two is satisfied.

When both conditions pass simultaneously, the script opens a TLS-encrypted SMTP connection to Gmail and sends a plain-text email prompting the observer to look up.

---

## Project Structure

```
ISS Notifier/
├── main.py            # Core logic: position polling, night check, SMTP dispatch
└── requirements.txt   # Runtime dependencies
```

---

## Dependencies

```
requests
```

Install via pip:

```bash
pip install -r requirements.txt
```

The rest of the stack — `smtplib`, `datetime`, `time`, `os` — is part of the Python standard library and requires no additional installation.

---

## Configuration

The script reads sensitive credentials from environment variables. Set the following before running:

| Variable      | Description                                    |
|---------------|------------------------------------------------|
| `MY_EMAIL`    | Gmail address used for both sender and recipient |
| `MY_PASSWORD` | Gmail App Password (not your account password) |

**On Linux / macOS:**

```bash
export MY_EMAIL="your_address@gmail.com"
export MY_PASSWORD="your_app_password"
```

**On Windows (PowerShell):**

```powershell
$env:MY_EMAIL = "your_address@gmail.com"
$env:MY_PASSWORD = "your_app_password"
```

> **Note:** Gmail requires an [App Password](https://support.google.com/accounts/answer/185833) when 2-Step Verification is active. Using your raw account password will result in an authentication failure.

Observer coordinates are hardcoded in `main.py`:

```python
MY_LAT = 12.984918   # Latitude  (Bangalore, IN — update as needed)
MY_LONG = 77.578493  # Longitude
```

Adjust these values to match your actual location.

---

## Usage

Run the script once manually:

```bash
python main.py
```

To poll continuously on a schedule, wrap it with a system scheduler:

**Linux / macOS — cron (every 60 seconds approximation via minute-level cron):**

```bash
* * * * * /usr/bin/python3 /path/to/main.py
```

**Windows — Task Scheduler:**
Create a basic task that triggers every minute pointing to `python main.py`.

---

## APIs Used

| API | Endpoint | Purpose |
|-----|----------|---------|
| Open Notify | `http://api.open-notify.org/iss-now.json` | Real-time ISS position |
| Sunrise-Sunset | `https://api.sunrise-sunset.org/json` | Sunrise and sunset hours by coordinate |

Both APIs are free and require no authentication key.

---

## Security Notes

- Credentials are never stored in source files. They are injected at runtime via environment variables.
- The SMTP connection is upgraded to TLS via `starttls()` before any authentication data is transmitted.
- Do not commit `.env` files or hardcoded secrets to version control.

---

## Author

Talib Khan
