# AgamiLab Certificate Verification System

## ফাইল স্ট্রাকচার
```
agamilab/
├── index.html        ← Public (Student) Verification Page
├── admin.html        ← Admin Panel (শুধু আপনার জন্য)
├── css/
│   └── style.css
└── js/
    └── config.js     ← Supabase credentials এখানে
```

## GitHub Pages Deploy — ধাপে ধাপে

### ধাপ ১ — GitHub Account
- github.com এ Account খুলুন (যদি না থাকে)

### ধাপ ২ — New Repository
- "New Repository" বানান
- Name: `agamilab` (বা যেকোনো নাম)
- Public রাখুন
- "Create repository" চাপুন

### ধাপ ৩ — ফাইল Upload
- Repository-তে "uploading an existing file" চাপুন
- সব ফাইল ও ফোল্ডার drag করে upload করুন
- "Commit changes" চাপুন

### ধাপ ৪ — GitHub Pages চালু করুন
- Repository → Settings → Pages
- Source: "Deploy from a branch"
- Branch: main → / (root)
- Save চাপুন

### ধাপ ৫ — আপনার সাইট Live!
- Student Page: `https://USERNAME.github.io/agamilab/`
- Admin Panel:  `https://USERNAME.github.io/agamilab/admin.html`

## Admin Password পরিবর্তন
`js/config.js` ফাইলে:
```js
const ADMIN_PASSWORD = "agamilab@2024"; // ← এটা বদলান
```
