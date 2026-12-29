# Movie Star — Web + Android starter

यह backend + web starter है। Android app के लिए यही responsive web app Capacitor में wrap किया जा सकता है, ताकि web और Android दोनों एक ही API/database इस्तेमाल करें।

## चलाने का तरीका
1. Node.js 20+ install करें।
2. इस folder में `.env.example` की copy बनाकर उसका नाम `.env` रखें।
3. `.env` में `JWT_SECRET`, `ADMIN_EMAIL`, `ADMIN_PASSWORD` बदलें। मजबूत secret/password रखें।
4. Terminal में `npm install` और फिर `npm start` चलाएँ।
5. Browser में `http://localhost:3000` खोलें। Admin में `.env` वाला email/password डालें।

## Android wrapper
1. `npm install @capacitor/core @capacitor/cli @capacitor/android`
2. `npx cap init "Movie Star" "com.moviestar.app" --web-dir public`
3. `npx cap add android`
4. Web files ko public folder mein rakhein. Production mein API_BASE_URL ko hosted backend URL par point karna hoga (current starter same-origin API use karta hai).
5. `npx cap open android` से Android Studio में project खोलें और signed APK/AAB build करें।

## Production से पहले जरूरी
- इस starter में SQLite single-server demo storage है; production में managed PostgreSQL, persistent uploads/object storage, HTTPS और automated backups लगाएँ।
- Admin login का initial password deploy से पहले बदलें। JWT secret random रखें।
- Admin endpoints को rate-limit करें, upload scanning और stricter validation लगाएँ, और admin password बदलने का सुरक्षित flow जोड़ें।
- Direct URL redirect browser में video stream करता है; supported MP4/HLS URL और सही CORS/Range support चाहिए। बड़े/लंबे समय तक उपलब्ध videos के लिए reliable video hosting/CDN इस्तेमाल करें।
- `controlsList="nodownload"` केवल UI hint है; screen recording या अन्य तरीकों से copying पूरी तरह रोकना संभव नहीं। DRM के लिए licensed DRM provider और compatible player चाहिए।
- केवल वे movies/series publish करें जिनके streaming rights आपके पास हैं। यह project किसी third-party catalog को शामिल नहीं करता।
- Poster uploads local `uploads/` folder में हैं; deployment में persistent volume या object storage configure करें।
