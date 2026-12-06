# BasaBari starter

বাংলা বাড়ি ভাড়া ও হিসাব ব্যবস্থাপনার প্রাথমিক মোবাইল-ফ্রেন্ডলি PWA।

## চালু করার উপায়
1. এই ZIP extract করে GitHub repository `basabari-android`-এ সব ফাইল upload করুন।
2. GitHub repository Settings → Pages → Deploy from a branch → `main` / root নির্বাচন করে Save করুন।
3. Pages URL Android Chrome-এ খুলুন → ⋮ → Add to Home screen / Install app।

## এই সংস্করণে
- প্রথমবার পাসওয়ার্ড সেট ও লক/আনলক
- একাধিক সিটি ও বাড়ি, বাড়ি অনুযায়ী ভাড়াটিয়া
- ভাড়াটিয়ার তথ্য, ওঠার তারিখ ও মন্তব্য বাধ্যতামূলক
- ভাড়াটিয়ার ছবি ও ডকুমেন্ট ছবি নির্বাচন
- মাসিক হিসাব, পরিশোধ যোগ, বাকি হিসাব
- বাড়ি অনুযায়ী কাস্টম কলাম
- Excel `.xlsx` export (SheetJS CDN; export করতে ইন্টারনেট প্রয়োজন)
- JSON backup/restore

## গুরুত্বপূর্ণ সীমাবদ্ধতা
এটি প্রথম কার্যকর প্রোটোটাইপ, Play Store-ready বা native APK নয়। ডেটা এই ব্রাউজার/ডিভাইসে localStorage-এ থাকে; অন্য ফোনে নিজে থেকে sync হয় না। পাসওয়ার্ডটি এই প্রোটোটাইপে নিরাপদ সার্ভার-ভিত্তিক authentication নয়, তাই বাস্তব/গোপন তথ্যের জন্য production security, encrypted database, cloud backup ও proper authentication যোগ করতে হবে। NID/ব্যক্তিগত কাগজের ছবি পরীক্ষামূলক পর্যায়ে ব্যবহার করবেন না।
