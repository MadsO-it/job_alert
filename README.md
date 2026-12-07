# Job Alert

Et personligt jobsøgnings-værktøj. Scraper 3 jobsider, lader Claude vurdere relevansen af hvert opslag op mod min profil, og sender et ugentligt mail-digest med kun de relevante jobs.

Bygget for at slippe for at scrolle jobsider hver dag. Det er min egen kandidat-profil i koden: (nyuddannet cand.it i IT-ledelse fra AAU, juni 2026). Hvis du vil bruge det selv, skal `CANDIDATE_PROFILE`-strengen i `job_alert.py` tilpasses din egen baggrund.

## Hvad det gør

1. Henter aktuelle jobopslag fra 3 jobsider (IT Jobbank, Jobindex, StepStone)
2. Filtrerer på geografi (Storkøbenhavn og Odense)
3. Sorterer opslag fra hvis titlen indeholder senior, test, support, engineer, udvikler eller tekniker (`TITLE_EXCLUDE_PATTERNS`)
4. Lader Claude inddele resten i grøn / gul / rød ud fra min profil. Intet afvises af AI'en; jeg vurderer selv til sidst
5. Husker hvilke opslag der allerede er vist, så du ikke får dubletter

To måder at køre det på:

- **Lokalt (Mac):** `python job_alert.py` sender en HTML-mail grupperet efter farve. Køres ugentligt via `launchd`.
- **GitHub Actions med mail:** samme kørsel som lokalt, men på GitHubs servere og med en profil fra en secret, så værktøjet kan køre for andre end mig. Se [GITHUB_ACTIONS.md](GITHUB_ACTIONS.md).
- **I skyen:** en planlagt Claude-session følger [CLOUD_RUN.md](CLOUD_RUN.md), laver selv farvevurderingen og opdaterer en privat resultatside. Kræver hverken computer, SMTP eller API-nøgle. På resultatsiden kan opslag gemmes; de bliver stående øverst, til de er markeret som søgt eller er taget ned (`check_saved.py` tjekker dem hver morgen). Opslag kan også skjules, fx når en grøn vurdering ikke holder ved nærmere læsning; de flyttes til "Skjulte opslag" under kørslen og kan vises igen derfra.

## Hvorfor

Job-aggregatorer er fyldt med støj. AI-filtrering på en individuel kandidat-profil er klart bedre end keyword-matching, og 50–100 opslag om ugen koster under 10 cent i Claude-kald. Det her løser et konkret personligt problem og undgår at jeg overser noget vigtigt fordi jeg ikke gad åbne IT Jobbank den dag.

## Tech

Python 3.10+, kun to dependencies:

- `requests` til scraping
- `python-dotenv` til at læse `.env`

Mail sendes via `smtplib` (stdlib) som fungerer med en hvilken som helst SMTP-server. Default-konfigurationen er One.com.

## Opsætning

```bash
# 1. Klon og installer
git clone https://github.com/MadsO-it/job_alert.git
cd job_alert
pip install -r requirements.txt

# 2. Konfigurér miljø
cp .env.example .env
# rediger .env med din mail, SMTP og Anthropic-nøgle

# 3. Kør første gang manuelt
python job_alert.py
```

Første kørsel beder om SMTP-password hvis det ikke er sat i `.env` (og gemmer det base64-obfusceret i `.credentials` så du ikke skal indtaste hver gang). Tilsvarende for Anthropic-nøglen.

## Ugentlig kørsel

På macOS, eksempel `launchd` plist (`~/Library/LaunchAgents/com.mads.joballert.plist`):

```xml
<dict>
    <key>Label</key>
    <string>com.mads.joballert</string>
    <key>ProgramArguments</key>
    <array>
        <string>/usr/local/bin/python3</string>
        <string>/sti/til/job_alert/job_alert.py</string>
    </array>
    <key>StartCalendarInterval</key>
    <dict>
        <key>Weekday</key><integer>1</integer>
        <key>Hour</key><integer>9</integer>
    </dict>
</dict>
```

Indlæs med `launchctl load ~/Library/LaunchAgents/com.mads.joballert.plist`.

## Tilpasning

Det meste står i toppen af `job_alert.py`:

| Hvad | Hvor i koden |
|---|---|
| Søgeord til IT Jobbank/StepStone | `IT_JOBBANK_QUERIES`, `STEPSTONE_QUERIES` |
| Geografisk filtrering | `CPH_LOCATIONS`, `EXCLUDED_LOCATIONS` |
| Profil til AI-vurdering | `CANDIDATE_PROFILE` |
| Mail-skabelon | `build_html_email`, `build_plain_text_email` |
| Anden person/profil | `--profile profil.json` (se `apply_profile`) |

## Begrænsninger

- Jobnet og LinkedIn er ikke understøttet da de ikke synes at kunne scrapes
- Brug det kun i moderate mængder og til personlig brug
- AI-vurderinger er ikke perfekte, så nogle opslag er måske mindre relevante. 

## Bygget med Claude

Dele af koden er skrevet i samarbejde med Claude.
