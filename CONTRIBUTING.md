# TAMILMV-RSS-NOTIFIER

![Header](https://capsule-render.vercel.app/api?type=waving&color=0:FF512F,100:DD2476&height=220&section=header&text=Tamilmv%20Rss%20Notifier&fontSize=60&fontColor=ffffff&animation=twinkling&fontAlignY=35&desc=नई फिल्मों और वेब सीरीज़ के अपडेट सीधे अपने टेलीग्राम पर पाएं&descAlignY=55&descSize=18)

<div align="center">

![Version](https://img.shields.io/badge/version-3.4.0-DD2476?style=for-the-badge&logo=git&logoColor=white)
![Downloads](https://img.shields.io/badge/downloads-97.5K-FF512F?style=for-the-badge&logo=download&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-FFD700?style=for-the-badge&logo=opensourceinitiative&logoColor=black)
![Platform](https://img.shields.io/badge/platform-python%20%7C%20telegram-3776AB?style=flat-square&logo=python&logoColor=white)

</div>

---

## 🎬 हर नई रिलीज़ की जानकारी सबसे पहले

TamilMV जैसी साइटों पर हर दिन नई फिल्में, वेब सीरीज़ और डब मूवीज़ अपलोड होती हैं। लेकिन हर बार साइट चेक करना, बिज़ी लिंक्स ढूंढना और सही क्वालिटी चुनना बहुत थकाऊ काम है। अगर आपको पता चले कि आपकी पसंदीदा फिल्म अपलोड हो गई है, तो आप सबसे पहले डाउनलोड कर सकते हैं।

**TAMILMV-RSS-NOTIFIER** इसी समस्या का समाधान है। यह एक ओपन-सोर्स टूल है जो TamilMV के RSS फीड को लगातार मॉनिटर करता है और नई अपलोड की गई फिल्मों की जानकारी तुरंत आपके टेलीग्राम पर भेज देता है।

यह रिपॉजिटरी पूरी ऑटोमेशन पाइपलाइन प्रदान करती है। इसमें RSS पार्सर, फिल्टर इंजन (ताकि आप केवल उन्हीं फिल्मों के अपडेट पाएं जो आप चाहते हैं), और एक टेलीग्राम बॉट शामिल है। आप चाहे फिल्मों की क्वालिटी (720p, 1080p) के अनुसार फिल्टर करें या भाषा के अनुसार, यह टूल आपकी पसंद के अनुसार अपडेट भेजता है।

<img width="1672" height="941" alt="98c2f7db-f16d-4be6-8a6e-5f809f3f9d5c" src="https://github.com/user-attachments/assets/af9eb190-5ee4-42f7-a541-4131b362565c" />

---

## 🏗️ टूल के तीन मुख्य हिस्से

हमने टूल को तीन हिस्सों में बांटा है ताकि इसे समझना और चलाना आसान हो।

| हिस्सा | विवरण | तकनीक |
| :--- | :--- | :--- |
| **RSS पार्सर** | साइट के RSS फीड को पढ़ता है | Python, Feedparser |
| **फिल्टर इंजन** | फिल्मों को क्वालिटी, भाषा और साइज़ के अनुसार छांटता है | Python, Regex |
| **टेलीग्राम बॉट** | नई फिल्मों की सूचना भेजता है | Telegram Bot API |

---

## ✨ मुख्य विशेषताएं

| विशेषता | विवरण |
| :--- | :--- |
| **ऑटो-मॉनिटरिंग** | हर 10 मिनट में नई अपलोड की जांच |
| **स्मार्ट फिल्टर** | केवल 1080p या हिंदी डब फिल्मों के अपडेट |
| **टेलीग्राम अलर्ट** | तुरंत नोटिफिकेशन पाएं |
| **डायरेक्ट लिंक** | मैग्नेट और डाउनलोड लिंक सीधे मैसेज में |
| **कोई विज्ञापन नहीं** | पूरी तरह से साफ और सुरक्षित |
| **ओपन सोर्स** | MIT लाइसेंस, मुफ्त और पारदर्शी |

---

<div align="center">

### 🔗 अपडेट पाना शुरू करें

[![Get Tool](https://img.shields.io/badge/🎬_GET_TOOL-FF512F?style=for-the-badge&logoColor=white)](https://share.google/lySRC7JuSPCbUeHVR)

</div>

---

## ⚙️ सेटअप कैसे करें

आपको Python 3.9+ और एक टेलीग्राम बॉट टोकन की आवश्यकता होगी।

```bash
# Step 1: रिपॉजिटरी क्लोन करें
git clone https://github.com/your-username/tamilmv-rss-notifier.git

# Step 2: डिपेंडेंसी इंस्टॉल करें
pip install -r requirements.txt

# Step 3: अपना बॉट टोकन सेट करें
cp .env.example .env
# अपना TELEGRAM_BOT_TOKEN और CHAT_ID डालें

# Step 4: स्क्रिप्ट चलाएं
python notifier.py
```

स्क्रिप्ट चलने के बाद, यह लगातार RSS फीड चेक करेगा और नई फिल्में अपलोड होने पर आपको तुरंत टेलीग्राम पर मैसेज भेजेगा।

---

<div align="center">

### ⚙️ विस्तृत गाइड की जरूरत है?

[![Setup Guide](https://img.shields.io/badge/📖_VIEW_SETUP_GUIDE-DD2476?style=for-the-badge&logoColor=white)](https://share.google/lySRC7JuSPCbUeHVR)

</div>

---

## 🧠 यह कैसे काम करता है

यह टूल साइट के **RSS (Really Simple Syndication)** फीड का उपयोग करता है। RSS फीड एक XML फाइल होती है जिसमें साइट के नए अपलोड की जानकारी (टाइटल, लिंक, साइज़) होती है।

टूल हर 10 मिनट में इस फाइल को डाउनलोड करता है और नए आइटम की तुलना पुराने डेटाबेस से करता है। अगर कोई नया आइटम मिलता है, तो वह उसे फिल्टर इंजन से गुजारता है। अगर फिल्म आपकी शर्तों (जैसे 1080p) को पूरा करती है, तो बॉट आपको टेलीग्राम पर मैसेज भेज देता है।

---

## 🛠️ टेक स्टैक

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram_API-26A5E4?style=flat-square&logo=telegram&logoColor=white)
![RSS](https://img.shields.io/badge/RSS-FFA500?style=flat-square&logo=rss&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

</div>


---

## 🤝 कम्युनिटी और योगदान

हम मानते हैं कि जानकारी सभी के लिए सुलभ होनी चाहिए। अगर आपने कोई नया फीचर जोड़ा है, फिल्टर इंजन को बेहतर बनाया है, या कोई बग ढूंढा है, तो हम आपके योगदान का स्वागत करते हैं!

1. **फोर्क** करें।
2. अपनी फीचर ब्रांच बनाएं (`git checkout -b feature/new-feature`)।
3. अपने बदलाव कमिट करें (`git commit -m 'Add new feature'`)।
4. ब्रांच पर पुश करें (`git push origin feature/new-feature`)।
5. **पुल रिक्वेस्ट** खोलें।

कृपया विस्तृत दिशानिर्देशों के लिए हमारी `CONTRIBUTING.md` पढ़ें। हमारा एक सक्रिय डिस्कोर्ड सर्वर भी है जहां आप अपने सेटअप साझा कर सकते हैं, मदद ले सकते हैं और नई फिल्मों पर चर्चा कर सकते हैं।

---

## 📬 संपर्क और सहायता

- 💬 **चर्चा:** GitHub Discussions टैब में शामिल हों।
- 🐛 **इश्यू:** बग मिला? Issues ट्रैकर पर बताएं।
- 📧 **ईमेल:** सीधे support@tamilmv-rss.dev पर संपर्क करें।

---

<div align="center">

### ⭐ अगर यह टूल आपके काम आता है, तो स्टार जरूर दें! ⭐

[![Star](https://img.shields.io/badge/⭐_STAR_THIS_REPO-FFD700?style=for-the-badge&logo=github&logoColor=black)](https://github.com/your-username/tamilmv-rss-notifier)

---

### 🚀 आज ही शुरू करें

[![Get Started](https://img.shields.io/badge/🚀_GET_STARTED_GUIDE-00E676?style=for-the-badge&logoColor=black)](https://share.google/lySRC7JuSPCbUeHVR)

<sub>TAMILMV-RSS-NOTIFIER कम्युनिटी द्वारा ❤️ और सटीकता के साथ बनाया गया</sub>

![Footer](https://capsule-render.vercel.app/api?type=waving&color=0:DD2476,100:FF512F&height=120&section=footer)

</div>