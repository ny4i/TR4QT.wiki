# Running TR4QT for the First Time

This guide walks you through setting up TR4QT and logging your first QSO.

## Platform-Specific Launch Instructions

### Windows

1. Run the installer (`TR4QT-Setup.exe`)
2. If Windows Defender SmartScreen appears, click **More info** → **Run anyway**
3. Follow the installation wizard
4. Launch from Start Menu or Desktop shortcut

**Data location:** `%LOCALAPPDATA%\TR4QT\`

### macOS

1. Open the DMG file
2. Drag TR4QT to Applications
3. **First launch only:** Right-click → Open (bypasses Gatekeeper)
4. Click **Open** when prompted about unidentified developer

**Data location:** `~/Library/Application Support/TR4QT/`

### Linux (x86_64 AppImage)

```bash
chmod +x TR4QT-x86_64.AppImage
./TR4QT-x86_64.AppImage
```

### Raspberry Pi (ARM64 AppImage)

```bash
chmod +x TR4QT-aarch64.AppImage
./TR4QT-aarch64.AppImage
```

**Data location (Linux/Pi):** `~/.local/share/TR4QT/`

---

## Step 1: Configure Your Station

The first thing to do is set up your station information. This is essential for contest exchanges and scoring.

1. Go to **File → Preferences** (or **TR4QT → Preferences** on macOS)
2. Select the **Station** tab
3. Fill in:

| Field | Description | Example |
|-------|-------------|---------|
| **Callsign** | Your amateur radio callsign (required) | `W1ABC` |
| **Grid Square** | 4 or 6 character Maidenhead locator | `FN42` or `FN42ab` |
| **CQ Zone** | Your CQ zone (1-40) | `5` |
| **ITU Zone** | Your ITU zone (1-90) | `8` |
| **ARRL Section** | Your ARRL/RAC section (for domestic contests) | `CT` |
| **Continent** | Your continent | `NA` |

4. Click **OK** to save

**Why this matters:**
- Your callsign appears in Cabrillo exports
- Grid square is used for VHF contests and distance calculations
- CQ/ITU zones are sent as exchanges in many contests
- Continent determines QSO point values (same continent vs DX)

---

## Step 2: Download Country Data (CTY.DAT)

CTY.DAT enables TR4QT to look up country, zone, and continent from any callsign. This powers exchange auto-fill and multiplier tracking.

1. Go to **Tools → Download CTY.DAT**
2. Wait for download to complete
3. You'll see a confirmation message

**Tip:** Re-download periodically to get updates for new callsign allocations.

---

## Step 3: Configure Your Radio (Optional)

If you have a radio connected via USB/serial or network, TR4QT can automatically track frequency, band, and mode.

### Connect via USB/Serial

1. Go to **Radio → Configure Radio**
2. Select your **Radio Model** from the dropdown (200+ models supported)
3. Select the **Port**:
   - Windows: `COM3`, `COM4`, etc. (check Device Manager)
   - macOS: `/dev/tty.usbserial-xxx`
   - Linux: `/dev/ttyUSB0` or `/dev/ttyACM0`
4. Set **Baud Rate** (check your radio's manual, common values: 9600, 19200, 38400)
5. Click **Test Connection** to verify
6. Click **OK** to save

### Connect via Network (rigctld)

If using Hamlib's rigctld:

1. Set **Port** to your rigctld address: `192.168.1.100:4532`
2. Select **Hamlib NET rigctl** as the model

### Activate Connection

1. Go to **Radio → Connect**
2. The status bar shows connection state and current frequency
3. TR4QT will automatically log the correct band/mode for each QSO

**Not required:** You can log QSOs without a radio connection by manually selecting band/mode.

---

## Step 4: Select a Contest

### Starting a New Contest

1. Go to **File → New Contest** (Ctrl+N / Cmd+N)
2. The Contest Chooser dialog appears
3. Select your contest type:
   - CQ World Wide (CQ WW)
   - CQ WPX
   - ARRL Field Day
   - Winter Field Day
   - And more...
4. Set the **Start Date/Time** and **Mode** (CW, SSB, RTTY)
5. Click **OK**

### Contest-Specific Settings

Some contests prompt for additional information:
- **Field Day:** Class (1A, 2B, etc.) and ARRL Section
- **Sweepstakes:** Precedence, Check, Section
- **State QSO Parties:** Your state/county

---

## Step 5: Log Your First QSO

With your station configured and contest selected, you're ready to log contacts.

### The Main Window

```
┌─────────────────────────────────────────────────────┐
│  Band Summary: 160 80 40 20 15 10                   │
│                 0   0  12  45  23  8                │
├─────────────────────────────────────────────────────┤
│  Callsign: [________]   RST: [599]   Zone: [__]    │
│                                          [LOG]      │
├─────────────────────────────────────────────────────┤
│  #   Time   Call    Freq    Mode  Sent  Rcvd  Pts M│
│  1   1423   W1XYZ   14.025  CW    599   05    3   ✓│
│  2   1425   DL1ABC  14.030  CW    599   14    3   ✓│
└─────────────────────────────────────────────────────┘
│  Score: 6 × 2 = 12        QSOs: 2    Mults: 2      │
└─────────────────────────────────────────────────────┘
```

### Logging Workflow

1. **Type the callsign** in the Callsign field
2. **Exchange auto-fills** based on:
   - Previous QSOs with this station (exchange memory)
   - CTY.DAT lookup (zone, country)
   - Contest defaults
3. **Tab** to move between exchange fields
4. **Adjust** any incorrect exchange values
5. **Press Enter** or click **Log** to save the QSO
6. The callsign field clears, ready for the next contact

### Visual Indicators

- **Red background on callsign:** Duplicate contact (already worked on this band/mode)
- **✓ in Mult column:** New multiplier
- **Highlighted row:** Multiplier QSO

### Essential Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| **Enter** | Log QSO |
| **Tab** | Next field |
| **Shift+Tab** | Previous field |
| **Ctrl+Backspace** | Delete last QSO |
| **Alt+B / Opt+B** | Band up |
| **Alt+V / Opt+V** | Band down |
| **Escape** | Clear entry fields |

---

## Step 6: Download LoTW Users (Optional)

Highlight stations that use Logbook of the World:

1. Go to **Tools → Download LoTW Users**
2. Stations with LoTW accounts show a visual indicator

This helps you prioritize QSL confirmations.

---

## Understanding the Score Display

TR4QT calculates your score in real-time:

```
Score: 1,234 × 45 = 55,530
       ─────   ──   ──────
       Points  Mults Total
```

- **Points:** Sum of QSO point values (varies by contest rules)
- **Mults:** Unique multipliers (zones, countries, sections, etc.)
- **Total:** Points × Multipliers

### QSO Points (typical)

Most CQ contests:
- Same continent: 1 point (Phone), 2 points (CW)
- Different continent: 3 points

### Multipliers

Contest-dependent:
- **CQ WW:** CQ Zones + Countries (per band)
- **CQ WPX:** Prefixes (per band)
- **Field Day:** ARRL Sections

---

## After the Contest

### Export for Submission

1. Go to **File → Export → Cabrillo**
2. Review the header information
3. Save the `.log` file
4. Submit to the contest sponsor's website

### Export for LoTW/Clublog

1. Go to **File → Export → ADIF**
2. Save the `.adi` file
3. Upload to LoTW, Clublog, QRZ, etc.

---

## Tips for Success

1. **Download CTY.DAT first** — Exchange prediction depends on it
2. **Configure your station completely** — Missing zone/section causes scoring errors
3. **Test radio connection before the contest** — Don't troubleshoot during the contest
4. **Use keyboard shortcuts** — Much faster than mouse clicking
5. **Let auto-fill work** — Only correct exchanges when needed

---

## Getting Help

- **In-app:** Help menu
- **Wiki:** [github.com/ny4i/TR4QT/wiki](https://github.com/ny4i/TR4QT/wiki)
- **Issues:** [github.com/ny4i/TR4QT/issues](https://github.com/ny4i/TR4QT/issues)
