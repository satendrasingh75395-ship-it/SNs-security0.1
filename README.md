SNs Security 0.1 - Updated package

मुख्य बदलाव:
1. ऐप खुलते ही Calculator Lock स्क्रीन दिखती है।
2. सामान्य जोड़, घटाव, गुणा, भाग, प्रतिशत और brackets के लिए सुरक्षित parser है; Function/eval का उपयोग नहीं है।
3. Vault खोलने के लिए पहले App ID/Password से Login करें, फिर Calculator में 6 अंकों का PIN डालकर = दबाएँ।
4. App ID Login/Setup बटन Calculator स्क्रीन पर है। Settings gear से भी Login/Settings खोल सकते हैं।
5. Share App Link बटन मौजूदा ऐप URL दूसरे फोन पर शेयर/कॉपी करता है। यह केवल ऐप लिंक शेयर करता है, आपकी निजी फाइलें नहीं।
6. Settings में 11 भाषा विकल्प, थीम, wallpaper, Privacy Policy, Terms & Conditions और App Permissions पेज जोड़े गए हैं। भाषा विकल्प सेव होता है; इस build में सभी कानूनी/सहायक पेजों का पूर्ण 11-भाषा अनुवाद अभी शामिल नहीं है।
7. Service worker cache version बढ़ाया गया है ताकि पुराना पेज कैश से न खुले।

इंस्टॉल/अपडेट:
- GitHub repository में index.html, sw.js, manifest.json और rules files को इसी package के files से replace करें।
- Firebase Console में Authentication > Sign-in method में Email/Password enabled होना चाहिए। यूज़र को Gmail/OTP UI नहीं दिखता; App ID को तकनीकी रूप से synthetic email में बदला जाता है।
- Firestore Rules और Storage Rules को Firebase Console में publish करें।
- GitHub Pages deploy होने के बाद Chrome में साइट खोलें। पुराने cached page के लिए Chrome Site settings > Storage > Clear data करें, फिर URL दोबारा खोलें।

दूसरे फोन पर:
- Share App Link से ऐप लिंक भेजें।
- दूसरे फोन पर वही App ID और Password से Login करें।
- PIN नया सेट करें (PIN hash डिवाइस-लोकल है), फिर Restore चलाएँ।
- Restore के लिए वही App Password जरूरी है क्योंकि उससे encryption key बनती है।

सीमाएँ/सुरक्षा:
- Share button डेटा या Cloud backup खुद से नहीं भेजता; केवल ऐप का URL साझा करता है।
- Cloud Backup/Restore Firebase project, rules, network, storage quota और Firebase pricing/limits पर निर्भर है।
- App Password/PIN सुरक्षित रखें। PIN Forgot के लिए App Password चाहिए।
- PWA Android system permissions को अपने नियंत्रण में नहीं बदल सकता। फाइलें user file picker से चुनी जाती हैं।
- PIN hash इस build में localStorage में डिवाइस-लोकल है; इसे दूसरे फोन पर कॉपी नहीं किया जाता।
