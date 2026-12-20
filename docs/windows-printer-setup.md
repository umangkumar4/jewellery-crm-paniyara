# Windows pe tag printer setup (black mark roll)

Ye guide client ke Windows PC pe **TSC TTP-244 Pro** printer aur **black mark rat-tail roll** set karne ke liye hai. Har step order mein karo, aur aakhri checklist poori hone ke baad hi client ko do.

App ka code is roll ke liye taiyaar hai, **code change nahi karna**. Sirf PC pe software aur app ki Printer Settings set karni hain.

---

## 0. Shuru karne se pehle

### Roll sahi hai ya nahi (kharidte waqt hi check karo)

| Cheez | Kya chahiye |
|---|---|
| Size | **100 × 15 mm** rat-tail jewellery tag |
| Layout | **30 + 30 mm face + 40 mm tail** (fold 30 mm pe). App isi ke hisaab se bana hai. |
| Black mark | Backing paper ke **peeche**. Poori chaudai mein ho to sabse achha. |
| Mark ki height | Vendor se poochho (aam taur pe **3 mm**). Ye number Step 4 mein chahiye. |
| Mark kahan se shuru | Tag ke **shuru ke saath** |
| Material | Synthetic (PP ya polyester) |
| Ribbon | **110 mm wax-resin**. Ink side printer ke hisaab se (TTP-244 Pro mein aam taur pe ink-outside). |

> Agar roll **65 + 35 mm** wala aaya (jaise testing wala gap roll tha), to bhi chalega. Step 4 mein **Shift X = 2.5** daalna, taaki fold sahi jagah aaye.

### App ka naya code live hona chahiye

Logo, base64 printing aur "No sensor" option jaise changes jab tak **commit aur deploy** nahi hote, client ke PC pe purana code chalega. Windows test **deployed app** pe karo, local Mac wale pe nahi.

### Saath mein rakho

- Printer, USB cable, black mark roll, ribbon
- Barcode scanner (ya phone ka scanner app)
- Ruler
- Internet (software download ke liye)

---

## 1. TSC printer driver install karo

1. **tscprinters.com** pe jao, Support → Downloads, aur model **TTP-244 Pro** chuno.
2. **Windows Driver** download karke install karo. Installer printer ka naam poochhe to **TTP-244 Pro** chuno.
3. Printer ko USB se jodo aur on karo.
4. Windows Settings → Bluetooth & devices → **Printers & scanners** mein printer dikhna chahiye.
5. **Printer ka naam likh lo**, bilkul waisa jaisa list mein dikhe (jaise `TSC TTP-244 Pro`). Ye naam Step 4 mein chahiye.

Isi download page se **TSC Diagnostic Tool** bhi download kar lo. Step 3 mein lagega.

---

## 2. QZ Tray install karo

1. **qz.io/download** se **Windows** wala installer download karke install karo.
2. Install hone ke baad taskbar ke kone mein (ghadi ke paas) QZ Tray ka icon dikhna chahiye.
3. QZ Tray icon pe right-click karo aur **Automatically start** on karo, taaki PC restart hone ke baad apne aap chale.

---

## 3. Black mark calibrate karo

Naya roll lagane ke baad ye **har baar ek baar** karna hai.

1. Roll lagao: label side **upar**, dono side guides roll se halka sa chipke hue.
2. Ribbon lagao. Chamakdaar side upar, ink side neeche tag ki taraf, aur take-up core pe chipka ho.
3. Print head ko **click** hone tak band karo. Batti **hari** honi chahiye.
4. **TSC Diagnostic Tool** kholo. Interface **USB** chuno.
5. **Printer Configuration** mein ye bharo:
   - Media sensor: **Black mark**
   - Paper width: **100 mm**, Paper height: **15 mm**
   - Black mark: **3 mm** (ya vendor ka bataya size), Offset: **0**

   Phir **Set** dabao.
6. **Printer Function** mein jao → **Calibrate Sensor** → **Black mark** chuno → Calibrate.
7. Printer kuch tags khiskaayega aur ruk jaayega.
8. Printer ka **FEED button** 4–5 baar dabao. **Har baar exact ek tag** aana chahiye, aur har tag same jagah pe rukna chahiye.

Agar bahut saare tags nikle aur batti **laal** ho jaaye, to "Agar kuch galat ho" section dekho.

---

## 4. App mein Printer Settings

1. Chrome mein app kholo, login karo, aur **Tagging** page pe jao.
2. **Printer settings** button dabao aur ye bharo:

| Setting | Value |
|---|---|
| Printer name | Step 1 mein jo naam likha (jaise `TSC TTP-244 Pro`) |
| Label roll type | **Black mark** (No sensor **mat** chunna, wo sirf testing jugaad tha) |
| Mark or gap size (mm) | **3** (ya vendor ka bataya) |
| Shift across the label | **0** (65 + 35 roll ho to **2.5**) |
| Shift along the roll | **0** |
| Darkness | **10** |
| Speed | **3** |
| Turn the print upside down | Off |

3. **Save** dabao. Ye settings **isi PC ke isi browser** mein save hoti hain. Doosre PC ya browser pe dobara bharni padengi.

---

## 5. Pehla print

1. Kisi tag pe **Print** dabao.
2. QZ Tray ka popup aayega ("Allow ... to print?"). **Remember this decision** pe tick karke **Allow** dabao. Ye ek hi baar poochhega.
   - Popup hamesha ke liye band karna ho to "Optional: Allow popup band karna" section dekho.
3. Tag pe ye dikhna chahiye:
   - **Face 1:** naam (barcode ke upar beech mein), **titli logo** (left mein), barcode, aur code number
   - **Face 2:** Gross Wt, Stone Wt, Net Wt, aur set ho to Stone Amt

### Kuch theek karna ho to

| Problem | Kya badlo |
|---|---|
| Print upar ya neeche khiska | **Shift along the roll**, 0.5 mm ke steps mein |
| Print left ya right khiska, ya fold pe akshar kat rahe hain | **Shift across the label**, 0.5 mm ke steps mein |
| Print halka hai | **Darkness** 12–14 |
| Print bahut gehra ya phaila hua hai | Darkness 8, ya **Speed** 2 |
| Print ulta (tail pehle nikalti hai) | **Turn the print upside down** on karo |
| Logo **kaala dabba aur us mein safed titli** jaisa aaya | Developer ko batao. Code mein ek line ka change hai. |

---

## 6. Final test (client ko dene se pehle zaroori)

- [ ] FEED button: har baar ek tag, same jagah ruka
- [ ] **20–30 tags lagataar** print kiye. Pehle aur aakhri tag ka alignment same hai.
- [ ] Har barcode scanner se scan hua, aur number tag pe chhape number se milta hai
- [ ] Logo saaf dikh raha hai, barcode se chipka nahi hai
- [ ] Tag beech se modne pe koi akshar fold pe nahi kata
- [ ] Lamba product naam (15+ akshar) wala tag bhi theek chhapa
- [ ] Stone amount wala tag bhi theek chhapa
- [ ] PC **restart** karke dobara print kiya. QZ Tray apne aap chalu hua aur print hua.

---

## Agar kuch galat ho

| App ya printer kya dikha raha hai | Matlab aur fix |
|---|---|
| "Can't reach QZ Tray..." | QZ Tray chal nahi raha. Start menu se QZ Tray kholo. |
| "QZ Tray blocked this site..." | Kisi ne popup pe Block daba diya tha. QZ Tray icon → **Site Manager** mein jao, site ko Blocked list se hatao, phir dobara print karke Allow dabao. |
| "Printer ... isn't installed on this PC..." | Printer settings mein naam galat hai. Windows ki printer list se exact naam copy karo. |
| "The label couldn't be sent to the printer." | Printer off hai, USB nikli hui hai, ya printer error mein hai (laal batti). |
| Bahut saare tags nikle, batti laal | Printer ko black mark nahi mila. Check karo ki mark roll ke **peeche** hai aur sensor ke neeche se guzar raha hai, phir Step 3 dobara karo. |
| Batti laal, tag bilkul nahi khiska | Ribbon khatam, ribbon galat laga hai, ya print head khula hai |
| Tag pe `SIZE 100 mm...` jaisa text chhap raha hai | Commands printer tak raw nahi pahunch rahe. Developer ko batao (Mac pe yahi hua tha, Windows pe nahi hona chahiye). |
| Barcode scan nahi ho raha | Darkness thoda badhao. Phir bhi na ho to developer ko batao (logo aur barcode ke beech ki jagah). |

---

## Optional: "Allow" popup hamesha ke liye band karna

Isse har naye browser ya PC pe Allow nahi dabana padega. Ye ek baar ka kaam hai.

1. Ek certificate aur private key banao (kisi bhi PC pe jahan `openssl` ho):
   ```bash
   openssl req -x509 -newkey rsa:2048 -nodes -days 3650 \
     -keyout qz-private-key.pem -out qz-certificate.pem -subj "/CN=Jewellery CRM"
   ```
2. Server (Vercel) ke environment variables mein daalo:
   - `QZ_CERTIFICATE` = `qz-certificate.pem` ka poora content
   - `QZ_PRIVATE_KEY` = `qz-private-key.pem` ka poora content

   Phir app ko dobara deploy karo. **Private key kabhi git mein commit mat karna.**
3. Client ke PC pe `qz-certificate.pem` ko **override.crt** naam se QZ Tray ke install folder mein rakho (aam taur pe `C:\Program Files\QZ Tray\`). Phir QZ Tray restart karo.
4. Ab print karne pe popup nahi aana chahiye.

---

## Yaad rakhne ki baatein

- **Naya roll lagane pe:** Step 3 (calibrate) dobara karo. Settings wahi rahengi.
- **Doosra PC ya browser:** Step 1, 2 aur 4 dobara karne honge.
- **"No sensor (fixed feed)"** sirf emergency ke liye hai. Usme lagataar print karne pe tags khisakte hain.
- Logo badalna ho: `public/logo.png` badlo, phir `python3 scripts/generate-tag-logo.py` chalao, phir commit aur deploy karo.
