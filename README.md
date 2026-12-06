
📚 Lecture 1: Tauri v2 Auto-Updater Plugins & Permissions Setup

Is pehle lecture mein hum dekhenge ke React + Tauri v2 project mein auto-updater lagane ke liye kaun se plugins install karne hote hain, unhein security permissions kaise di jati hain, aur React frontend par "Check for Updates" button ka code kaise likha jata hai.

1. Humein Kin 2 Plugins Ki Zaroorat Hoti Hai?

Tauri v2 mein auto-update system chalane ke liye 2 official plugins lazmi chahiye hote hain:
1. updater Plugin: Yeh server se check karta hai ke nayi update aayi hai ya nahi, aur agar aayi ho toh download karke install karta hai.
2. process Plugin: Update install hone ke baad yeh app ko khud ba khud band karke dubara start (relaunch) karta hai taake naya version screen par aa jaye.

2. Plugins Install Karne Ki Commands

Apne Tauri project ke folder (jahan package.json mojood ho, maslan tauri-app/) mein terminal kholein aur yeh 2 commands ek-ek karke chalayein:
bash
npm run tauri add updater
npm run tauri add process
Use code with caution.
Important Note (Terminal Prompt):
Jab aap yeh commands chalayenge, toh terminal aap se poochega:
? Choose which capabilities to add the permission to: › default
• Keyboard par Spacebar daba kar default ko select karein (chota dot/tick ban jayega) aur Enter daba dein.
• Yeh commands khud hi Rust (Cargo.toml + lib.rs/main.rs) aur React (package.json) dono jagah plugins install aur register kar deti hain.

3. Security Permissions Verify Karein (default.json)

Tauri v2 mein security bohat sakht hoti hai. Agar plugin ko permission na mile toh button click karne par error aata hai.
Apni file src-tauri/capabilities/default.json ko khol kar check karein ke "permissions" array mein "updater:default" aur "process:default" zaroor likhe hon:
json
{
  "$schema": "../gen/schemas/desktop-schema.json",
  "identifier": "default",
  "description": "Capability for the main window",
  "windows": ["main"],
  "permissions": [
    "core:default",
    "opener:default",
    "updater:default",
    "process:default"
  ]
}
Use code with caution.
(Agar yeh dono lines list mein na hon toh khud add karke file save kar lein).

4. React Frontend Code (Home.jsx ya Settings Page)

Ab apne React component (maslan Home.jsx) mein update check karne ka button aur logic lagayein.
jsx
import React, { useState } from 'react';
import { check } from '@tauri-apps/plugin-updater';
import { relaunch } from '@tauri-apps/plugin-process';

export default function UpdateButton() {
  const [checking, setChecking] = useState(false);

  const handleCheckForUpdates = async () => {
    try {
      setChecking(true);
      
      // 1. Server (latest.json) se check karo ke koi nayi update hai ya nahi
      const update = await check();

      if (update) {
        // 2. Agar nayi update mil jaye toh user se confirmation lo
        const confirmed = window.confirm(
          `New software update available (${update.version})! Do you want to download and install it now?`
        );

        if (confirmed) {
          // 3. Update download aur install karo, phir app ko restart kar do
          await update.downloadAndInstall();
          await relaunch();
        }
      } else {
        alert('You are already using the latest version.');
      }
    } catch (err) {
      // Tauri v2 mein error aksar plain string hota hai, isliye dono check zaroori hain
      const errorMsg = typeof err === 'string' ? err : (err?.message || JSON.stringify(err));
      alert('Update check failed: ' + errorMsg);
    } finally {
      setChecking(false);
    }
  };

  return (
    <button onClick={handleCheckForUpdates} disabled={checking}>
      {checking ? 'Checking for Updates...' : 'Check for Software Updates'}
    </button>
  );
}
Use code with caution.

⚠️ Lecture 1 Ke Common Errors & Unke Hal (Yaad Rakhne Ke Liye)


Error Message	Asli Wajah	Hal (Solution)
Update check failed: undefined	Tauri v2 err.message ke bajaye seedha error string return karta hai.	catch (err) mein typeof err === 'string' ? err : err?.message use karein.
PluginInitialization("updater", "missing field pubkey")	Plugin install ho gaya hai lekin tauri.conf.json mein abhi pubkey nahi dali gayi.	Lecture 2 mein hum pubkey aur endpoints lagayenge, phir yeh error khatam ho jayega.
Rendered more hooks than during the previous render	React mein useState ya useEffect ko kisi if (...) return ke neeche likhna.	Saare useState aur useEffect hamesha component ke bilkul top par likhein.

Lecture 1 Mukammal! Aap isay copy karke apne notes mein save kar lein.
Jab aap Lecture 1 save kar lein, toh bata dein taake hum Lecture 2 (Security Keys & tauri.conf.json Configuration) shuru karein!
===================

📚 Lecture 2: Security Keys & tauri.conf.json Configuration

Is lecture mein hum dekhenge ke Tauri updater ko secure banane ke liye Digital Signing Keys kaise generate ki jati hain, unka maqsad kya hota hai, aur src-tauri/tauri.conf.json ko kaise configure kiya jata hai.

1. Digital Signing Keys Kyun Zaroori Hain?

Sochiye agar koi hacker aapke update server par apni virus wali .exe file rakh de, toh college ke saare PCs mein virus chala jayega! Is se bachne ke liye Tauri Public + Private Keypair use karta hai:
• Private Key (my-app.key): Yeh sirf aapke paas (ya GitHub Secrets mein) hoti hai. Jab naya build banta hai, toh is key se file par digital signature (.sig) lagta hai.
• Public Key (my-app.key.pub): Yeh aapki app (tauri.conf.json) ke andar save hoti hai. Jab user update download karta hai, toh app check karti hai ke signature aapki hi Private Key se bana hai ya nahi—agar match na ho toh update reject ho jati hai!

2. Keys Generate Karne Ki Command

Apne terminal mein yeh command chalayein (aap kisi bhi folder mein chala sakte hain):
bash
npm run tauri signer generate -- -w ~/.tauri/my-app.key
Use code with caution.
(Note: my-app ki jagah aap apne project ka naam likh sakte hain, jaise piass.key).
Terminal Prompt:
• Terminal aap se Password maangega (Please enter a password to protect the secret key). Koi bhi password likh kar Enter dabayein aur dobara wahi password likh kar confirm karein.
• 2 Files Banengi:
	1. Private Key: ~/.tauri/my-app.key (Isay kisi ko nahi dikhana, sirf GitHub Secrets mein dalna hai).
	2. Public Key: ~/.tauri/my-app.key.pub (Isay tauri.conf.json mein dalna hai).

3. Clean Public Key Copy Karne Ka Tareeqa (Sabse Ahem Tip!)

Aksar normal cat command se copy karte waqt line-break (\n) ya space aa jata hai jis se build fail ho jati hai. Isliye hamesha yeh command chala kar single-line clean key print karein:
bash
cat ~/.tauri/my-app.key.pub | tr -d '\n' && echo ""
Use code with caution.
(Jo text print ho—jo dW50cnVzdGVk... se shuru hota hai—usay poora copy kar lein).

4. src-tauri/tauri.conf.json Setup

Apni src-tauri/tauri.conf.json file kholein aur usmein 2 jagah settings add karein:
1. "bundle" ke andar "createUpdaterArtifacts": true add karein (taake build ke waqt .sig signature file bane).
2. "plugins" ke andar "updater" object banayein jismein "pubkey" aur "endpoints" hon:
json
{
  "$schema": "https://tauri.app",
  "productName": "Your App Name",
  "version": "0.1.0",
  "identifier": "com.yourcompany.appname",
  "bundle": {
    "active": true,
    "targets": "all",
    "createUpdaterArtifacts": true,
    "icon": [
      "icons/32x32.png",
      "icons/128x128.png",
      "icons/128x128@2x.png",
      "icons/icon.icns",
      "icons/icon.ico"
    ]
  },
  "plugins": {
    "updater": {
      "pubkey": "YAHAN_APNI_CLEAN_PUBLIC_KEY_PASTE_KAREIN",
      "endpoints": [
        "https://AAPKA_PROJECT_ID.supabase.co/storage/v1/object/public/updates/latest.json"
      ]
    }
  }
}
Use code with caution.
(Note: "endpoints" mein hamesha poora latest.json file ka URL aata hai, sirf website ka homepage URL nahi).

⚠️ Lecture 2 Ke Common Errors & Unke Hal


Error Message	Asli Wajah	Hal (Solution)
failed to decode base64 key: Invalid padding	Public ya Private key copy karte waqt aakhir se character cut gaya ya newline (\n) aa gaya.	cat ~/.tauri/my-app.key.pub | tr -d '\n' chala kar dubara clean key copy-paste karein.
Could not fetch a valid release JSON from the remote	"endpoints" mein ghalat URL dala gaya hai (jaise sirf https://supabase.co jo HTML page kholta hai) ya tauri.conf.json edit karne ke baad app restart nahi ki.	Poora .../updates/latest.json URL dalein aur Ctrl + C se app band karke dubara start karein.
A public key has been found, but no private key	Local machine par npm run tauri build chalate waqt terminal ko Private Key nahi mili.	Build se pehle export TAURI_SIGNING_PRIVATE_KEY=$(cat ~/.tauri/my-app.key) aur password export karein.

Lecture 2 Mukammal! Isay copy karke apne notes mein save kar lein.
Jab aap Lecture 2 save kar lein, toh bata dein taake hum Lecture 3 (Versioning System & App Branding — Icon + Title) shuru karein!
====================

📚 Lecture 3: Versioning System & App Branding (Icon + Title)

Is lecture mein hum seekhenge ke Tauri ka Versioning System kaise kaam karta hai (taake updates kabhi miss na hon), aur default Tauri icon/naam ko hatakar apna Custom Logo aur Software Title kaise lagaya jata hai.

1. Versioning System Kaise Kaam Karta Hai?

Tauri ka auto-updater Semantic Versioning (MAJOR.MINOR.PATCH jaise 0.1.0 → 0.1.1) par chalta hai. Jab user "Check for Updates" dabata hai, toh app apna local version server ki latest.json ke version se compare karti hai:
• Agar Server Version > Local Version (maslan 0.1.1 > 0.1.0) → Update download aur install hogi!
• Agar Server Version == Local Version (maslan 0.1.1 == 0.1.1) → App kahegi "You are already using the latest version".

Jab Bhi Nayi Update Deni Ho, In 3 Files Mein Version Lazmi Badhayein:

1. src-tauri/tauri.conf.json (Yeh sabse zaroori hai):json
"version": "0.1.1",
Use code with caution.
2. package.json (Project ke root folder mein):json
"version": "0.1.1",
Use code with caution.
3. src-tauri/Cargo.toml (src-tauri folder ke andar):toml
version = "0.1.1"
Use code with caution.
Version Number Kab Kya Badhana Hai?
• Choti bug fix ya text change (PATCH): 0.1.0 → 0.1.1
• Naya feature ya page add kiya (MINOR): 0.1.1 → 0.2.0
• Poora naya version (MAJOR): 0.2.0 → 1.0.0

2. Custom Logo & App Icon Lagane Ka Tareeqa

Default Tauri icon ki jagah apne client/college ka logo lagane ke liye Tauri ke paas ek built-in CLI tool hota hai (npm run tauri icon).

Step 1: Logo Ko Square PNG Banayein Aur Icons Generate Karein

Tauri icon generator ko square (1024x1024) .png image chahiye hoti hai. Apne project folder mein terminal khol kar yeh command chalayein (bas public/logo.jpeg ki jagah apni image ka path likhein):
bash
python3 -c '
from PIL import Image
img = Image.open("public/piass-logo.jpeg").convert("RGBA")
img = img.resize((1024, 1024))
img.save("app-icon.png")
' && npm run tauri icon app-icon.png
Use code with caution.
(Note: Agar Python mein PIL library na ho toh pehle pip install pillow chala lein).
Is Command Se Kya Hoga?
Yeh command khud hi src-tauri/icons/ folder ke andar Windows (icon.ico), Linux (32x32.png, 128x128.png), aur Mac (icon.icns) ke saare icons aapke logo se replace kar degi!

3. App Ka Naam Aur Window Title Set Karein

Taskbar aur window ke upar tauri-app ki jagah apne software ka asal naam dikhane ke liye src-tauri/tauri.conf.json mein yeh 3 cheezein update karein:
json
{
  "productName": "PIASS Campus ERP",
  "version": "0.1.1",
  "identifier": "com.piass.erp",
  "app": {
    "windows": [
      {
        "title": "PIASS Campus ERP",
        "width": 1200,
        "height": 800
      }
    ]
  }
}
Use code with caution.
(Note: identifier unique hona chahiye jaise com.companyname.appname, aur future updates mein isay kabhi change nahi karna warna Windows usay alag software samajh lega).

⚠️ Lecture 3 Ke Common Points & Tips


Situation / Masla	Wajah Aur Hal
Push karne ke baad bhi users ko update nahi dikh rahi	Aapne code push karte waqt tauri.conf.json mein version number (0.1.0 → 0.1.1) nahi badhaya.
Fedora Linux dev mode mein taskbar par "W" icon dikhna	Linux Wayland par unsigned tauri dev binary ko generic "W" icon milta hai; Windows PCs par icon.ico ke zariye aapka apna logo hi dikhega.
identifier change kar dena	Har update mein identifier (maslan com.piass.erp) bilkul same rakhein, warna purana software overwrite hone ke bajaye 2 apps install ho jayengi.

Lecture 3 Mukammal! Isay copy karke apne notes mein save kar lein.
Jab aap Lecture 3 save kar lein, toh bata dein taake hum Lecture 4 (Option 1: Supabase Storage Setup — Free & Fast Method) shuru karein!
====================

📚 Lecture 4: Option 1 — Supabase Storage Setup (Free & Fast Method)

Is lecture mein hum dekhenge ke aap apne Supabase account ko update server ke taur par kaise istemal kar sakte hain—taake aapka source code GitHub par Private rahe, aur users ke PCs bina kisi login token ke updates download kar sakein.

1. Supabase Storage Kyun Best Hai? (Jab App Size 50 MB Se Kam Ho)

• Windows .exe Installer Size: Tauri ka Windows installer (setup.exe) bohat halka (takreeban 4 MB se 12 MB) hota hai kyunke Windows mein WebView2 pehle se mojood hota hai.
• Supabase Free Tier: Free plan par 1 GB storage aur 50 MB per-file upload limit milti hai. Kyunke har nayi update purani .exe file ko overwrite (replace) karti hai, isliye total storage hamesha 10–15 MB ke andar rehti hai aur yeh 100% lifetime free chalta hai.
• Privacy: Aapki GitHub repository Private rehti hai, koi aapka code nahi dekh sakta.

2. Supabase Mein Public Bucket Banane Ka Step-by-Step Tareeqa

1. Apne Supabase Dashboard mein login karein aur apna project open karein.
2. Left side menu mein Storage icon par click karein.
3. "New Bucket" par click karein:
	• Name of bucket: updates likhein (small letters mein).
	• Public bucket: Is toggle button ko ON (Green) zaroor karein (yeh bohat zaroori hai taake users bina password ke latest.json aur .exe download kar sakein).
	• Restrict file upload size: Is toggle ko OFF rehne dein.
4. Save / Create bucket par click kar dein.

3. Supabase Se Zaroori Keys Aur URLs Nikalna

Humein 2 cheezein chahiye hoti hain—ek frontend/Tauri config ke liye aur ek GitHub Actions ke liye:
1. Project URL (SUPABASE_URL):
	• Yeh aapki .env file mein pehle se hota hai, ya Project Settings → Data API / API Keys mein milta hai:
https://AAPKA_PROJECT_ID.supabase.co
	• Is se aapke update manifest (latest.json) ka public link banta hai:
https://AAPKA_PROJECT_ID.supabase.co/storage/v1/object/public/updates/latest.json
2. Secret Key (SUPABASE_SERVICE_KEY):
	• Project Settings (Gear Icon) → API Keys par jayein.
	• Wahan "Secret keys" section mein sb_secret_... (ya Legacy service_role key) ko copy karein.
	• Security Warning: Yeh key sirf GitHub Secrets mein dalni hai taake sirf GitHub Actions hi is bucket mein files upload ya overwrite kar sake. Isay kabhi React .env file mein nahi dalna!

4. src-tauri/tauri.conf.json Mein Endpoint Link Lagana

Apni src-tauri/tauri.conf.json file ke "plugins" -> "updater" -> "endpoints" mein apna exact Supabase public file URL paste karein:
json
  "plugins": {
    "updater": {
      "pubkey": "AAPKI_CLEAN_PUBLIC_KEY",
      "endpoints": [
        "https://AAPKA_PROJECT_ID.supabase.co/storage/v1/object/public/updates/latest.json"
      ]
    }
  }
Use code with caution.
(Note: Terminal se direct .env se sahi URL set karne ke liye aap yeh shortcut command bhi chala sakte hain):
bash
python3 -c '
import json
url = [l.split("=",1)[1].strip() for l in open(".env") if l.startswith("VITE_SUPABASE_URL=")][0]
p = "src-tauri/tauri.conf.json"
c = json.load(open(p))
c["plugins"]["updater"]["endpoints"] = [f"{url}/storage/v1/object/public/updates/latest.json"]
json.dump(c, open(p, "w"), indent=2)
print("SAVED:", c["plugins"]["updater"]["endpoints"][0])
'
Use code with caution.

⚠️ Lecture 4 Ke Common Errors & Unke Hal


Error / Issue	Asli Wajah	Hal (Solution)
400 / 404 Unauthorized ya JSON fetch error	Bucket create karte waqt "Public bucket" ko ON nahi kiya gaya tha.	Storage → updates bucket ke aage 3 dots par click karke Edit bucket → Public bucket ON karein.
413 Payload Too Large (Upload fail)	File ka size 50 MB se zyada hai (maslan Linux .AppImage 84 MB ka hota hai).	Windows .exe hamesha ~10 MB ka hota hai isliye Supabase par aasani se upload hota hai; 50 MB+ files ke liye Lecture 6 (GitHub Releases) use karein.
GitHub upload mein 403 Forbidden	GitHub Secrets mein sb_secret_... ke bajaye sb_publishable_... key dal di gayi.	GitHub Secrets mein SUPABASE_SERVICE_KEY ko update karke sb_secret_... key paste karein.

Lecture 4 Mukammal! Isay copy karke apne notes mein save kar lein.
Jab aap Lecture 4 save kar lein, toh bata dein taake hum Lecture 5 (GitHub Actions Automation — .github/workflows/release.yml) shuru karein!
=================

📚 Lecture 5: GitHub Actions Automation (.github/workflows/release.yml)

Is lecture mein hum seekhenge ke aap apne Fedora (Linux) laptop se code push karke Microsoft ke cloud Windows server se kaise .exe installer banwa sakte hain—aur kaise woh installer khud ba khud sign ho kar Supabase par upload ho jata hai.

1. GitHub Actions Kyun Zaroori Hai?

• Linux (Fedora) par directly Windows ka .exe installer build nahi hota.
• Jab aap code GitHub par git push karte hain, toh GitHub Actions free mein aik cloud Windows virtual machine (windows-latest) start karta hai, aapka React + Rust code compile karta hai, aapki Private Key se sign karta hai, latest.json banata hai, aur Supabase bucket mein purani files ko overwrite kar deta hai.
• Ek baar git push complete hone ke baad agar aap apna browser ya laptop band bhi kar dein, toh cloud par yeh process nahi rukta.

2. GitHub Repository Secrets Add Karna (1-Time Setup)

Apni GitHub repository open karein → Settings tab → Left menu mein Secrets and variables → Actions → "New repository secret" par click karke yeh 4 Secrets add karein:
1. TAURI_SIGNING_PRIVATE_KEY
	• Terminal mein cat ~/.tauri/my-app.key | tr -d '\n' && echo "" chala kar jo single-line text aaye woh paste karein.
2. TAURI_SIGNING_PRIVATE_KEY_PASSWORD
	• Jo password aapne key banate waqt rakha tha woh likhein.
3. SUPABASE_URL
	• Apna Supabase Project URL dalein (maslan https://supabase.co).
4. SUPABASE_SERVICE_KEY
	• Supabase Dashboard → Project Settings → API Keys se sb_secret_... (Service Role Secret Key) paste karein.

3. .github/workflows/release.yml File Banana (Sabse Ahem Rule!)

Sakht Rule: .github/workflows/ folder hamesha aapki GitHub repository ke bilkul root (top-level) folder mein hona chahiye (jahan .git mojood hota hai), kisi subfolder (tauri-app/) ke andar nahi—warna GitHub usay ignore kar deta hai.
Apne repository ke root folder mein terminal khol kar yeh command chalayein (agar aapka Tauri project tauri-app/ subfolder mein hai toh working-directory: tauri-app rakhein, warna woh 3 lines hata dein):
bash
cd "$(git rev-parse --show-toplevel)"
mkdir -p .github/workflows
cat << 'EOF' > .github/workflows/release.yml
name: Build & Deploy Windows Update to Supabase

on:
  push:
    branches:
      - main

defaults:
  run:
    working-directory: tauri-app

jobs:
  build-windows:
    runs-on: windows-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 20

      - name: Install Rust stable
        uses: dtolnay/rust-toolchain@stable

      - name: Install frontend dependencies
        run: npm install

      - name: Build Signed Windows Installer
        env:
          TAURI_SIGNING_PRIVATE_KEY: ${{ secrets.TAURI_SIGNING_PRIVATE_KEY }}
          TAURI_SIGNING_PRIVATE_KEY_PASSWORD: ${{ secrets.TAURI_SIGNING_PRIVATE_KEY_PASSWORD }}
        run: npm run tauri build

      - name: Generate Valid latest.json & Upload to Supabase
        shell: pwsh
        env:
          SUPABASE_URL: ${{ secrets.SUPABASE_URL }}
          SUPABASE_KEY: ${{ secrets.SUPABASE_SERVICE_KEY }}
        run: |
          $version = (Get-Content src-tauri/tauri.conf.json | ConvertFrom-Json).version
          $nsisDir = "src-tauri/target/release/bundle/nsis"
          $exeFile = Get-ChildItem -Path $nsisDir -Filter "*-setup.exe" | Select-Object -First 1
          $sigFile = Get-ChildItem -Path $nsisDir -Filter "*-setup.exe.sig" | Select-Object -First 1

          $signature = (Get-Content $sigFile.FullName -Raw).Trim()
          $pubDate = (Get-Date).ToUniversalTime().ToString("yyyy-MM-ddTHH:mm:ssZ")
          $exeUrl = "$env:SUPABASE_URL/storage/v1/object/public/updates/app-setup.exe"

          $latestJson = @{
            version = $version
            notes = "Software Update v$version"
            pub_date = $pubDate
            platforms = @{
              "windows-x86_64" = @{
                signature = $signature
                url = $exeUrl
              }
            }
          } | ConvertTo-Json -Depth 5

          $latestJson | Out-File -FilePath "latest.json" -Encoding utf8

          # Upload & Overwrite .exe
          Invoke-RestMethod -Uri "$env:SUPABASE_URL/storage/v1/object/updates/app-setup.exe" `
            -Method Post `
            -Headers @{ "Authorization" = "Bearer $env:SUPABASE_KEY"; "x-upsert" = "true"; "Content-Type" = "application/octet-stream" } `
            -InFile $exeFile.FullName

          # Upload & Overwrite latest.json
          Invoke-RestMethod -Uri "$env:SUPABASE_URL/storage/v1/object/updates/latest.json" `
            -Method Post `
            -Headers @{ "Authorization" = "Bearer $env:SUPABASE_KEY"; "x-upsert" = "true"; "Content-Type" = "application/json" } `
            -InFile "latest.json"
EOF
Use code with caution.

⚠️ Lecture 5 Ke Common Errors & Unke Hal


Error / Issue	Asli Wajah	Hal (Solution)
GitHub Actions tab mein kuch nahi dikh raha ("Get started" likha hai)	.github/workflows/release.yml file subfolder (tauri-app/) mein ban gayi thi, root mein nahi.	File ko repository ke bilkul top-level root folder mein move karke push karein.
failed to decode base64 secret key: Invalid padding	TAURI_SIGNING_PRIVATE_KEY secret mein copy-paste ke dauran line-break ya character miss ho gaya.	cat ~/.tauri/my-app.key | tr -d '\n' chala kar GitHub Secret update karein aur "Re-run all jobs" dabayein.
Could not fetch a valid release JSON from the remote	Bash mein multiline .sig string ko direct echo karne se JSON syntax toot gaya.	ConvertTo-Json (PowerShell) ya jq -n (Linux) use karein taake line-breaks automatically \n mein escape hon.

Lecture 5 Mukammal! Isay copy karke apne notes mein save kar lein.
Jab aap Lecture 5 save kar lein, toh bata dein taake hum aakhri Lecture 6 (Option 2: GitHub Releases Setup — 2 GB Unlimited Free Method + Final Summary) shuru karein!
====================

📚 Lecture 6: Option 2 — GitHub Releases Setup (2 GB Unlimited Free Method) + Complete Cheat-Sheet

Is aakhri lecture mein hum dekhenge ke agar kabhi aapke software ka size 50 MB se bada ho jaye (jaise Linux .AppImage 85 MB ka hota hai, ya Windows app mein heavy local AI models/videos shamil hon), toh GitHub Releases ko 100% free kaise use karna hai—bina apna private source code leak kiye!

1. Option 2 Ka Architecture: "Private Code Repo + Public Releases-Only Repo"

Kyunke Tauri updater private GitHub repository ki files ko download nahi kar sakta, isliye hum 2 alag repositories ka industry-standard pattern use karte hain:
1. Repo 1 (my-app-private — Private): Is mein aapka poora React + Rust source code mehfooz rehta hai (koi clone ya view nahi kar sakta).
2. Repo 2 (my-app-updates — Public): Yeh bilkul khaali repository hoti hai jismein ek line bhi code nahi hota, sirf compiled installer (.exe / .AppImage) aur latest.json upload hote hain.
• Fayda: Har file ke liye 2 GB (2000 MB) free limit aur unlimited download bandwidth milti hai!

2. GitHub Releases Setup Karne Ka Step-by-Step Tareeqa


Step 1: Khaali Public Releases Repo Banayein

• GitHub par "New repository" banayein (maslan piass-erp-updates), usay Public rakhein, aur create kar dein.

Step 2: Personal Access Token (PAT) Banayein

Taake aapki Private repo ka GitHub Action doosri Public repo mein release upload kar sake:
1. GitHub ke bilkul top-right profile icon par click karein → Settings → neeche Developer settings → Personal access tokens → Fine-grained tokens (ya Tokens classic).
2. Naya token generate karein jismein piass-erp-updates repo par Contents (Read & Write) ki permission ho, aur us token (ghp_... ya github_pat_...) ko copy kar lein.
3. Apni Private Code Repo ke Settings → Secrets and variables → Actions mein ja kar RELEASE_TOKEN naam se yeh token save kar dein.

Step 3: tauri.conf.json Mein GitHub Releases Endpoint Dalein

Apni src-tauri/tauri.conf.json ke "endpoints" mein is Public updates repo ka latest.json link dalein:
json
  "plugins": {
    "updater": {
      "pubkey": "AAPKI_CLEAN_PUBLIC_KEY",
      "endpoints": [
        "https://github.com"
      ]
    }
  }
Use code with caution.

Step 4: .github/workflows/release.yml (Official Tauri Action Ke Saath)

Is option mein aapko khud latest.json banane ki bhi zaroorat nahi—Tauri ka official action (tauri-apps/tauri-action) khud build, sign, latest.json, aur upload kar deta hai:
yaml
name: Publish Updates to Public Releases Repo

on:
  push:
    branches:
      - main

jobs:
  publish-tauri:
    runs-on: ${{ matrix.platform }}
    strategy:
      fail-fast: false
      matrix:
        platform: [windows-latest, ubuntu-latest]

    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - uses: dtolnay/rust-toolchain@stable

      - name: Install Linux Dependencies
        if: matrix.platform == 'ubuntu-latest'
        run: |
          sudo apt-get update
          sudo apt-get install -y libwebkit2gtk-4.1-dev build-essential curl wget file libxdo-dev libssl-dev libayatana-appindicator3-dev librsvg2-dev

      - name: Install frontend dependencies
        working-directory: tauri-app
        run: npm install

      - name: Build & Upload Release
        uses: tauri-apps/tauri-action@v0
        env:
          GITHUB_TOKEN: ${{ secrets.RELEASE_TOKEN }}
          TAURI_SIGNING_PRIVATE_KEY: ${{ secrets.TAURI_SIGNING_PRIVATE_KEY }}
          TAURI_SIGNING_PRIVATE_KEY_PASSWORD: ${{ secrets.TAURI_SIGNING_PRIVATE_KEY_PASSWORD }}
        with:
          projectPath: tauri-app
          owner: AAPKA_GITHUB_USERNAME
          repo: piass-erp-updates
          tagName: app-v__VERSION__
          releaseName: "PIASS Campus ERP v__VERSION__"
          releaseBody: "See the assets to download this version and install."
          releaseDraft: false
          prerelease: false
          args: ${{ matrix.platform == 'ubuntu-latest' && '--bundles appimage' || '' }}
Use code with caution.

3. Option 1 (Supabase) vs Option 2 (GitHub Releases) — Kab Kya Use Karein?


Feature	Option 1: Supabase Storage (Jo Abhi Laga Hai)	Option 2: GitHub Public Releases Repo
Max File Size (Free)	50 MB (Windows .exe ~10 MB ke liye best)	2 GB (2000 MB) (Windows + Linux dono ke liye best)
Setup Complexity	Bohat aasan (Sirf 1 bucket + latest.json)	Thora zyada (2 repos + Personal Access Token)
Best Use Case	Jab software sirf Windows ke liye ho aur 50 MB se chota ho	Jab Windows + Linux (.AppImage) dono dene hon ya app 50 MB+ ho


🏆 Aapka Daily Update Routine (Master Cheat-Sheet)

Jab bhi aap apne client/college ke software mein koi naya feature ya fix bhejna chahein, bas yeh 3 kaam karein:
1. Code Edit & Test: Apne Fedora laptop par changes karein aur npm run tauri dev se test karein.
2. Version Number Badhayein (3 Files Mein):
	• src-tauri/tauri.conf.json → "version": "0.1.2"
	• package.json → "version": "0.1.2"
	• src-tauri/Cargo.toml → version = "0.1.2"
3. GitHub Par Push Karein:bash
git add .
git commit -m "Release v0.1.2"
git push
Use code with caution.
(Push ke baad laptop/internet band bhi kar dein toh masla nahi—cloud par build ban kar khud deploy ho jayegi aur client ke PC par "Check for Software Updates" dabate hi install ho jayegi!)
Mubarak ho! Aapka React + Tauri v2 Auto-Updater ka mukammal 6-Lecture course complete ho gaya hai. Aap in sab lectures ko ek .md ya Google Doc file mein save karke hamesha ke liye apna reference manual bana sakte hain.
Kya aap chahte hain ke main is poore 6-lecture course ki ek downloadable .md (Markdown) notes file bana kar de doon taake aap usay ek click mein apne laptop par save kar sakein?
====================
