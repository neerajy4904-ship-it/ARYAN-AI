AARYAN AI — शुरुआती installable web-app prototype

इस ZIP में क्या है:
- YouTube Manager का daily target demo
- Instagram Manager का शुरुआती dashboard
- AI Assistant का chat interface placeholder
- Dark mode
- PWA manifest और offline cache

महत्वपूर्ण:
यह अभी पूरा AI या live social-media manager नहीं है। YouTube/Instagram login, analytics, video editing, real AI replies और upload scheduling अभी जुड़े नहीं हैं। इनके लिए सुरक्षित backend, official API/OAuth permissions और AI model connection की जरूरत होगी। किसी दूसरे creator का वीडियो तभी इस्तेमाल करें जब स्पष्ट अनुमति और platform policy की शर्तें पूरी हों।

चलाने का तरीका:
1. ZIP extract करें।
2. index.html को browser में खोलें (कुछ PWA सुविधाओं के लिए localhost/HTTPS जरूरी है)।
3. Android Chrome में HTTPS पर host करने के बाद menu → Add to Home screen चुनें।
4. Computer पर Chrome/Edge में site खोलकर Install icon चुनें।

अगला development चरण:
- HTTPS hosting
- YouTube Data API + Google OAuth
- Instagram/Meta official API
- AI backend (free-tier service या local model)
- Video editing pipeline और approval queue

API keys को कभी भी सीधे frontend files में न रखें। उन्हें backend में सुरक्षित रखें।
