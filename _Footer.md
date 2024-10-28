`<!DOCTYPE html> <html lang="en"> <head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Xylophone</title>
<script src="https://cdn.tailwindcss.com"></script> </head> <body class="bg-gray-200 min-h-screen flex flex-col items-center justify-center">
<h1 class="text-4xl font-bold mb-8">Interactive Xylophone</h1>
<p class="mb-4">Click or tap on the keys to play!</p>
<div class="flex space-x-2">
<div class="key bg-red-500" data-frequency="261.63"></div>
<div class="key bg-orange-500" data-frequency="293.66"></div>
<div class="key bg-yellow-400" data-frequency="329.63"></div>
<div class="key bg-green-500" data-frequency="349.23"></div>
<div class="key bg-teal-500" data-frequency="392.00"></div>
<div class="key bg-blue-500" data-frequency="440.00"></div>
<div class="key bg-purple-500" data-frequency="493.88"></div>
</div>

<style>
.key {
height: 100px;
width: 50px;
cursor: pointer;
border-radius: 5px;
transition: transform 0.1s ease;
}

.key:active {
transform: translateY(5px);
}
</style>

<script>
const keys = document.querySelectorAll('.key');
const audioCtx = new (window.AudioContext || window.webkitAudioContext)();

keys.forEach(key => {
key.addEventListener('mousedown', () => playSound(key));
key.addEventListener('touchstart', () => playSound(key));
});

function playSound(key) {
const frequency = key.dataset.frequency;
const oscillator = audioCtx.createOscillator();
const gainNode = audioCtx.createGain();

oscillator.connect(gainNode);
gainNode.connect(audioCtx.destination);

oscillator.frequency.value = frequency;
oscillator.type = 'sine'; // Simulate a clear tone

gainNode.gain.setValueAtTime(0.5, audioCtx.currentTime); // Start with a lower volume
gainNode.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + 0.5); // Fade out smoothly

oscillator.start();
oscillator.stop(audioCtx.currentTime + 0.5); // Stop sound after a short duration
}
</script> </body> </html>

https://fa8089-2.myshopify.com/cart/50297919373543:1?channel=buy_button`