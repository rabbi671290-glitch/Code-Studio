# Code Studio

মোবাইলের জন্য VS Code-স্টাইল কোড এডিটর। একটাই `index.html`, অফলাইনেও চলে।

## GitHub-এ আপলোড (iPhone / Safari)
1. github.com এ নতুন repository বানান (নাম যেমন `code-studio`, Public)।
2. **Add file → Upload files** এ এই ফোল্ডারের সব ফাইল দিন: `index.html`, `sw.js`, `manifest.webmanifest`, `icon-192.png`, `icon-512.png`, `README.md`। তারপর **Commit changes**।
   (ZIP দিলে GitHub নিজে খুলে না, তাই আগে Files অ্যাপে ZIP খুলে নিন।)
3. **Settings → Pages → Build and deployment**: Source = *Deploy from a branch*, Branch = `main`, Folder = `/ (root)` → **Save**।
4. ১–২ মিনিট পর লিংক পাবেন: `https://<আপনার-ইউজারনেম>.github.io/code-studio/`

## iPhone এ ইনস্টল
Safari তে লিংক খুলে **Share → Add to Home Screen**। হোম স্ক্রিন থেকে খুললে অফলাইনেও চলে এবং Safari সেভ করা ফাইল সহজে মুছে ফেলে না।
ফাইল হারানোর ভয় এড়াতে মাঝে মাঝে **File → Backup all files** / **Save all to Files app** করে রাখুন।
