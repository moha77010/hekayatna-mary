
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>حكايتنا يا ماري ❤️</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;font-family:Tahoma,Arial,sans-serif;
 background:#fff7f8;color:#56343b;text-align:center;
}
section{padding:45px 18px;max-width:850px;margin:auto}
.hero{
 min-height:100vh;display:flex;flex-direction:column;
 justify-content:center;align-items:center;
 background:linear-gradient(145deg,#fff0f3,#fff);
 padding:25px
}
h1{color:#c43d5b;font-size:35px}
h2{color:#c43d5b}
p{line-height:2;font-size:17px}
button{
 border:0;background:#c43d5b;color:white;
 padding:14px 25px;border-radius:30px;
 font-size:17px;cursor:pointer;margin:10px
}
input,textarea{
 width:100%;max-width:500px;padding:14px;
 border:1px solid #e8b9c4;border-radius:12px;
 margin:10px;font-size:16px;background:white
}
.card{
 background:white;border-radius:20px;padding:22px;
 margin:20px auto;box-shadow:0 5px 22px #dbaeb522;
 max-width:650px
}
.photo{
 width:100%;height:250px;object-fit:cover;
 border-radius:15px;background:#fce7ec
}
.hidden{display:none}
.heart{font-size:55px;color:#d84b68}
.small{color:#a77b84;font-size:14px}
</style>
</head>
<body>

<div class="hero" id="welcome">
 <div class="heart">♥</div>
 <h1>حكايتنا يا ماري</h1>
 <p>كل حكاية لها بداية…<br>وحكايتنا أجمل حكاية.</p>
 <p>هنا جمعت لكِ ذكرياتنا، وأشياء كثيرة أريد أن أقولها لكِ.</p>
 <button onclick="show('password')">ابدئي رحلتنا ❤️</button>
</div>

<section id="password" class="hidden">
 <div class="heart">🔐</div>
 <h2>قبل أن نبدأ رحلتنا...</h2>
 <p>هناك تاريخ لا يمكن أن ننساه.<br>ما تاريخ خطوبتنا؟</p>
 <input id="pass" placeholder="اكتبي التاريخ هنا">
 <br>
 <button onclick="checkPassword()">افتحي حكايتنا ❤️</button>
 <p id="error"></p>
</section>

<section id="memories" class="hidden">
 <h1>ذكرياتنا ❤️</h1>
 <p>كل ذكرى هنا جزء من حكايتنا.</p>
 <div id="memoryList"></div>
 <button onclick="show('questions')">ننتقل إلى أسئلتك يا ماري ❤️</button>
</section>

<section id="questions" class="hidden">
 <h1>أسئلة لماري ❤️</h1>
 <div class="card">
  <h3>السؤال الأول</h3>
  <p>إيش أحلى ذكرى تتذكريها ولما قريتيها ابتسمتي؟</p>
  <textarea placeholder="اكتبي إجابتك يا ماري..." id="q1"></textarea>
 </div>
 <div class="card">
  <h3>السؤال الثاني</h3>
  <p>لو رجع بك الزمن، عتختاري محمد؟</p>
  <textarea placeholder="إجابتك..." id="q2"></textarea>
 </div>
 <div class="card">
  <h3>السؤال الثالث</h3>
  <p>إيش ودك تقولي لمحمد؟</p>
  <textarea placeholder="قولي له كل اللي في قلبك..." id="q3"></textarea>
 </div>
 <button onclick="show('letters')">رسائل من القلب ❤️</button>
</section>

<section id="letters" class="hidden">
 <h1>رسائل من القلب ❤️</h1>
 <div class="card">
  <p>
   يا ماري…<br>
   أحبك لأنك لم تكوني مجرد شخص مر في حياتي،
   بل كنتِ الحكاية التي انتظرتها والحلم الذي حاولت الوصول إليه.
   <br><br>
   تذكرين البدايات؟ الأغاني والروابط والتلميحات والضحكات؟
   كل تفصيلة صغيرة منها أصبحت جزءاً لا ينسى مني.
   <br><br>
   حاربنا الظروف، وانتظرنا كثيراً، وحاول كل واحد منا
   أن يصل إلى الآخر. واليوم أنا سعيد لأننا اقتربنا من
   الحياة التي حلمنا بها.
   <br><br>
   أريد أن أكون معك في تفاصيل أيامك، في فرحك وتعبك،
   في ضحكتك وكل لحظة من عمرك.
   <br><br>
   وبعد كل هذه السنوات، ما زلت أختارك،
   وسأختارك كل يوم.
   <br><br>
   أحبك يا ماري ❤️
  </p>
 </div>
 <button onclick="show('future')">موعدنا المنتظر ❤️</button>
</section>

<section id="future" class="hidden">
 <div class="heart">💍</div>
 <h1>موعدنا المنتظر</h1>
 <p>بعد كل الانتظار والمحاولات والذكريات…<br>
 لم يبقَ إلا القليل لنبدأ حياتنا معاً.</p>
 <div class="card">
  <h2>أنا قابل بك شريك حياتي إلى الأبد ❤️</h2>
  <button onclick="document.getElementById('voteResult').innerText='يا أجمل نصيب… أحبك يا ماري ❤️'">
   أقبل بك إلى الأبد ❤️
  </button>
  <p id="voteResult"></p>
 </div>
 <div class="heart">♥</div>
 <h1>أحبك يا ماري</h1>
 <p>من أول الحكاية… وإلى آخر العمر.</p>
</section>

<script>
const memories=[
["أول صورة لنا معاً","رابع سنة ندخلها أنا وأنتِ، وخطوبة سنتين و6 أشهر، وحب 14 سنة، ونكون نصيب بعض خلال شهرين وأخيراً ❤️"],
["أول كلوز في الإنستغرام","تتذكرين أول كلوز سويته لك؟ كانت مساحة صغيرة تخصنا وحدنا، فيها تلميحاتنا وضحكاتنا وكلام ما يفهمه غيرنا. تفاصيل بسيطة لكنها غالية على قلبي."],
["عقد الزواج الذي سويناه","حتى قبل اليوم الحقيقي كان لنا حلم نعيشه. سوينا عقدنا بطريقتنا، وخلال شهرين بإذن الله بنسوي العقد الحقيقي الذي يجمعنا أمام الدنيا كلها ❤️"],
["محاولتنا عشان نكون نصيب بعض","كم حاربنا الدنيا عشان نكون مع بعض، وكل واحد يحاول من جهته. إلى أن ماري قررت تفصلها وتسبر كل حاجة، وكانت خطوة غيرت حكايتنا."],
["حكايتنا في الروابط 🖤!","كنا نتكلم بهذا الرابط ونلمح لبعض بحركة 🖤! عشان نتأكد أن الرسالة مننا، ونسولف بالروابط. كان لنا عالم صغير لا يعرفه غيرنا."],
["حلاوة الحب والبدايات","أيام البدايات الحلوة، نغني مع بعض ونرسل أغاني الحب وكلاماً لبعض. كانت كل أغنية تحمل إحساساً، وكل كلمة لها حكاية."],
["خطوبتنا وانتصار الحب","يوم انتصرنا فيه وانتصر حبنا. مشاعري وفرحتي في ذلك اليوم لا يمكن وصفهما بالكلام. كان يوماً انتظرته من قلبي."],
["أول وردة أهديتها لك","أول وردة وأول يوم أعطيك فيه ورداً. كان شعوري ضخماً، بين التوتر والقلق والفرح الذي لم أستطع إخفاءه."],
["أول مرة أشوف عيونك","من أول مرة شفت عيونك حبيتها وأدمنتها. أصبحت من أجمل التفاصيل التي لا أنساها أبداً."],
["البلاد في محرم","كانت أول مرة أشوفك بعد ما كنا نصيب بعض. الشغف كان جميلاً، والنظرات لها معنى مختلف، وقلبي مليان فرحة."]
];

const list=document.getElementById('memoryList');
memories.forEach((m,i)=>{
 const card=document.createElement('div');
 card.className='card';
 card.innerHTML=`
 <h2>الذكرى ${i+1}: ${m[0]}</h2>
 <label>
  <img class="photo" id="photo${i}" src="" alt="صورة الذكرى ${i+1}">
 </label>
 <p>${m[1]}</p>
 <input type="file" accept="image/*" onchange="previewPhoto(event,${i})">
 `;
 list.appendChild(card);
});

function previewPhoto(event,i){
 const file=event.target.files[0];
 if(!file)return;
 document.getElementById('photo'+i).src=URL.createObjectURL(file);
}
function show(id){
 document.querySelectorAll('body > section,body > .hero').forEach(x=>x.classList.add('hidden'));
 document.getElementById(id).classList.remove('hidden');
 window.scrollTo(0,0);
}
function checkPassword(){
 if(document.getElementById('pass').value.trim()==='4/26'){
  show('memories');
 }else{
  document.getElementById('error').innerText='حاولي مرة ثانية يا ماري ❤️';
 }
}
</script>
</body>
</html>
