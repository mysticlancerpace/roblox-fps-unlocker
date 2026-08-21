<div align="center">

<img src="assets/banner.svg" alt="Roblox FPS unlocker: Roblox 60 FPS पर रुक जाता है, जबकि 240 Hz monitor हर सेकंड 240 frames दिखा सकता है" width="100%">

<h1>FPS Unlocker for Roblox — Windows के लिए फ्री Roblox FPS Unlocker और Lag Fix</h1>

<p><b>FPS Unlocker for Roblox</b> Windows 10 और 11 के लिए एक फ्री, open-source <b>Roblox FPS unlocker</b> है, जो एक क्लिक में <b>Roblox frame cap</b> को आपके monitor के refresh rate पर सेट कर देता है, Roblox update के बाद भी उसे बनाए रखता है और भीड़ वाले servers में lag ठीक करता है।<br>
120, 144, 165 या <b>Roblox 240 FPS</b>, उसी settings file में लिखा जाता है जिसे in-game menu इस्तेमाल करता है। कुछ भी inject नहीं किया जाता।</p>

<p>
<a href="https://github.com/mysticlancerpace/roblox-fps-unlocker/releases/latest"><img alt="नया release" src="https://img.shields.io/github/v/release/mysticlancerpace/roblox-fps-unlocker?style=flat-square&labelColor=12151c&color=4cb4ff"></a>
<a href="https://github.com/mysticlancerpace/roblox-fps-unlocker/stargazers"><img alt="GitHub पर stars" src="https://img.shields.io/github/stars/mysticlancerpace/roblox-fps-unlocker?style=flat-square&labelColor=12151c&color=4cb4ff"></a>
<a href="LICENSE"><img alt="MIT लाइसेंस" src="https://img.shields.io/badge/license-MIT-4cb4ff?style=flat-square&labelColor=12151c"></a>
<img alt="Windows 10 और 11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-4cb4ff?style=flat-square&labelColor=12151c">
<a href="https://github.com/DISCORD_INVITE"><img alt="Discord कम्युनिटी" src="https://img.shields.io/badge/Discord-join-4cb4ff?style=flat-square&labelColor=12151c"></a>
</p>

<p>
<a href="https://github.com/mysticlancerpace/roblox-fps-unlocker/releases/latest/download/roblox-fps-unlocker.zip"><img alt="Windows के लिए FPS Unlocker for Roblox download करें (installer)" src="https://img.shields.io/badge/Download_for_Windows-installer-4cb4ff?style=for-the-badge&labelColor=04182b&logo=windows&logoColor=white"></a>
<a href="https://github.com/mysticlancerpace/roblox-fps-unlocker/releases/latest/download/roblox-fps-unlocker.zip"><img alt="Portable zip download करें" src="https://img.shields.io/badge/Portable-zip-12151c?style=for-the-badge&labelColor=12151c&color=222733"></a>
</p>

<a href="README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.ar.md">العربية</a> · <b>हिन्दी</b> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.th.md">ไทย</a>

<p>
<a href="#why-is-roblox-capped-at-60-fps">60 पर क्यों रुकता है?</a> ·
<a href="#quick-start-3-steps">जल्दी शुरू करें</a> ·
<a href="#what-it-does">फ़ीचर्स</a> ·
<a href="#in-game-setting-vs-fps-unlocker">In-game setting बनाम FPS Unlocker</a> ·
<a href="#faq">सवाल-जवाब</a> ·
<a href="https://github.com/mysticlancerpace/roblox-fps-unlocker/releases/latest">रिलीज़</a>
</p>

</div>

---

<a id="at-a-glance"></a>
## एक नज़र में

| | |
|---|---|
| **यह क्या है** | PC के लिए Roblox FPS unlocker और lag fix |
| **कीमत / लाइसेंस** | फ्री, MIT open source। कोई ads नहीं, कोई account नहीं |
| **प्लेटफ़ॉर्म** | Windows 10 (1909+) और Windows 11, x64। Roblox Player (roblox.com या Bloxstrap से); Microsoft Store वाले version में सिर्फ़ frame cap मिलता है |
| **डेटा** | कोई telemetry नहीं। इंटरनेट से सिर्फ़ update check होता है |
| **मुख्य फ़ीचर्स** | आपके monitor के हिसाब से frame cap (120 / 144 / 165 / 240 / Max), जो Roblox update के बाद भी बना रहता है, allowlist वाले fast flags से lag fix, background apps को pause करना, पहले और बाद का FPS test, backup और एक क्लिक में restore |
| **क्या बदलता है / किसे कभी नहीं छूता** | Frame cap: `%LOCALAPPDATA%\Roblox\GlobalBasicSettings_13.xml` में `FramerateCap`, यानी वही file जिसमें in-game Maximum Frame Rate option सेव होता है। Lag fix: मौजूदा version folder की `ClientAppSettings.json` में allowlist वाले flags। Roblox process को कभी नहीं खोलता, कोई DLL inject नहीं करता, memory edit नहीं करता |
| **Anti-cheat** | Hyperion को छुआ नहीं जाता। कोई भी third-party tool Roblox की तरफ़ से कोई वादा नहीं कर सकता, और यह tool कभी "ban-proof" होने का दावा नहीं करता |
| **किसका विकल्प** | `rbxfpsunlocker` (जून 2024 में archive हो चुका); in-game Maximum Frame Rate option और Bloxstrap के साथ-साथ काम करता है |
| **Version** | 1.0.0 |

<a id="why-is-roblox-capped-at-60-fps"></a>
## Roblox 60 FPS पर क्यों रुका रहता है?

Roblox में शुरू से **60 FPS का frame cap** लगा होता है। ज़्यादातर phones, laptops और office monitors एक सेकंड में 60 बार refresh होते हैं, इसलिए सालों तक 60 एक ठीक-ठाक default था। लेकिन 144, 165 या 240 Hz का gaming monitor इससे कहीं ज़्यादा frames दिखा सकता है। Cap लगा रहने पर monitor एक ही तस्वीर कई बार लगातार दिखाता है और game जितना है उससे ज़्यादा भारी लगता है।

सीधी भाषा में: **आपका PC शायद एक सेकंड में 200+ frames बना सकता है, Roblox उसे 60 पर रुकने को कहता है, और आपका monitor इंतज़ार करता रहता है।**

हाल ही में दो चीज़ें बदली हैं, और इसीलिए इंटरनेट पर ज़्यादातर "Roblox FPS unlocker" guides पुरानी हो चुकी हैं:

1. **2024:** Roblox ने PC पर अपनी in-game settings में **Maximum Frame Rate** option जोड़ा। इसमें 240 तक कुछ तय steps मिलते हैं।
2. **29 सितंबर 2025:** Roblox ने `ClientAppSettings.json` से सिर्फ़ fast flags की एक **allowlist** पढ़नी शुरू की। पुराना frame-rate flag उस list में नहीं है, इसलिए उस पर टिके tweaks अब ignore हो जाते हैं।

FPS Unlocker for Roblox इन दोनों बदलावों के साथ काम करता है, इन्हें bypass करके नहीं। यह frame cap को उसी जगह सेट करता है जहाँ in-game menu उसे सेव करता है, उसे आपके monitor से मिलाता है, हर Roblox update के बाद उसे check करता है, और lag fix के लिए सिर्फ़ वही flags इस्तेमाल करता है जिनकी Roblox अब भी इजाज़त देता है।

<a id="quick-start-3-steps"></a>
## जल्दी शुरू करें (3 steps)

| 1. Download करें | 2. Roblox बंद करें | 3. **Unlock** पर क्लिक करें |
|---|---|---|
| [Installer या portable zip](https://github.com/mysticlancerpace/roblox-fps-unlocker/releases/latest) लें। कोई account नहीं चाहिए। | Roblox बंद होते समय अपनी settings सेव करता है, इसलिए नया cap बनाए रखने के लिए उसका बंद होना ज़रूरी है। | App आपके monitor का refresh rate पढ़ता है (यहाँ 240 Hz) और cap को उसी पर सेट कर देता है। कोई game join करें और FPS देखने के लिए <kbd>Shift</kbd>+<kbd>F5</kbd> दबाएँ। |

<div align="center">
<img src="assets/gifs/unlock-roblox-fps.gif" alt="Roblox FPS unlock का demo: 120, 144 और फिर 240 FPS चुनना और Unlock 240 FPS पर क्लिक करना" width="860">
</div>

<a id="what-it-does"></a>
## यह क्या करता है

<table>
<tr>
<td width="33%" valign="top">✓ <b>एक क्लिक में FPS unlock</b><br><sub>Roblox frame cap को 120, 144, 165, 240 या Max पर सेट करता है। Default रूप से आपके monitor का refresh rate लेता है।</sub></td>
<td width="33%" valign="top">✓ <b>Roblox update के बाद भी बना रहता है</b><br><sub>Updates एक नए <code>version-…</code> folder में install होते हैं। App इसे पकड़ लेता है, वहाँ आपके lag fixes फिर से लगाता है और cap check करता है।</sub></td>
<td width="33%" valign="top">✓ <b>भीड़ वाले servers में हल्का</b><br><sub>दूर की चीज़ों में कम detail और घास कम दूरी तक, सिर्फ़ Roblox की allowlist वाले flags से।</sub></td>
</tr>
<tr>
<td valign="top">✓ <b>Texture quality</b><br><sub>Low, Auto या High। Low से 4 GB वाले graphics cards और laptops पर video memory बचती है।</sub></td>
<td valign="top">✓ <b>Shadows छोड़ें</b><br><sub>Light और shadow के updates रोक देता है। Integrated graphics पर अक्सर सबसे बड़ा फ़ायदा यही होता है।</sub></td>
<td valign="top">✓ <b>Background apps को pause करें</b><br><sub>OneDrive sync, game launchers और updaters तब तक रुके रहते हैं जब तक Roblox खुला है, फिर वापस चालू हो जाते हैं।</sub></td>
</tr>
<tr>
<td valign="top">✓ <b>पहले और बाद का FPS test</b><br><sub>30 या 60 सेकंड, Roblox के बाहर से PresentMon से frame times रिकॉर्ड: average FPS, 1% low, frame time।</sub></td>
<td valign="top">✓ <b>हर Roblox install ढूँढ लेता है</b><br><sub>Roblox Player, Bloxstrap और Microsoft Store version, ताकि बदलाव सही जगह पर हों।</sub></td>
<td valign="top">✓ <b>Backup और एक क्लिक में restore</b><br><sub>हर बदलाव से पहले सेव होता है। आपकी original settings हमेशा के लिए रखी जाती हैं और uninstall पर वापस आ सकती हैं।</sub></td>
</tr>
<tr>
<td valign="top">✓ <b>Graphics API और anti-aliasing</b><br><sub>Stutter आए तो DirectX 11 या Vulkan आज़माएँ; speed के लिए forced MSAA बंद करें।</sub></td>
<td valign="top">✓ <b>कुछ भी inject नहीं</b><br><sub>कोई DLL नहीं, कोई memory editing नहीं, Hyperion को छुआ नहीं जाता। सिर्फ़ Roblox की अपनी settings files बदलती हैं।</sub></td>
<td valign="top">✓ <b>फ्री, open source, private</b><br><sub>MIT license, कोई ads नहीं, कोई account नहीं, कोई telemetry नहीं। इंटरनेट से सिर्फ़ update check होता है।</sub></td>
</tr>
</table>

<a id="screenshots"></a>
## स्क्रीनशॉट

<div align="center">
<img src="assets/screenshots/roblox-lag-fix.png" alt="Roblox lag fix screen: texture quality, दूर की detail, घास, shadows छोड़ें, graphics API और background apps pause करें" width="860">
<table>
<tr>
<td width="50%"><img src="assets/screenshots/roblox-fps-test-before-after.png" alt="Roblox FPS test: unlock से पहले और बाद का frame time chart, average 60 से 212 FPS, 1% low 49 से 141" width="420"></td>
<td width="50%"><img src="assets/screenshots/roblox-update-keeps-fps-unlock.png" alt="Roblox installs screen: Roblox Player का version folder, Bloxstrap detect हुआ, Roblox update के बाद settings फिर से लगीं" width="420"></td>
</tr>
<tr>
<td align="center"><sub>FPS test: वही 30 सेकंड, पहले और बाद में</sub></td>
<td align="center"><sub>Roblox update हुआ, आपका 240 बना रहा</sub></td>
</tr>
</table>
</div>

<details>
<summary><b>दो और screens: backups और settings</b></summary>
<br>
<img src="assets/screenshots/roblox-settings-backup-restore.png" alt="Roblox settings का backup और restore screen, जिसमें original settings हमेशा के लिए रखी जाती हैं" width="420">
<img src="assets/screenshots/roblox-fps-unlocker-settings.png" alt="FPS Unlocker for Roblox की settings: 240 Hz monitor detect हुआ, frame cap refresh rate के हिसाब से, Windows के साथ start" width="420">
<br>
<img src="assets/gifs/roblox-update-reapply.gif" alt="Roblox update पकड़ा गया, नया version folder मिला और 240 FPS अपने-आप फिर से लगा" width="420">
<img src="assets/gifs/roblox-fps-test.gif" alt="Roblox FPS test 30 सेकंड तक frame times रिकॉर्ड करता है और पहले-बाद का नतीजा दिखाता है" width="420">
</details>

<a id="in-game-setting-vs-fps-unlocker"></a>
## In-game setting बनाम FPS Unlocker

ईमानदारी से कहें तो: **built-in Maximum Frame Rate option अच्छा है**, और अगर आपके monitor का refresh rate उसके किसी step से मेल खाता है और आपको lag fix नहीं चाहिए, तो शायद आपको इस app की ज़रूरत ही नहीं। लिखते समय दोनों में यह फ़र्क है:

| | Roblox की अपनी in-game setting | FPS Unlocker for Roblox (यह app) |
|---|---|---|
| कीमत | फ्री | फ्री, open source (MIT) |
| Frame cap के विकल्प | तय steps, 240 तक | आपके monitor के हिसाब से कोई भी value (जैसे 165 या 175), 240 तक, साथ में Max |
| Monitor का refresh rate पता है? | नहीं, step आपको चुनना होता है | हाँ, Windows से पढ़ता है |
| Roblox update के बाद | Cap बना रहता है | Cap check होता है, lag fixes नए version folder में copy होते हैं |
| Lag fix | सिर्फ़ एक Graphics Quality slider | Texture quality, दूर की चीज़ों की detail, घास, परछाइयाँ (shadows), graphics API, anti-aliasing |
| Background apps pause करना | नहीं | हाँ, जब तक Roblox खुला है |
| पहले और बाद का FPS test | FPS counter (<kbd>Shift</kbd>+<kbd>F5</kbd>) | Frame-time रिकॉर्डिंग, average, 1% low |
| Backup और restore | ज़रूरत नहीं | हर बदलाव से पहले, एक क्लिक में |
| प्लेटफ़ॉर्म | Windows, और Mac जहाँ Roblox देता है | सिर्फ़ Windows 10 और 11 |

**पुराने tools, बिना पक्षपात के:** मशहूर open-source `rbxfpsunlocker` को उसके author ने जून 2024 में archive कर दिया, जब Roblox ने in-game option जोड़ दिया। Bloxstrap और Fishstrap जैसे custom launchers (bootstrappers) में अपने fast flag editors हैं; allowlist आने के बाद वे भी सिर्फ़ allowlist वाले flags ही लगा सकते हैं। FPS Unlocker उनके साथ-साथ काम करता है: Bloxstrap मिलने पर यह fast flags Bloxstrap पर छोड़ देता है और सिर्फ़ frame cap सेट करता है। यह सब लिखते समय की जानकारी है और बदल सकती है।

<a id="myths-busted"></a>
## गलतफ़हमियाँ और सच

| आपने शायद पढ़ा होगा | असल में सच क्या है |
|---|---|
| "60 FPS से ऊपर जाने के लिए injector चाहिए।" | नहीं। Roblox की अपनी Maximum Frame Rate setting है, और cap एक सामान्य settings file में सेव होता है। |
| "`DFIntTaskSchedulerTargetFps` को ClientAppSettings.json में paste करो।" | 29 सितंबर 2025 से Roblox उन flags को ignore करता है जो उसकी allowlist में नहीं हैं, और यह flag उसमें नहीं है। |
| "ज़्यादा FPS मतलब कम ping।" | FPS बताता है कि आपका PC कितनी तेज़ी से frames बनाता है। Ping server से आपका connection है। FPS unlock करने से game smooth होता है, network तेज़ नहीं। |
| "FPS unlock करने से PC जल जाएगा।" | 240 पर आपका GPU 60 से ज़्यादा मेहनत करता है, बिल्कुल किसी भी दूसरे game की तरह। अगर laptop battery पर है, तो 60 या 120 अच्छा विकल्प है। |
| "हर FPS unlocker से ban न होने की गारंटी है।" | कोई भी tool इसका वादा नहीं कर सकता। यह tool सिर्फ़ settings files बदलता है, जो वही काम है जो in-game menu करता है। |

<a id="download"></a>
## Download

| Package | File | नोट्स |
|---|---|---|
| Installer | [`roblox-fps-unlocker.zip`](https://github.com/mysticlancerpace/roblox-fps-unlocker/releases/latest/download/roblox-fps-unlocker.zip) | सुझाया गया। Tray watcher जोड़ता है जो Roblox update के बाद settings फिर से लगाता है |
| Portable | [`roblox-fps-unlocker.zip`](https://github.com/mysticlancerpace/roblox-fps-unlocker/releases/latest/download/roblox-fps-unlocker.zip) | Install की ज़रूरत नहीं। Settings app के folder में रहती हैं |
| Checksums | [`SHA256SUMS.txt`](https://github.com/mysticlancerpace/roblox-fps-unlocker/releases/latest/download/roblox-fps-unlocker.zip) | चलाने से पहले verify करें |
| winget / Scoop | `winget install FPSUnlockerRoblox` · `scoop install roblox-fps-unlocker` | 1.0.0 के बाद submit किया गया, release के बाद उपलब्ध होने में थोड़ा समय लग सकता है |

**System requirements:** Windows 10 (1909+) या Windows 11, x64, लगभग 9 MB disk space। roblox.com से (या Bloxstrap के ज़रिए) install किया हुआ Roblox Player। Roblox का Microsoft Store version सिर्फ़ frame cap इस्तेमाल कर सकता है, lag fixes नहीं।

Windows SmartScreen कम downloads वाले नए app के बारे में चेतावनी दे सकता है। SHA-256 checksum check करें और सिर्फ़ इस repository के Releases page से download करें।

<a id="faq"></a>
## सवाल-जवाब (FAQ)

<details>
<summary><b>Roblox में 60 से ज़्यादा FPS कैसे पाएँ?</b></summary>

Roblox बंद करें, FPS Unlocker खोलें, सुझाई गई value (आपके monitor का refresh rate) रहने दें और **Unlock** पर क्लिक करें। App के बिना: Roblox में menu (<kbd>Esc</kbd>) खोलें → Settings → **Maximum Frame Rate** और वह सबसे ऊँचा step चुनें जो आपका monitor सपोर्ट करता है। दोनों ही मामलों में check करें कि Windows आपके monitor को सच में उसके पूरे refresh rate पर चला रहा है (Settings → Display → Advanced display)।
</details>

<details>
<summary><b>क्या Roblox FPS unlocker से ban हो सकता है? इसे इस्तेमाल करने पर क्या मेरा account ban होगा?</b></summary>

कोई भी third-party tool Roblox की तरफ़ से इसका वादा नहीं कर सकता, लेकिन यह tool सिर्फ़ Roblox की अपनी settings files बदलता है: वही frame cap जो in-game menu भी सेव करता है, और वे fast flags जिन्हें Roblox अपनी public allowlist में रखता है। कुछ भी inject नहीं होता, कोई memory पढ़ी या लिखी नहीं जाती, और anti-cheat (Hyperion) को छुआ नहीं जाता। Roblox कह चुका है कि allowlist से बाहर के flags बस ignore कर दिए जाते हैं। यह project कभी "ban-proof" या "undetectable" होने का दावा नहीं करता।
</details>

<details>
<summary><b>क्या यह Hyperion / Byfron anti-cheat को छूता है?</b></summary>

नहीं। App Roblox process को खोलता ही नहीं। यह Roblox बंद होने पर files लिखता है, और जब आप FPS test चलाते हैं, तो PresentMon से Windows से frame timing पढ़ता है (वही event tracing जो overlays और capture tools इस्तेमाल करते हैं)।
</details>

<details>
<summary><b>Roblox FPS cap 240: क्या मैं 240 FPS से ऊपर जा सकता हूँ?</b></summary>

भरोसेमंद तरीके से नहीं। लिखते समय 240 वह सबसे ऊँची value है जिसे Roblox आधिकारिक तौर पर सपोर्ट करता है। **Max** बटन settings file से cap हटा देता है, लेकिन Roblox के नए versions फिर भी 240 पर रुक सकते हैं, और Roblox staff कह चुके हैं कि इससे ऊँचे rates आधिकारिक तौर पर सपोर्टेड नहीं हैं। 360 Hz और 480 Hz monitors के लिए 240 ही भरोसेमंद विकल्प है।
</details>

<details>
<summary><b>मैंने unlock कर दिया, फिर भी Roblox 60 FPS पर अटका है। क्यों?</b></summary>

आमतौर पर इनमें से कोई एक वजह होती है: Windows monitor को 60 Hz पर चला रहा है; NVIDIA, AMD या Intel control panel में VSync या कोई frame limiter चालू है; laptop battery saver पर है; settings लगाते समय Roblox खुला था (बंद होते समय वह file को overwrite कर देता है); या बाद में आपने game में Maximum Frame Rate बदल दिया। आख़िरी दो के बारे में app चेतावनी देता है।
</details>

<details>
<summary><b>क्या 2026 में Roblox में fast flags अब भी काम करते हैं?</b></summary>

सिर्फ़ वही जो Roblox की allowlist में हैं (29 सितंबर 2025 को शुरू हुई)। लिखते समय texture quality, level-of-detail distances, घास की दूरी, graphics API और MSAA इसमें हैं; पुराना FPS flag नहीं है। Roblox कहता है कि यह list बदल सकती है, इसलिए app हर release में अपने flags फिर से check करता है।
</details>

<details>
<summary><b>क्या इससे Roblox में lag ठीक होगा?</b></summary>

हाँ, अगर lag आपके PC की वजह से है: भीड़ वाले servers में कम FPS, video memory भर जाना, background apps की वजह से stutter। यह network lag (high ping, rubber-banding) या धीमे game server को ठीक नहीं कर सकता।
</details>

<details>
<summary><b>ClientAppSettings.json और GlobalBasicSettings_13.xml कहाँ होती हैं?</b></summary>

Frame cap `%LOCALAPPDATA%\Roblox\GlobalBasicSettings_13.xml` (`FramerateCap`) में होता है। Fast flags `%LOCALAPPDATA%\Roblox\Versions\version-…\ClientSettings\ClientAppSettings.json` में जाते हैं, यानी मौजूदा version folder के अंदर, इसीलिए update के बाद वे गायब हो जाते हैं, जब तक कोई उन्हें copy न करे।
</details>

<details>
<summary><b>Update के बाद मेरा Roblox FPS reset क्यों हो गया?</b></summary>

Roblox हर update को एक नए `version-…` folder में install करता है, और पुराना folder (आपकी `ClientAppSettings.json` के साथ) हटा दिया जाता है। **Keep after updates** (update के बाद बनाए रखें) चालू रखें: tray watcher नया folder देखकर आपके lag fixes फिर से लगा देता है, आमतौर पर आपके game join करने से पहले ही।
</details>

<details>
<summary><b>क्या Mac, mobile या Xbox के लिए कोई Roblox FPS unlocker है?</b></summary>

नहीं, यह app सिर्फ़ Windows के लिए है। Mac पर Roblox का in-game Maximum Frame Rate option देखें। Phones और consoles पर frame rate Roblox और device तय करते हैं।
</details>

<details>
<summary><b>क्या यह virus है? Windows Defender या SmartScreen ने चेतावनी दी।</b></summary>

नहीं, अगर यह इस repository के Releases page से आया है। Source code public है और हर release के साथ SHA-256 checksums आते हैं। SmartScreen कम downloads वाले नए apps के बारे में चेतावनी देता है। सिर्फ़ इस repository के Releases page से download करें; दूसरी sites पर मौजूद copies में malware मिलाया हुआ हो सकता है।
</details>

<details>
<summary><b>सब कुछ पहले जैसा कैसे करूँ?</b></summary>

**Backups** खोलें, **Original settings** चुनें और **Restore this backup** पर क्लिक करें, या **Reset Roblox to its defaults** पर क्लिक करें। **Restore on uninstall** चालू होने पर uninstall करते ही आपकी original settings भी वापस आ जाती हैं।
</details>

<a id="roadmap"></a>
## Roadmap (आगे की योजना)

- [x] Monitor के हिसाब से frame cap, जो Roblox update के बाद भी बना रहे
- [x] सिर्फ़ allowlist वाले flags से lag fix, background apps को pause करना
- [x] PresentMon के साथ पहले और बाद का FPS test
- [ ] External screen वाले laptops के लिए हर monitor का अलग profile
- [ ] Battery profile: battery पर 60 FPS, charger लगने पर पूरा rate
- [ ] Fishstrap और Voidstrap की पहचान
- [ ] और भाषाएँ (Portuguese, German, Filipino)

<a id="built-with"></a>
## किससे बना है

<img alt="Tauri" src="https://img.shields.io/badge/Tauri-2-222733?style=flat-square&labelColor=12151c"> <img alt="Rust" src="https://img.shields.io/badge/Rust-stable-222733?style=flat-square&labelColor=12151c"> <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5-222733?style=flat-square&labelColor=12151c"> <img alt="PresentMon" src="https://img.shields.io/badge/PresentMon-frame_times-222733?style=flat-square&labelColor=12151c">

<a id="contributing"></a>
## योगदान करें

Bug reports, अनुवाद और lag fixes का स्वागत है। पहले [CONTRIBUTING.md](CONTRIBUTING.md) पढ़ें: हर बदलाव सिर्फ़ settings files या Windows options को छूना चाहिए, और उसे वापस पलटा जा सकना चाहिए। Security से जुड़ी समस्याएँ: [SECURITY.md](SECURITY.md)।

<a href="https://github.com/mysticlancerpace/roblox-fps-unlocker/graphs/contributors"><img src="https://contrib.rocks/image?repo=mysticlancerpace/roblox-fps-unlocker" alt="FPS Unlocker for Roblox में योगदान करने वाले" width="400"></a>

<a href="https://star-history.com/#mysticlancerpace/roblox-fps-unlocker&Date"><img src="https://api.star-history.com/svg?repos=mysticlancerpace/roblox-fps-unlocker&type=Date&theme=dark" alt="FPS Unlocker for Roblox की star history" width="600"></a>

<a id="license-and-disclaimer"></a>
## लाइसेंस और अस्वीकरण

[MIT](LICENSE)। FPS Unlocker for Roblox एक स्वतंत्र, community project है। **यह Roblox Corporation से जुड़ा हुआ नहीं है, न ही Roblox Corporation इसका समर्थन या प्रायोजन करता है।** Roblox, Roblox Corporation का trademark है; यहाँ इसका इस्तेमाल सिर्फ़ यह बताने के लिए किया गया है कि app किस game के साथ काम करता है। कोई Roblox logo, artwork या game footage इस्तेमाल नहीं किया गया है। App को Roblox Terms of Use के अनुसार ही इस्तेमाल करें।

---

<div align="center">

अगर FPS Unlocker for Roblox से आपका game ज़्यादा smooth हुआ, तो **⭐ repo को star करें** ताकि दूसरे players भी इसे ढूँढ सकें।

<sub>कीवर्ड: roblox fps unlocker, roblox fps कैसे बढ़ाएं, roblox में 60 से ज़्यादा fps कैसे पाएं, roblox लैग कैसे ठीक करें, roblox stutter कैसे ठीक करें, roblox fps cap हटाएं, roblox 240 fps, roblox 144 fps, roblox fps kaise badhaye, roblox lag kaise thik kare, roblox fps unlock kaise kare, low end pc roblox fps boost, roblox fast flags allowlist, ClientAppSettings.json, roblox fps unlocker ban hoga kya</sub>

</div>
