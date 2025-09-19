# Bus-game
Just bus game 
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Realistic Bus Simulator</title>
  <style>
    body { margin: 0; background: #222; overflow: hidden; }
    canvas { display: block; background: #87CEEB; }
    #ui {
      position: absolute;
      bottom: 20px;
      left: 20px;
      right: 20px;
      display: flex;
      justify-content: space-between;
      pointer-events: none;
    }
    .wheel, .pedal, .button {
      pointer-events: auto;
      user-select: none;
    }
    .wheel {
      width: 150px; height: 150px;
      border: 8px solid #333;
      border-radius: 50%;
      background: #555;
      position: relative;
      transform-origin: center center;
      transition: transform 0.05s linear;
    }
    .pedal {
      width: 80px; height: 120px;
      background: #333;
      margin: 0 20px;
      border-radius: 10px;
    }
    .button {
      background: #444;
      color: #fff;
      padding: 10px;
      margin: 5px;
      border-radius: 6px;
      font-family: sans-serif;
      cursor: pointer;
    }
  </style>
</head>
<body>
  <canvas id="game"></canvas>
  <div id="ui">
    <div class="wheel" id="wheel"></div>
    <div style="display:flex; align-items:flex-end;">
      <div class="pedal" id="brake"></div>
      <div class="pedal" id="gas"></div>
    </div>
  </div>
  <div style="position:absolute; top:10px; left:10px;">
    <div class="button" id="doors">Doors</div>
    <div class="button" id="lights">Lights</div>
    <div class="button" id="fullscreen">Fullscreen</div>
  </div>

  <script>
    const canvas = document.getElementById("game");
    const ctx = canvas.getContext("2d");
    function resizeCanvas(){
      canvas.width = window.innerWidth;
      canvas.height = window.innerHeight;
    }
    resizeCanvas();
    window.addEventListener('resize', resizeCanvas);

    // Bus state
    let bus = {
      x: canvas.width/2,
      y: canvas.height/2,
      angle: 0,
      speed: 0,
      fuel: 100,
      passengers: 0,
      doors: false,
      lights: true
    };

    // Controls
    let throttle = 0;
    let braking = 0;
    let steerAngle = 0;

    // Steering wheel control
    const wheel = document.getElementById("wheel");
    let draggingWheel = false;
    let wheelRotation = 0;
    wheel.addEventListener("mousedown", e => draggingWheel = true);
    window.addEventListener("mouseup", e => draggingWheel = false);
    window.addEventListener("mousemove", e => {
      if(draggingWheel){
        let rect = wheel.getBoundingClientRect();
        let cx = rect.left + rect.width/2;
        let cy = rect.top + rect.height/2;
        let dx = e.clientX - cx;
        let dy = e.clientY - cy;
        steerAngle = Math.atan2(dy, dx);
        wheelRotation = steerAngle; // visually rotate wheel
        wheel.style.transform = `rotate(${wheelRotation}rad)`;
      }
    });

    // Pedals
    const gas = document.getElementById("gas");
    const brake = document.getElementById("brake");
    gas.addEventListener("mousedown", ()=> throttle=1);
    gas.addEventListener("mouseup", ()=> throttle=0);
    brake.addEventListener("mousedown", ()=> braking=1);
    brake.addEventListener("mouseup", ()=> braking=0);

    // Buttons
    document.getElementById("doors").onclick = ()=> bus.doors = !bus.doors;
    document.getElementById("lights").onclick = ()=> bus.lights = !bus.lights;

    // Fullscreen button
    document.getElementById("fullscreen").onclick = ()=>{
      if (!document.fullscreenElement) {
        document.documentElement.requestFullscreen();
      } else {
        if (document.exitFullscreen) {
          document.exitFullscreen();
        }
      }
    };

    // Simple road
    let road = { x: canvas.width/2, y: canvas.height/2, w: 600, h: 400 };

    function update(){
      // Physics
      if(throttle>0 && bus.fuel>0) {
        bus.speed += 0.1;
        bus.fuel -= 0.01;
      }
      if(braking>0) bus.speed -= 0.2;
      bus.speed *= 0.99;
      bus.angle += steerAngle*0.01*bus.speed;
      bus.x += Math.cos(bus.angle)*bus.speed;
      bus.y += Math.sin(bus.angle)*bus.speed;

      // Boundaries
      if(bus.x<0) bus.x=0;
      if(bus.y<0) bus.y=0;
      if(bus.x>canvas.width) bus.x=canvas.width;
      if(bus.y>canvas.height) bus.y=canvas.height;
    }

    function draw(){
      ctx.clearRect(0,0,canvas.width,canvas.height);
      // road
      ctx.fillStyle = "#555";
      ctx.fillRect(road.x-road.w/2, road.y-road.h/2, road.w, road.h);
      // bus
      ctx.save();
      ctx.translate(bus.x,bus.y);
      ctx.rotate(bus.angle);
      ctx.fillStyle = "yellow";
      ctx.fillRect(-40,-20,80,40);
      ctx.restore();
      // HUD
      ctx.fillStyle = "#fff";
      ctx.font = "20px Arial";
      ctx.fillText(`Speed: ${bus.speed.toFixed(1)}`, 20, 40);
      ctx.fillText(`Fuel: ${bus.fuel.toFixed(0)}%`, 20, 70);
      ctx.fillText(`Passengers: ${bus.passengers}`, 20, 100);
      ctx.fillText(`Doors: ${bus.doors?"Open":"Closed"}`, 20, 130);
    }

    function loop(){
      update();
      draw();
      requestAnimationFrame(loop);
    }
    loop();
  </script>
</body>
</html>
