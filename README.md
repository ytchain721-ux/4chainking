<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>OceanKing-style Shooter — Phaser 3</title>
<style>
  body { margin:0; background:#061a2b; color:#fff; font-family:Arial, sans-serif; display:flex; align-items:center; justify-content:center; height:100vh; }
  #gameDiv { width:100%; max-width:900px; }
  .info { display:flex; justify-content:space-between; padding:8px 12px; }
  .btn { background:#1f8ed6; border:none; color:#fff; padding:6px 10px; border-radius:6px; cursor:pointer; }
</style>
</head>
<body>
<div id="gameDiv">
  <div class="info">
    <div>Score: <span id="score">0</span></div>
    <div>Lives: <span id="lives">3</span></div>
    <div><button id="startBtn" class="btn">Start</button></div>
  </div>
  <div id="phaser-target"></div>
</div>

<!-- Phaser 3 CDN -->
<script src="https://cdn.jsdelivr.net/npm/phaser@3.60.0/dist/phaser.min.js"></script>
<script>
const gameWidth = 900, gameHeight = 600;
const config = {
  type: Phaser.AUTO,
  parent: 'phaser-target',
  width: gameWidth,
  height: gameHeight,
  backgroundColor: 0x04263a,
  physics: {
    default: 'arcade',
    arcade: { debug: false }
  },
  scene: { preload, create, update }
};

const game = new Phaser.Game(config);

let turret, bullets, lastFired = 0, cursors, fishGroup;
let score = 0, lives = 3, running = false;
let scoreEl, livesEl, startBtn;

function preload() {
  // simple shapes generated at runtime for demo; you can replace with sprite assets
  this.load.image('bullet', 'data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="8" height="8"><circle cx="4" cy="4" r="4" fill="%23FFD86B"/></svg>');
  // create 3 colored fish sprites as data urls
  this.load.image('fish_small', 'data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="80" height="40"><ellipse cx="40" cy="20" rx="30" ry="16" fill="%23ff8a65"/><polygon points="10,20 0,10 0,30" fill="%23ff7043"/></svg>');
  this.load.image('fish_med',   'data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="120" height="60"><ellipse cx="60" cy="30" rx="44" ry="24" fill="%2396deff"/><polygon points="24,30 0,12 0,48" fill="%237cc4e2"/></svg>');
  this.load.image('fish_big',   'data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="160" height="80"><ellipse cx="80" cy="40" rx="60" ry="32" fill="%2387d24a"/><polygon points="40,40 0,18 0,62" fill="%2380bb3f"/></svg>');
  // turret sprite
  this.load.image('turret', 'data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="80" height="80"><circle cx="40" cy="40" r="20" fill="%2325465d"/><rect x="40" y="30" width="44" height="10" rx="4" fill="%233a526d" transform="rotate(0 40 40)"/></svg>');
  // optional sound placeholders (uncomment if adding actual files)
  // this.load.audio('shoot','assets/shoot.wav');
  // this.load.audio('pop','assets/pop.wav');
}

function create() {
  // UI hookup
  scoreEl = document.getElementById('score');
  livesEl = document.getElementById('lives');
  startBtn = document.getElementById('startBtn');
  startBtn.addEventListener('click', () => { if(!running) startGame(this); });

  // add sea gradient background via graphics
  const bg = this.add.graphics();
  const grd = bg.createLinearGradient(0,0,0,gameHeight);
  // Phaser Graphics gradient not as direct; draw simple rects for effect
  bg.fillStyle(0x063a66, 1); bg.fillRect(0,0,gameWidth,gameHeight*0.6);
  bg.fillStyle(0x02263a, 1); bg.fillRect(0,gameHeight*0.6,gameWidth,gameHeight*0.4);

  // turret
  turret = this.add.sprite(gameWidth/2, gameHeight - 60, 'turret');
  turret.setDepth(2);
  turret.setOrigin(0.5,0.6);

  // groups
  bullets = this.physics.add.group({ classType: Phaser.Physics.Arcade.Image, maxSize: 30 });
  fishGroup = this.physics.add.group();

  // collision: bullet hits fish
  this.physics.add.overlap(bullets, fishGroup, (bullet, fish) => {
    bullet.destroy();
    fishHit(this, fish);
  });

  // input
  this.input.on('pointermove', (pointer) => {
    aimTurret(pointer);
  });
  this.input.on('pointerdown', (pointer) => {
    if(running) shoot(this, pointer);
    else startGame(this);
  });

  // keyboard support
  cursors = this.input.keyboard.createCursorKeys();
  this.input.keyboard.on('keydown-SPACE', () => { if(running) shoot(this); else startGame(this); });

  // spawn timer event (paused initially)
  this.spawnEvent = this.time.addEvent({ delay: 1200, callback: spawnFish, callbackScope: this, loop: true, paused: true });

  // HUD text inside canvas (for player hint)
  this.hintText = this.add.text(12, gameHeight - 48, 'Move pointer to aim — Tap/click to shoot', { font: '14px Arial', fill: '#ffffff' });
}

function startGame(scene) {
  score = 0; lives = 3;
  scoreEl.textContent = score; livesEl.textContent = lives;
  // clear groups
  fishGroup.clear(true, true);
  bullets.clear(true, true);
  running = true;
  this.spawnEvent.paused = false;
  startBtn.textContent = 'Restart';
}

function endGame(scene) {
  running = false;
  this.spawnEvent.paused = true;
  // simple game over dialog
  setTimeout(()=> alert('Game Over! Score: ' + score), 50);
}

function update(time, delta) {
  if(!running) return;
  // keyboard aiming
  if (cursors.left.isDown) turret.x -= 6;
  if (cursors.right.isDown) turret.x += 6;
  turret.x = Phaser.Math.Clamp(turret.x, 40, gameWidth - 40);

  // update turret rotation to pointer
  const pointer = this.input.activePointer;
  aimTurret(pointer);

  // move fish and check if they escaped
  fishGroup.getChildren().forEach(f => {
    // if fish passed edge, decrement life and destroy
    if(f.data.get('dir') === 1 && f.x - f.displayWidth/2 > gameWidth + 20) {
      loseLife(this, f);
    } else if(f.data.get('dir') === -1 && f.x + f.displayWidth/2 < -20) {
      loseLife(this, f);
    }
  });

  // remove bullets outside
  bullets.getChildren().forEach(b => {
    if(b.x < -20 || b.x > gameWidth+20 || b.y < -20) b.destroy();
  });
}

function aimTurret(pointer) {
  if(!pointer) return;
  const angle = Phaser.Math.Angle.Between(turret.x, turret.y, pointer.worldX, pointer.worldY);
  turret.setRotation(angle + Math.PI/2); // sprite oriented downward by default
}

function shoot(scene, pointer) {
  const now = scene.time.now;
  if(now - lastFired < 200) return; // rate limit
  lastFired = now;
  // create bullet
  const angle = turret.rotation - Math.PI/2;
  const b = scene.physics.add.image(turret.x + Math.cos(angle)*20, turret.y + Math.sin(angle)*20, 'bullet');
  b.setScale(1);
  b.setVelocity(Math.cos(angle) * 700, Math.sin(angle) * 700);
  b.setCollideWorldBounds(false);
  bullets.add(b);
  // scene.sound.play('shoot', { volume: 0.3 });
}

function spawnFish() {
  if(!running) return;
  const scene = this;
  // choose type by weighted random
  const r = Math.random();
  let key = 'fish_med', speed = 80, points = 20, scale = 1;
  if (r < 0.25) { key = 'fish_small'; speed = 140; points = 50; scale = 0.6; }
  else if (r < 0.7) { key = 'fish_med'; speed = 90; points = 25; scale = 0.9; }
  else { key = 'fish_big'; speed = 60; points = 10; scale = 1.1; }

  // direction
  const dir = Math.random() < 0.5 ? 1 : -1;
  const y = Phaser.Math.Between(80, gameHeight - 240);
  const x = dir === 1 ? -80 : gameWidth + 80;
  const f = scene.physics.add.sprite(x, y, key);
  f.setScale(scale);
  f.setData('points', points);
  f.setData('dir', dir);
  f.setData('speed', speed * (0.9 + Math.random()*0.6));
  // velocity
  f.setVelocityX(f.data.get('speed') * dir);
  // slight bobbing tween
  scene.tweens.add({
    targets: f,
    y: f.y + Phaser.Math.Between(-10,10),
    duration: 1200 + Math.random()*1200,
    yoyo: true,
    repeat: -1,
    ease: 'Sine.easeInOut'
  });
  fishGroup.add(f);
}

function fishHit(scene, fish) {
  // increment score
  const pts = fish.data.get('points') || 10;
  score += pts;
  scoreEl.textContent = score;
  // optional pop sound
  // scene.sound.play('pop', { volume: 0.5 });
  // splash animation (simple scale tween)
  scene.tweens.add({
    targets: fish,
    scaleX: 0,
    scaleY: 0,
    alpha: 0,
    duration: 260,
    onComplete: () => fish.destroy()
  });
  // increase difficulty slightly: speed up spawn
  if (scene.spawnEvent.delay > 400) scene.spawnEvent.delay = Math.max(450, scene.spawnEvent.delay - 6);
}

function loseLife(scene, fish) {
  fish.destroy();
  lives = Math.max(0, lives - 1);
  livesEl.textContent = lives;
  if(lives <= 0) endGame(scene);
}
</script>
</body>
</html>
