
<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Kaam Connect India</title>
<style>
*{box-sizing:border-box}
body{margin:0;font-family:Arial,sans-serif;background:#f3f7f4;color:#17251c}
header{background:#14532d;color:white;padding:22px 15px;text-align:center}
header h1{margin:0;font-size:25px}
header p{margin:8px 0 0}
main{max-width:650px;margin:auto;padding:15px}
.card{background:white;padding:17px;border-radius:14px;margin:13px 0;box-shadow:0 2px 9px #0001}
h2{font-size:19px}
button{background:#14532d;color:white;border:0;border-radius:9px;padding:12px;font-size:15px;width:100%;margin:5px 0}
.secondary{background:#e7f1e9;color:#14532d}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:9px}
.category{background:#eaf4ed;padding:14px;border-radius:10px;text-align:center}
input,select,textarea{width:100%;padding:12px;border:1px solid #ccc;border-radius:8px;margin:6px 0 12px;font-size:15px}
small{color:#64736a}
footer{text-align:center;padding:20px;color:#64736a}
</style>
</head>
<body>
<header>
<h1>काम कनेक्ट इंडिया 🇮🇳</h1>
<p>हर काम, हर व्यक्ति, पूरे भारत में</p>
</header>
<main>
<div class="card">
<h2>आपको काम चाहिए या कामगार?</h2>
<button onclick="show('post')">मुझे कामगार चाहिए</button>
<button class="secondary" onclick="show('find')">मुझे काम चाहिए</button>
</div>

<div class="card">
<h2>काम की श्रेणियाँ</h2>
<div class="grid">
<div class="category">🚗 ड्राइवर</div>
<div class="category">🌾 खेती और मजदूरी</div>
<div class="category">📦 डिलीवरी</div>
<div class="category">🔧 रिपेयर</div>
<div class="category">🏠 घर और निर्माण</div>
<div class="category">📚 ट्यूशन</div>
<div class="category">🏪 दुकान और नौकरी</div>
<div class="category">🛒 खरीदें और बेचें</div>
</div>
</div>

<div class="card" id="post">
<h2>काम पोस्ट करें</h2>
<label>काम का नाम</label>
<input placeholder="जैसे कार चालक चाहिए">
<label>राज्य</label>
<input placeholder="राज्य का नाम">
<label>जिला / गाँव / शहर</label>
<input placeholder="स्थान लिखें">
<label>भुगतान (₹)</label>
<input type="number" placeholder="रकम">
<label>काम का विवरण</label>
<textarea rows="3" placeholder="काम की पूरी जानकारी"></textarea>
<button onclick="alert('यह शुरुआती डिजाइन है। पोस्टिंग सुविधा अगले चरण में जुड़ेगी।')">काम पोस्ट करें</button>
</div>

<div class="card" id="find">
<h2>कामगार के लिए</h2>
<p>काम की पूरी जानकारी दिखाई जाएगी। ग्राहक का नंबर स्वीकार और ग्राहक की पुष्टि से पहले छिपा रहेगा।</p>
<button onclick="alert('काम खोजने की सुविधा अगले चरण में जुड़ेगी।')">काम खोजें</button>
</div>

<div class="card">
<h2>सुरक्षा और भरोसा 🔐</h2>
<p>मोबाइल OTP, प्रोफाइल सेल्फी और अधिकृत आधार सत्यापन की व्यवस्था प्रस्तावित है।</p>
<p>न्यूनतम वॉलेट ₹50 · सफल काम पर कमीशन ₹20</p>
<p>विवाद होने पर जाँच तक कमीशन रोका जाएगा।</p>
</div>
<p><small>यह शुरुआती वेबसाइट डिजाइन है। अभी असली अकाउंट, आधार सत्यापन, भुगतान और बुकिंग सक्रिय नहीं हैं।</small></p>
</main>
<footer>© Kaam Connect India</footer>
<script>
function show(id){
document.getElementById(id).scrollIntoView({behavior:"smooth"});
}
</script>
</body>
</html>
 Kaam-connect---india
Kaam connect all india work marketplace 
