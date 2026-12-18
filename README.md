# தமிழ் எழுத்து விளையாட்டு (2 விளையாட்டுகள்)
- எழுத்து மேட்ச் (match.html): 30 நிலைகள், ஒரே எழுத்து 3 சேர்த்து வெடிக்க வைத்தல்.
- சொல் விளையாட்டு (words.html): 30 நிலைகள், 5 முறைகள் மாறி மாறி வரும்.

## APK உருவாக்க
1. folder-ஐ VS Code-இல் திறக்கவும்.
2. GitHub-இல் புதிய repository (எ.கா: ezhuthu-games) உருவாக்கி:
   git init
   git add .
   git commit -m "first"
   git branch -M main
   git remote add origin https://github.com/<உங்கள்-பெயர்>/ezhuthu-games.git
   git push -u origin main
3. GitHub > Actions > Build APK முடிந்ததும் Artifacts-இல் ezhuthu-games-apk பதிவிறக்கவும்.

## PC-இல் சோதிக்க
www/index.html-ஐ Chrome-இல் திறக்கவும். F12 > போன் படத்தை அழுத்தினால் போன் அளவில் தெரியும்.

## புதிய சொற்கள்
www/words.js-இல் ஒரு வரிக்கு ஒரு சொல்: சொல்,படம்   (எ.கா: அம்மா,👩)
நிலை குறிப்பிட: சொல்,படம்,5   (எழுத்துப் பிரிப்பு தானாக நடக்கும்)

## புதிய முறை (method) சேர்க்க
www/words.html-இல் METHODS, INFO பட்டியல்களில் சேர்த்து, drawQ() மற்றும் click handler-இல் புதிய முறைக்கான code எழுதவும்.
