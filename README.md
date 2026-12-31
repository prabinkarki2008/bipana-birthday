<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>A Story for Bipana</title>
<style>
*{box-sizing:border-box}body{margin:0;min-height:100vh;display:grid;place-items:center;padding:24px;background:radial-gradient(circle at top,#fff0f5,#f6e9ff 55%,#e7e9ff);font-family:Georgia,serif;color:#4a3152;text-align:center}.card{width:min(620px,100%);min-height:440px;padding:42px 26px;border:1px solid #ffffffb8;border-radius:28px;background:#ffffffc9;box-shadow:0 20px 60px #61446a22;display:flex;flex-direction:column;align-items:center;justify-content:center}.stars{letter-spacing:10px;color:#c18acb;font-size:20px;margin-bottom:28px}.line{font-size:clamp(1.2rem,4vw,1.7rem);line-height:1.5;max-width:480px}.name{font-size:clamp(2rem,8vw,3.5rem);color:#9b568e;margin:20px 0}.sub{font-size:1.1rem;color:#866d89}.gift{border:0;background:#9b568e;color:white;border-radius:999px;padding:15px 28px;font-size:1.05rem;cursor:pointer;margin-top:28px;box-shadow:0 8px 20px #9b568e44}.gift:hover{transform:translateY(-2px)}.hidden{display:none}.fade{animation:fade .65s ease both}@keyframes fade{from{opacity:0;transform:translateY(12px)}to{opacity:1;transform:none}}.footer{margin-top:34px;font:13px system-ui;color:#9b879c}
</style>
</head>
<body>
<main class="card" aria-live="polite">
<div class="stars">✦ ✦ ✦ ✦ ✦ ✦</div>
<section id="page1" class="fade">
<p class="line">“Once upon a time, in a school full of chalk and laughter...”</p>
<p class="line">“...there was a teacher who made every day brighter.”</p>
<h1 class="name">Bipana Shrestha</h1>
<p class="sub">“Every lesson she taught left a little light behind.”</p>
<p class="line">“Today, this story has a surprise for you.”</p>
<button class="gift" onclick="nextPage()">🎁 Tap the gift</button>
</section>
<section id="page2" class="hidden">
<p class="line">The story continues...</p>
<h1 class="name">Happy Birthday, Bipana!</h1>
<p class="line">Wishing you a day filled with happiness, laughter, and all the kindness you bring to others.</p>
<p class="sub" style="margin-top:28px">With best wishes, from Prabin</p>
<div class="footer">✦ A little story, made with warm wishes ✦</div>
</section>
</main>
<script>function nextPage(){document.getElementById('page1').classList.add('hidden');const p=document.getElementById('page2');p.classList.remove('hidden');p.classList.add('fade')}</script>
</body></html>
