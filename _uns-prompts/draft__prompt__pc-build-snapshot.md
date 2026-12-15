<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Give a prompt to create the snapshot

Use this text as a prompt template and replace the ALL‑CAPS placeholders with your Belarc output pieces:

***

# 🖥️ PC Build Snapshot – Prompt

Format the following Belarc Advisor report into clean Markdown using an H1/H2 structure with emojis for each section.

## 🎯 Formatting goals

- Use exactly one top-level H1 title for the whole build.
- Use multiple H2 section headers, each beginning with a relevant emoji.
- Use short bullet lists under each H2 for key specs.
- Keep wording concise and technical where appropriate.
- Do not add information that is not present in the source text.
- Redact or omit any serial keys or license keys if present.


## 🧱 Section layout

Follow this general layout (only include sections that are actually present in the input data):

- `# 🖥️ PC Build Snapshot – SYSTEM_NAME`
- `## 📅 Snapshot Info`
    - Capture date/time
    - Logged-in user
    - Computer name / domain or workgroup
- `## 🧩 Operating System`
    - OS name and edition
    - Version / build / install date
    - Activation status (if present)
- `## ⚙️ CPU & Motherboard`
    - Processor model, core/thread count, base speed
    - Motherboard manufacturer/model
    - BIOS/UEFI vendor and version
- `## 🧠 Memory`
    - Total RAM
    - Per-slot configuration (size, type, speed) if listed
- `## 💾 Storage`
    - Each drive: model, size, type (HDD/SSD/NVMe if noted)
    - Partitions/volumes with capacity and free space if provided
- `## 🎮 Graphics & Display`
    - GPU model(s)
    - Monitor(s) model and resolution, if listed
- `## 🔊 Audio`
    - Audio devices or chipsets listed in the report
- `## 🌐 Network`
    - Network adapters (Ethernet/Wi‑Fi) with names and speeds
    - IP/MAC addresses only if needed and non-sensitive for the snapshot
- `## 🔐 Security & Updates`
    - Antivirus products and status
    - Firewall status
    - Important missing security updates if listed
- `## 🧩 Installed Hardware/Devices`
    - Any additional controllers, USB devices, or peripherals mentioned


## 📥 Input

Use this Belarc Advisor analysis as the only source of truth:

```
PASTE_FULL_BELARC_ADVISOR_OUTPUT_HERE
```

Now produce the final Markdown snapshot according to the rules above.

