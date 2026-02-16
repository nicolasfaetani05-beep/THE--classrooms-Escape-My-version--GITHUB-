<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>The Classrooms - Stream Mode</title>
    <style>
        body { margin: 0; overflow: hidden; background: #000; font-family: sans-serif; color: white; touch-action: none; }
        #start-screen { position: fixed; inset: 0; background: #000; display: flex; flex-direction: column; align-items: center; justify-content: center; z-index: 1000; cursor: pointer; }
        #facecam { position: absolute; top: 10px; right: 10px; width: 130px; height: 100px; border: 2px solid #fff; z-index: 500; background: #000; transform: scaleX(-1); border-radius: 5px; }
        #chat { position: absolute; bottom: 120px; left: 10px; width: 220px; height: 200px; background: rgba(0,0,0,0.5); display: flex; flex-direction: column-reverse; padding: 10px; font-size: 13px; pointer-events: none; border-radius: 5px; }
        #mic-hud { position: absolute; top: 10px; left: 10px; width: 120px; height: 8px; border: 1px solid #0f0; }
        #mic-fill { height: 100%; width: 0%; background: #0f0; }
        #donation { position: absolute; top: 30%; left: 50%; transform: translate(-50%, -50%); color: gold; font-size: 25px; font-weight: bold; display: none; text-shadow: 2px 2px #000; z-index: 600; }
        #controls { position: absolute; inset: 0; display: flex; z-index: 10; }
        #m-zone { width: 50%; } #l-zone { width: 50%; }
    </style>
</head>
<body>

    <div id="start-screen" onclick="initGame()">
        <h1>CLICK PARA JUGAR</h1>
        <p style="color: grey;">(Modo Live + Sensores)</p>
    </div>
    <video id="facecam" autoplay playsinline></video>
    <div id="chat"></div>
    <div id="mic-hud"><div id="mic-fill"></div></div>
    <div id="donation">SOME DONATEDS  1.000.000.000 ARS!!! 💰</div>
    <div id="controls"><div id="m-zone"></div><div id="l-zone"></div></div>

    <script type="importmap"> { "imports": { "three": "https://unpkg.com/three@0.160.0/build/three.module.js" } } </script>

    <script type="module">
        import * as THREE from 'three';

        let scene, camera, renderer, wyrm, analyser, dataArray;
        let moving = false, agro = false;

        window.initGame = async () => {
            document.getElementById('start-screen').style.display = 'none';
            try {
                const s = await navigator.mediaDevices.getUserMedia({ video: true, audio: true });
                document.getElementById('facecam').srcObject = s;
                const ctx = new AudioContext();
                const src = ctx.createMediaStreamSource(s);
                analyser = ctx.createAnalyser();
                src.connect(analyser);
                dataArray = new Uint8Array(analyser.frequencyBinCount);
            } catch(e) { console.log("Permisos de cámara/micro necesarios para el Modo Live."); }

            setup3D();
            runBots();
        };

        function setup3D() {
            scene = new THREE.Scene();
            camera = new THREE.PerspectiveCamera(75, window.innerWidth/window.innerHeight, 0.1, 1000);
            renderer = new THREE.WebGLRenderer({ antialias: true });
            renderer.setSize(window.innerWidth, window.innerHeight);
            document.body.appendChild(renderer.domElement);

            // SUPER LIGHT
            const light = new THREE.SpotLight(0xffffff, 800, 50, 0.4, 0.5, 1);
            camera.add(light);
            light.target.position.set(0, 0, -1);
            camera.add(light.target);
            scene.add(camera);

            // WATER
            const water = new THREE.Mesh(new THREE.PlaneGeometry(200,200), new THREE.MeshStandardMaterial({color:0x050505, metalness:1, roughness:0.02}));
            water.rotation.x = -Math.PI/2;
            scene.add(water);

            // WALLS
            for(let i=0; i<55; i++) {
                const w = new THREE.Mesh(new THREE.BoxGeometry(2,6,12), new THREE.MeshStandardMaterial({color:0x555544}));
                w.position.set(Math.random()*100-50, 3, Math.random()*100-50);
                scene.add(w);
            }

            // ENTITY (MOMO)
            const loader = new THREE.TextureLoader();
            wyrm = new THREE.Sprite(new THREE.SpriteMaterial({ map: loader.load('Momo_wyrm.webp') }));
            wyrm.scale.set(5,4,1);
            wyrm.position.set(0, 2, -15);
            scene.add(wyrm);

            const bg = new Audio('1771264519246Converted.mp3');
            bg.loop = true; bg.play();
            loop();
        }

        function runBots() {
            const bots = ["User12", "ChloeFan", "Noob", "Streamer99", "Santi_Ar"];
            const msgs = ["Says hello👋", "Lol You are dead", "Noob!", "you are so pro", "I'm new", "CUIDADO ATRÁS"];
            setInterval(() => {
                const d = document.createElement('div');
                d.innerHTML = `<b>${bots[Math.floor(Math.random()*bots.length)]}:</b> ${msgs[Math.floor(Math.random()*msgs.length)]}`;
                document.getElementById('chat').prepend(d);
                
                if(Math.random() < 0.2) {
                    new Audio(Math.random() > 0.5 ? 'Movistar Sonido muy bajo_1.mp3' : 'chloe présteme un ratico Arfffff.mp3').play();
                    agro = true;
                }
                if(Math.random() < 0.05) {
                    document.getElementById('donation').style.display = 'block';
                    setTimeout(()=> document.getElementById('donation').style.display='none', 3500);
                }
            }, 3000);
        }

        document.getElementById('m-zone').ontouchstart = () => moving = true;
        document.getElementById('m-zone').ontouchend = () => moving = false;
        let lx = 0;
        document.getElementById('l-zone').ontouchstart = e => lx = e.touches[0].pageX;
        document.getElementById('l-zone').ontouchmove = e => {
            camera.rotation.y -= (e.touches[0].pageX - lx) * 0.01;
            lx = e.touches[0].pageX;
        };

        function loop() {
            requestAnimationFrame(loop);
            if (analyser) {
                analyser.getByteFrequencyData(dataArray);
                let v = dataArray.reduce((a,b)=>a+b)/dataArray.length;
                document.getElementById('mic-fill').style.width = v*5 + "%";
                if(v > 15) agro = true;
            }
            if(moving) camera.translateZ(-0.15);
            if(agro) {
                wyrm.lookAt(camera.position.x, 2, camera.position.z);
                wyrm.position.addScaledVector(new THREE.Vector3().subVectors(camera.position, wyrm.position).normalize(), 0.12);
            }
            renderer.render(scene, camera);
        }
    </script>
</body>
</html>
