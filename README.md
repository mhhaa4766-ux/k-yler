<!DOCTYPE html>
<html>
<head>
    <title>Anadolu Köyü v13 - Mod Menü & Sohbet Fix</title>
    <style>
        body { margin: 0; overflow: hidden; background: #87CEEB; font-family: sans-serif; }
        #overlay { position: absolute; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.8); color: white; display: flex; flex-direction: column; align-items: center; justify-content: center; z-index: 2000; cursor: pointer; }
        #ui { position: absolute; top: 10px; left: 10px; color: white; text-shadow: 2px 2px black; pointer-events: none; z-index: 10; }
        #admin-panel { position: absolute; top: 10px; right: 10px; background: rgba(0,0,0,0.8); padding: 10px; border-radius: 8px; color: white; z-index: 20; }
        #mod-menu { position: absolute; top: 80px; right: 10px; width: 180px; background: rgba(30,30,30,0.9); border: 2px solid #4CAF50; color: white; padding: 15px; display: none; z-index: 30; border-radius: 10px; }
        #chat-panel { position: absolute; bottom: 20px; left: 50%; transform: translateX(-50%); width: 400px; background: rgba(0,0,0,0.95); border: 3px solid #4CAF50; padding: 15px; display: none; z-index: 1500; color: #fff; border-radius: 15px; }
        #chat-hist { height: 100px; overflow-y: auto; margin-bottom: 10px; color: #0f0; border-bottom: 1px solid #444; }
        .mod-btn { background: #4CAF50; border: none; color: white; padding: 8px; width: 100%; cursor: pointer; margin-top: 5px; border-radius: 5px; }
        #cooldown { position: absolute; bottom: 150px; left: 50%; transform: translateX(-50%); color: #ff4444; font-size: 20px; font-weight: bold; display: none; }
    </style>
</head>
<body>
    <div id="overlay"><h1>BAŞLATMAK İÇİN TIKLA</h1><p>W,A,S,D: Yürü | Sol Tık: Kes | Sağ Tık: Konuş</p></div>
    <div id="ui"><h1>KÖY SİMÜLATÖRÜ v13</h1></div>
    
    <div id="admin-panel">
        <input type="password" id="admCode" placeholder="Şifre...">
        <button onclick="checkAdmin()">Giriş</button>
    </div>

    <div id="mod-menu">
        <h4>MOD MENÜ</h4>
        <button class="mod-btn" onclick="isFly = !isFly">UÇMA MODU</button>
        <button class="mod-btn" onclick="axeDmg = 10000; alert('Mega Balta!')">MEGA BALTA</button>
    </div>

    <div id="cooldown">BEKLE...</div>
    
    <div id="chat-panel">
        <div id="chat-hist"></div>
        <input type="text" id="chat-in" style="width:70%"><button onclick="sendMsg()">Sor</button>
        <button onclick="closeChat()">Kapat</button>
    </div>

    <script type="importmap"> { "imports": { "three": "https://unpkg.com/three@0.160.0/build/three.module.js" } } </script>
    <script type="module">
        import * as THREE from 'three';

        const scene = new THREE.Scene();
        scene.background = new THREE.Color(0x87CEEB);
        const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
        const renderer = new THREE.WebGLRenderer({ antialias: true });
        renderer.setSize(window.innerWidth, window.innerHeight);
        document.body.appendChild(renderer.domElement);

        const light = new THREE.HemisphereLight(0xffffff, 0x444444, 2);
        scene.add(light);

        const ground = new THREE.Mesh(new THREE.PlaneGeometry(500, 500), new THREE.MeshLambertMaterial({ color: 0x3d8c40 }));
        ground.rotation.x = -Math.PI / 2;
        scene.add(ground);

        window.axeDmg = 25; window.isFly = false; let isAdmin = false, canAttack = true;
        const trees = [], interactiveNPCs = [], keys = {};

        function createLabel(text) {
            const canvas = document.createElement('canvas');
            const ctx = canvas.getContext('2d');
            canvas.width = 128; canvas.height = 64;
            ctx.fillStyle = 'black'; ctx.fillRect(0,0,128,64);
            ctx.fillStyle = 'white'; ctx.font = 'bold 45px Arial'; ctx.textAlign = 'center';
            ctx.fillText(text, 64, 48);
            return new THREE.CanvasTexture(canvas);
        }

        function createTree(x, z) {
            const tree = new THREE.Group();
            const trunk = new THREE.Mesh(new THREE.BoxGeometry(2, 14, 2), new THREE.MeshLambertMaterial({ color: 0x5C4033 }));
            trunk.position.y = 7;
            const leaves = new THREE.Mesh(new THREE.ConeGeometry(7, 18, 8), new THREE.MeshLambertMaterial({ color: 0x143306 }));
            leaves.position.y = 18;
            const label = new THREE.Mesh(new THREE.PlaneGeometry(3.5, 1.8), new THREE.MeshBasicMaterial({ map: createLabel("100") }));
            label.position.set(0, 6, 1.5);
            tree.add(trunk, leaves, label);
            tree.position.set(x, 0, z);
            tree.userData = { hp: 100, label: label, falling: false };
            scene.add(tree); trees.push(tree);
        }

        function createNPC(x, y, z, color, name) {
            const npc = new THREE.Group();
            const body = new THREE.Mesh(new THREE.SphereGeometry(1.5, 12, 12), new THREE.MeshLambertMaterial({ color: color }));
            body.scale.set(1.4, 1.2, 1.6);
            const head = new THREE.Mesh(new THREE.BoxGeometry(1.5, 1.5, 1.5), new THREE.MeshLambertMaterial({ color: 0xffdbac }));
            head.position.y = 3;
            npc.add(body, head);
            npc.position.set(x, y, z);
            npc.userData = { isNPC: true, name: name };
            scene.add(npc); interactiveNPCs.push(npc);
            return npc;
        }

        function createHouse(x, z) {
            const house = new THREE.Group();
            const wallMat = new THREE.MeshLambertMaterial({ color: 0xf5f5dc, side: THREE.DoubleSide });
            const back = new THREE.Mesh(new THREE.PlaneGeometry(20, 15), wallMat); back.position.z = -10; back.position.y = 7.5;
            const left = new THREE.Mesh(new THREE.PlaneGeometry(20, 15), wallMat); left.rotation.y = Math.PI/2; left.position.x = -10; left.position.y = 7.5;
            const right = new THREE.Mesh(new THREE.PlaneGeometry(20, 15), wallMat); right.rotation.y = -Math.PI/2; right.position.x = 10; right.position.y = 7.5;
            const roof = new THREE.Mesh(new THREE.BoxGeometry(22, 1, 22), new THREE.MeshLambertMaterial({ color: 0x8b0000 })); roof.position.y = 15;
            house.add(back, left, right, roof);
            house.position.set(x, 0, z);
            scene.add(house);
            createNPC(x, 0.5, z - 3, 0xFF69B4, "Ayşe Teyze");
        }

        for(let i=0; i<4; i++) {
            const x = (i % 2 === 0 ? 50 : -50); const z = i * -60;
            createHouse(x, z);
            createNPC(x + (x>0?-15:15), 1.5, z + 8, 0x1565c0, "Mehmet Dayı");
            createTree(x, z - 25);
        }

        const axe = new THREE.Mesh(new THREE.BoxGeometry(0.2, 1.2, 0.2), new THREE.MeshLambertMaterial({color: 0x4e342e}));
        axe.position.set(0.7, -0.5, -1); axe.rotation.x = Math.PI/3; camera.add(axe); scene.add(camera);

        document.getElementById('overlay').addEventListener('click', () => { renderer.domElement.requestPointerLock(); document.getElementById('overlay').style.display = 'none'; });
        document.addEventListener('keydown', (e) => {
            keys[e.code] = true;
            if(e.code === 'Digit0' && isAdmin) document.getElementById('mod-menu').style.display = (document.getElementById('mod-menu').style.display==='none'?'block':'none');
        });
        document.addEventListener('keyup', (e) => keys[e.code] = false);

        document.addEventListener('mousemove', (e) => {
            if (document.pointerLockElement === renderer.domElement) {
                camera.rotation.y -= e.movementX * 0.002;
                camera.rotation.x = Math.max(-1.5, Math.min(1.5, camera.rotation.x - e.movementY * 0.002));
            }
        });

        const ray = new THREE.Raycaster();
        function handleInteract(isRight) {
            if (document.pointerLockElement !== renderer.domElement) return;
            ray.setFromCamera(new THREE.Vector2(0,0), camera);
            const hits = ray.intersectObjects(scene.children, true);
            if(hits.length > 0) {
                let obj = hits[0].object;
                while(obj.parent && !obj.userData.hp && !obj.userData.isNPC) obj = obj.parent;

                if(isRight && obj.userData.isNPC) {
                    document.exitPointerLock();
                    document.getElementById('chat-panel').style.display = 'block';
                    document.getElementById('chat-hist').innerHTML = `<b>${obj.userData.name}:</b> Buyur yeğenim?`;
                } else if(!isRight && obj.userData.hp > 0 && canAttack) {
                    canAttack = false; axe.rotation.x -= 1; document.getElementById('cooldown').style.display = 'block';
                    obj.userData.hp -= window.axeDmg;
                    obj.children[2].material.map = createLabel(Math.max(0, obj.userData.hp).toString());
                    if(obj.userData.hp <= 0) obj.userData.falling = true;
                    setTimeout(() => { axe.rotation.x += 1; canAttack = true; document.getElementById('cooldown').style.display = 'none'; }, 3000);
                }
            }
        }

        window.addEventListener('mousedown', (e) => { if(e.button===0) handleInteract(false); });
        window.addEventListener('contextmenu', (e) => { e.preventDefault(); handleInteract(true); });

        window.checkAdmin = () => { if(document.getElementById('admCode').value === "123123123") { isAdmin = true; document.getElementById('admin-panel').style.background='#4CAF50'; alert("Yetki Verildi! 0'a bas."); }};
        window.sendMsg = () => {
            const v = document.getElementById('chat-in').value.toLowerCase();
            const h = document.getElementById('chat-hist');
            h.innerHTML += `<br><b>Sen:</b> ${v}`;
            let r = "Anlamadım ama gel bi çay iç.";
            if(v.includes("selam")) r = "Aleyküm selam!";
            if(v.includes("börek")) r = "Teyzen açıyor taze taze.";
            setTimeout(() => { h.innerHTML += `<br><b>Cevap:</b> ${r}`; h.scrollTop = h.scrollHeight; }, 400);
            document.getElementById('chat-in').value = "";
        };
        window.closeChat = () => { document.getElementById('chat-panel').style.display = 'none'; renderer.domElement.requestPointerLock(); };

        camera.rotation.order = 'YXZ'; camera.position.set(0, 7, 20);

        function animate() {
            requestAnimationFrame(animate);
            if (document.pointerLockElement === renderer.domElement) {
                const s = 0.5;
                if(keys['KeyW']) camera.translateZ(-s); if(keys['KeyS']) camera.translateZ(s);
                if(keys['KeyA']) camera.translateX(-s); if(keys['KeyD']) camera.translateX(s);
            }
            if(!window.isFly) camera.position.y = 7;
            trees.forEach(t => {
                if(t.userData.falling) {
                    t.rotation.z += 0.05;
                    if(t.rotation.z > 1.5) { t.position.y -= 0.5; if(t.position.y < -20) scene.remove(t); }
                }
            });
            renderer.render(scene, camera);
        }
        animate();
    </script>
</body>
</html>
