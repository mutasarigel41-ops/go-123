<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no, maximum-scale=1.0">
    <title>NFS·100 · Ultimate 3D Racing</title>
    <link href="https://fonts.googleapis.com/css2?family=Teko:wght@400;600;700&family=Rajdhani:wght@500;600;700&display=swap" rel="stylesheet">
    <style>
        * {
            box-sizing: border-box;
            user-select: none;
            -webkit-user-select: none;
            -webkit-tap-highlight-color: transparent;
            margin: 0;
            padding: 0;
        }
        body {
            background: #000;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            font-family: 'Rajdhani', sans-serif;
            overflow: hidden;
            touch-action: none;
            color: #fff;
        }
        
        #gameUI {
            position: relative;
            width: 100%;
            max-width: 1400px;
            height: 100vh;
            max-height: 100vh;
            display: flex;
            flex-direction: column;
            background: #000;
        }

        #canvas-container {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: 1;
        }
        #canvas3d {
            width: 100%;
            height: 100%;
            display: block;
        }

        .vignette {
            position: absolute;
            inset: 0;
            pointer-events: none;
            background: radial-gradient(circle, transparent 40%, rgba(0,0,0,0.8) 100%);
            z-index: 2;
            transition: background 0.2s;
        }
        .vignette.damage {
            background: radial-gradient(circle, transparent 20%, rgba(255,0,0,0.8) 100%);
        }

        .top-hud {
            position: absolute;
            top: 20px;
            left: 20px;
            right: 20px;
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
            z-index: 10;
            pointer-events: none;
        }
        .level-box {
            background: rgba(10, 15, 30, 0.75);
            border: 1px solid rgba(255, 215, 0, 0.4);
            backdrop-filter: blur(12px);
            padding: 10px 25px;
            border-radius: 12px;
            box-shadow: 0 8px 32px rgba(0,0,0,0.5), inset 0 0 10px rgba(255,215,0,0.1);
            display: flex;
            flex-direction: column;
            align-items: center;
            transform: skewX(-5deg);
        }
        .level-box span {
            font-family: 'Teko', sans-serif;
            font-size: 2.2rem;
            line-height: 0.9;
            color: #ffd700;
            letter-spacing: 2px;
            text-shadow: 0 0 15px rgba(255, 215, 0, 0.6);
        }
        .level-box small {
            font-size: 0.8rem;
            color: #aabbcc;
            font-weight: 700;
            letter-spacing: 2px;
        }
        
        .right-hud {
            display: flex;
            flex-direction: column;
            align-items: flex-end;
            gap: 12px;
        }
        .stat-box {
            background: rgba(10, 15, 30, 0.75);
            border: 1px solid rgba(255, 255, 255, 0.15);
            backdrop-filter: blur(12px);
            padding: 8px 20px;
            border-radius: 10px;
            display: flex;
            align-items: center;
            gap: 12px;
            font-family: 'Teko', sans-serif;
            font-size: 1.6rem;
            box-shadow: 0 8px 32px rgba(0,0,0,0.5);
            transform: skewX(-5deg);
        }
        .stat-box.cash { color: #2ecc71; border-color: rgba(46, 204, 113, 0.4); text-shadow: 0 0 10px rgba(46, 204, 113, 0.4); }
        .stat-box.wins { color: #ffd700; border-color: rgba(255, 215, 0, 0.4); text-shadow: 0 0 10px rgba(255, 215, 0, 0.4); }

        .race-hud {
            position: absolute;
            top: 140px;
            left: 20px;
            right: 20px;
            display: flex;
            justify-content: space-between;
            z-index: 10;
            pointer-events: none;
            opacity: 0;
            transform: translateY(20px);
            transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
        }
        .race-hud.active { opacity: 1; transform: translateY(0); }
        
        .speed-indicator {
            background: linear-gradient(90deg, rgba(0,0,0,0.8) 0%, transparent 100%);
            border-left: 5px solid #00e5ff;
            padding: 15px 40px 15px 25px;
            border-radius: 0 20px 20px 0;
            backdrop-filter: blur(4px);
            box-shadow: 0 0 20px rgba(0,229,255,0.2);
        }
        .speed-indicator .val {
            font-family: 'Teko', sans-serif;
            font-size: 4rem;
            line-height: 0.8;
            color: #00e5ff;
            text-shadow: 0 0 20px rgba(0, 229, 255, 0.8);
        }
        .speed-indicator .unit {
            font-size: 0.9rem;
            color: #aabbcc;
            letter-spacing: 3px;
            font-weight: 700;
        }

        .progress-indicator {
            background: linear-gradient(-90deg, rgba(0,0,0,0.8) 0%, transparent 100%);
            border-right: 5px solid #ffd700;
            padding: 15px 25px 15px 40px;
            border-radius: 20px 0 0 20px;
            backdrop-filter: blur(4px);
            text-align: right;
            box-shadow: 0 0 20px rgba(255,215,0,0.2);
        }
        .progress-indicator .val {
            font-family: 'Teko', sans-serif;
            font-size: 4rem;
            line-height: 0.8;
            color: #ffd700;
            text-shadow: 0 0 20px rgba(255, 215, 0, 0.8);
        }
        .progress-indicator .pos {
            font-size: 1.4rem;
            color: #fff;
            font-weight: 700;
            margin-top: 5px;
            letter-spacing: 1px;
        }

        .touch-hint {
            position: absolute;
            bottom: 40px;
            left: 50%;
            transform: translateX(-50%);
            background: rgba(10, 15, 30, 0.85);
            border: 2px solid rgba(0, 229, 255, 0.5);
            padding: 15px 40px;
            border-radius: 60px;
            font-family: 'Teko', sans-serif;
            font-size: 1.8rem;
            letter-spacing: 2px;
            color: #fff;
            z-index: 10;
            pointer-events: none;
            transition: all 0.3s;
            box-shadow: 0 0 30px rgba(0, 229, 255, 0.3);
            display: flex;
            align-items: center;
            gap: 15px;
            backdrop-filter: blur(8px);
        }
        .touch-hint.racing {
            animation: pulse 1.5s infinite;
            border-color: #00e5ff;
            color: #00e5ff;
        }
        @keyframes pulse {
            0% { box-shadow: 0 0 0 0 rgba(0, 229, 255, 0.6); }
            70% { box-shadow: 0 0 0 20px rgba(0, 229, 255, 0); }
            100% { box-shadow: 0 0 0 0 rgba(0, 229, 255, 0); }
        }

        .bottom-panel {
            position: absolute;
            bottom: 0;
            left: 0;
            width: 100%;
            background: linear-gradient(to top, #05070a 30%, transparent);
            padding: 40px 30px 30px;
            display: flex;
            gap: 20px;
            z-index: 20;
            transform: translateY(0);
            transition: transform 0.5s cubic-bezier(0.175, 0.885, 0.32, 1.275);
        }
        .bottom-panel.hidden {
            transform: translateY(100%);
        }

        .garage {
            flex: 3;
            background: rgba(12, 18, 30, 0.85);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-top: 3px solid #ffd700;
            border-radius: 16px;
            padding: 20px;
            backdrop-filter: blur(20px);
            box-shadow: 0 20px 50px rgba(0,0,0,0.8);
            display: flex;
            flex-direction: column;
            gap: 15px;
        }
        .panel-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            font-size: 1.1rem;
            color: #aabbcc;
            font-weight: 700;
            letter-spacing: 2px;
            border-bottom: 1px solid rgba(255,255,255,0.1);
            padding-bottom: 10px;
        }
        
        .car-showcase {
            display: flex;
            align-items: center;
            justify-content: space-between;
            background: linear-gradient(90deg, rgba(0,0,0,0.4), rgba(255,215,0,0.05));
            border-radius: 12px;
            padding: 15px 20px;
            border-left: 4px solid #ffd700;
        }
        .car-name {
            font-family: 'Teko', sans-serif;
            font-size: 2.4rem;
            color: #fff;
            line-height: 1;
            text-shadow: 0 0 15px rgba(255,255,255,0.3);
        }
        .car-stats {
            display: flex;
            gap: 25px;
        }
        .stat-col {
            display: flex;
            flex-direction: column;
            align-items: flex-end;
        }
        .stat-col label {
            font-size: 0.8rem;
            color: #aabbcc;
            font-weight: 700;
            letter-spacing: 1px;
        }
        .stat-col val {
            font-family: 'Teko', sans-serif;
            font-size: 1.6rem;
            font-weight: 700;
            color: #2ecc71;
            line-height: 1;
        }

        .car-scroll {
            display: flex;
            gap: 12px;
            overflow-x: auto;
            padding-bottom: 10px;
            scrollbar-width: thin;
            scrollbar-color: #ffd700 rgba(255,255,255,0.1);
        }
        .car-scroll::-webkit-scrollbar { height: 6px; }
        .car-scroll::-webkit-scrollbar-track { background: rgba(255,255,255,0.05); border-radius: 3px; }
        .car-scroll::-webkit-scrollbar-thumb { background: #ffd700; border-radius: 3px; }
        
        .car-btn {
            flex: 0 0 auto;
            background: rgba(255,255,255,0.05);
            border: 1px solid rgba(255,255,255,0.1);
            padding: 10px 20px;
            border-radius: 8px;
            cursor: pointer;
            transition: all 0.2s;
            display: flex;
            flex-direction: column;
            align-items: flex-start;
            min-width: 140px;
        }
        .car-btn.selected {
            background: rgba(255, 215, 0, 0.15);
            border-color: #ffd700;
            box-shadow: 0 0 15px rgba(255, 215, 0, 0.3);
            transform: translateY(-2px);
        }
        .car-btn.owned {
            border-color: rgba(46, 204, 113, 0.4);
        }
        .car-btn .n {
            font-weight: 700;
            font-size: 1rem;
            color: #fff;
            margin-bottom: 4px;
        }
        .car-btn .p {
            font-size: 0.9rem;
            color: #ffd700;
            font-weight: 700;
        }
        .car-btn.owned .p {
            color: #2ecc71;
        }

        .controls {
            flex: 1;
            display: flex;
            flex-direction: column;
            gap: 15px;
            justify-content: flex-end;
        }
        
        .action-btn {
            background: linear-gradient(135deg, #ffd700, #f39c12);
            color: #000;
            border: none;
            padding: 20px;
            border-radius: 16px;
            font-family: 'Teko', sans-serif;
            font-size: 2.5rem;
            line-height: 1;
            font-weight: 700;
            letter-spacing: 2px;
            cursor: pointer;
            box-shadow: 0 8px 0 #b8860b, 0 15px 25px rgba(255,215,0,0.4);
            transition: all 0.1s;
            text-transform: uppercase;
            position: relative;
            overflow: hidden;
        }
        .action-btn::after {
            content: '';
            position: absolute;
            top: 0; left: -100%; width: 50%; height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.5), transparent);
            animation: shine 3s infinite;
        }
        @keyframes shine { 100% { left: 200%; } }
        
        .action-btn:active {
            transform: translateY(6px);
            box-shadow: 0 2px 0 #b8860b, 0 8px 15px rgba(255,215,0,0.4);
        }
        .action-btn:disabled {
            background: #222;
            color: #555;
            box-shadow: 0 8px 0 #111;
            cursor: not-allowed;
            transform: none;
            animation: none;
        }
        .action-btn:disabled::after { display: none; }

        .sub-controls {
            display: flex;
            gap: 12px;
        }
        .sub-btn {
            flex: 1;
            background: rgba(255,255,255,0.1);
            color: #fff;
            border: 1px solid rgba(255,255,255,0.2);
            padding: 15px;
            border-radius: 12px;
            font-family: 'Rajdhani', sans-serif;
            font-size: 1.2rem;
            font-weight: 700;
            cursor: pointer;
            transition: all 0.2s;
            text-transform: uppercase;
            letter-spacing: 1px;
        }
        .sub-btn:active { background: rgba(255,255,255,0.25); transform: scale(0.98); }
        .sub-btn:disabled { opacity: 0.3; cursor: not-allowed; }
        .sub-btn.primary { background: #2ecc71; color: #000; border: none; box-shadow: 0 4px 15px rgba(46,204,113,0.3); }
        .sub-btn.primary:disabled { background: #222; color: #555; box-shadow: none; }

        .toast {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%) scale(0.8);
            background: rgba(10, 15, 30, 0.95);
            border: 2px solid rgba(255,255,255,0.1);
            padding: 25px 50px;
            border-radius: 16px;
            font-family: 'Teko', sans-serif;
            font-size: 2.5rem;
            font-weight: 600;
            color: #fff;
            z-index: 100;
            opacity: 0;
            pointer-events: none;
            transition: all 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            text-align: center;
            backdrop-filter: blur(20px);
            box-shadow: 0 20px 50px rgba(0,0,0,0.9);
            letter-spacing: 2px;
            text-transform: uppercase;
        }
        .toast.show {
            opacity: 1;
            transform: translate(-50%, -50%) scale(1);
        }
        .toast.success { border-color: #2ecc71; color: #2ecc71; box-shadow: 0 0 40px rgba(46, 204, 113, 0.4); }
        .toast.error { border-color: #e74c3c; color: #e74c3c; box-shadow: 0 0 40px rgba(231, 76, 60, 0.4); }

        @media (max-width: 900px) {
            .bottom-panel { flex-direction: column; padding: 25px 15px 15px; }
            .garage { flex: none; padding: 15px; }
            .controls { flex: none; }
            .car-stats { display: none; }
            .speed-indicator .val { font-size: 3rem; }
            .progress-indicator .val { font-size: 3rem; }
            .race-hud { top: 100px; }
            .action-btn { font-size: 2rem; padding: 15px; }
            .toast { font-size: 1.8rem; padding: 15px 30px; }
            .level-box span { font-size: 1.8rem; }
        }
    </style>
</head>
<body>

<div id="gameUI">
    <div id="canvas-container">
        <canvas id="canvas3d"></canvas>
    </div>
    <div class="vignette" id="vignette"></div>

    <div class="top-hud">
        <div class="level-box">
            <span id="uiLevel">1 / 100</span>
            <small>LEVEL</small>
        </div>
        <div class="right-hud">
            <div class="stat-box cash">
                <span>💰</span> <span id="uiCash">5000</span>
            </div>
            <div class="stat-box wins">
                <span>🏆</span> <span id="uiWins">0</span>
            </div>
        </div>
    </div>

    <div class="race-hud" id="raceHud">
        <div class="speed-indicator">
            <div class="val" id="uiSpeed">0</div>
            <div class="unit">KM/H</div>
        </div>
        <div class="progress-indicator">
            <div class="val" id="uiProgress">0%</div>
            <div class="pos" id="uiPosition">P 1/9</div>
        </div>
    </div>

    <div class="touch-hint" id="touchHint">
        👆 HOLD TO ACCELERATE
    </div>

    <div class="bottom-panel" id="bottomPanel">
        <div class="garage">
            <div class="panel-header">
                <span>GARAGE</span>
                <span id="uiCarCount">1 / 100 CARS</span>
            </div>
            
            <div class="car-showcase">
                <div class="car-name" id="uiCarName">Starter</div>
                <div class="car-stats">
                    <div class="stat-col"><label>SPD</label><val id="uiCarSpd">160</val></div>
                    <div class="stat-col"><label>ACC</label><val id="uiCarAcc">5</val></div>
                    <div class="stat-col"><label>HND</label><val id="uiCarHnd">5</val></div>
                </div>
            </div>

            <div class="car-scroll" id="uiCarList"></div>
        </div>

        <div class="controls">
            <button class="action-btn" id="uiRaceBtn">START RACE</button>
            <div class="sub-controls">
                <button class="sub-btn" id="uiBuyBtn">BUY</button>
                <button class="sub-btn primary" id="uiNextBtn" disabled>NEXT LEVEL</button>
            </div>
        </div>
    </div>

    <div class="toast" id="toast"></div>
</div>

<script type="importmap">
{
    "imports": {
        "three": "https://unpkg.com/three@0.126.0/build/three.module.js"
    }
}
</script>

<script type="module">
    import * as THREE from 'three';

    const TOTAL_LEVELS = 100;
    const CARS = [];
    const baseCars = [
        { name: "Starter", price: 0, speed: 160, accel: 5, handling: 5 },
        { name: "Civic Type R", price: 500, speed: 190, accel: 7, handling: 7 },
        { name: "Golf GTI", price: 1200, speed: 210, accel: 8, handling: 8 },
        { name: "Mustang GT", price: 2500, speed: 235, accel: 9, handling: 7 },
        { name: "Supra MK4", price: 4000, speed: 255, accel: 10, handling: 9 },
        { name: "Skyline R34", price: 6000, speed: 270, accel: 11, handling: 10 },
        { name: "Corvette C8", price: 9000, speed: 290, accel: 12, handling: 10 },
        { name: "Porsche 911", price: 13000, speed: 305, accel: 13, handling: 12 },
        { name: "Audi R8", price: 18000, speed: 320, accel: 14, handling: 13 },
        { name: "Lamborghini Huracan", price: 25000, speed: 335, accel: 15, handling: 14 },
        { name: "Ferrari 488", price: 32000, speed: 345, accel: 16, handling: 15 },
        { name: "McLaren 720S", price: 40000, speed: 355, accel: 17, handling: 16 },
        { name: "Bugatti Veyron", price: 55000, speed: 370, accel: 18, handling: 14 },
        { name: "Koenigsegg Jesko", price: 75000, speed: 390, accel: 20, handling: 16 },
        { name: "Pagani Huayra", price: 95000, speed: 400, accel: 21, handling: 17 },
        { name: "Rimac Nevera", price: 120000, speed: 415, accel: 23, handling: 18 },
        { name: "Tesla Roadster", price: 150000, speed: 430, accel: 25, handling: 17 },
        { name: "Aspark Owl", price: 190000, speed: 445, accel: 26, handling: 19 },
        { name: "Devel Sixteen", price: 240000, speed: 460, accel: 28, handling: 18 },
        { name: "SSC Tuatara", price: 300000, speed: 475, accel: 30, handling: 20 }
    ];
    baseCars.forEach(c => CARS.push(c));
    while (CARS.length < TOTAL_LEVELS) {
        const idx = CARS.length;
        const baseSpeed = 475 + (idx - 19) * 6;
        const basePrice = 300000 + (idx - 19) * 50000;
        CARS.push({
            name: `HyperCar ${idx + 1}`,
            price: Math.round(basePrice / 1000) * 1000,
            speed: Math.min(900, baseSpeed),
            accel: 30 + Math.floor((idx - 19) * 1.0),
            handling: 20 + Math.floor((idx - 19) * 0.7)
        });
    }

    let state = {
        cash: 5000,
        level: 1,
        ownedCars: [0],
        selectedCar: 0,
        wins: 0,
        isRacing: false,
        raceComplete: false,
        playerSpeed: 0,      
        playerDist: 0,       
        playerLane: 0,       
        trackLength: 1000,
        opponents: [],
        obstacles: [],
        isTouching: false,
        touchStartX: 0,
    };

    const ui = {
        level: document.getElementById('uiLevel'),
        cash: document.getElementById('uiCash'),
        wins: document.getElementById('uiWins'),
        speed: document.getElementById('uiSpeed'),
        progress: document.getElementById('uiProgress'),
        position: document.getElementById('uiPosition'),
        carName: document.getElementById('uiCarName'),
        carSpd: document.getElementById('uiCarSpd'),
        carAcc: document.getElementById('uiCarAcc'),
        carHnd: document.getElementById('uiCarHnd'),
        carList: document.getElementById('uiCarList'),
        carCount: document.getElementById('uiCarCount'),
        raceBtn: document.getElementById('uiRaceBtn'),
        buyBtn: document.getElementById('uiBuyBtn'),
        nextBtn: document.getElementById('uiNextBtn'),
        raceHud: document.getElementById('raceHud'),
        bottomPanel: document.getElementById('bottomPanel'),
        touchHint: document.getElementById('touchHint'),
        toast: document.getElementById('toast'),
        vignette: document.getElementById('vignette')
    };

    const canvas = document.getElementById('canvas3d');
    const renderer = new THREE.WebGLRenderer({ canvas, antialias: true });
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    renderer.shadowMap.enabled = true;
    renderer.shadowMap.type = THREE.PCFSoftShadowMap;
    renderer.toneMapping = THREE.ACESFilmicToneMapping;
    renderer.toneMappingExposure = 1.2;

    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x87CEEB);
    scene.fog = new THREE.FogExp2(0x87CEEB, 0.003);

    const camera = new THREE.PerspectiveCamera(65, 1, 0.1, 1000);
    
    const hemiLight = new THREE.HemisphereLight(0xffffff, 0x444444, 0.8);
    hemiLight.position.set(0, 200, 0);
    scene.add(hemiLight);

    const dirLight = new THREE.DirectionalLight(0xfff5e0, 1.8);
    dirLight.position.set(100, 200, 100);
    dirLight.castShadow = true;
    dirLight.shadow.mapSize.width = 2048;
    dirLight.shadow.mapSize.height = 2048;
    dirLight.shadow.camera.left = -150;
    dirLight.shadow.camera.right = 150;
    dirLight.shadow.camera.top = 150;
    dirLight.shadow.camera.bottom = -150;
    dirLight.shadow.camera.far = 500;
    scene.add(dirLight);

    const trackWidth = 24; 
    const curvePoints = [];
    const TRACK_STEPS = 80;
    const SEGMENT_LENGTH = 25;
    state.trackLength = TRACK_STEPS * SEGMENT_LENGTH;

    for (let i = 0; i <= TRACK_STEPS; i++) {
        const z = -i * SEGMENT_LENGTH;
        const x = Math.sin(i * 0.25) * 35 + Math.sin(i * 0.08) * 15;
        curvePoints.push(new THREE.Vector3(x, 0, z));
    }
    const trackCurve = new THREE.CatmullRomCurve3(curvePoints);

    const roadGeom = new THREE.BufferGeometry();
    const positions = [];
    const uvs = [];
    const indices = [];
    const roadRes = 600;
    const halfWidth = trackWidth / 2;

    for (let i = 0; i <= roadRes; i++) {
        const t = i / roadRes;
        const pt = trackCurve.getPoint(t);
        const tangent = trackCurve.getTangent(t).normalize();
        const normal = new THREE.Vector3(-tangent.z, 0, tangent.x).normalize();
        
        const left = pt.clone().add(normal.clone().multiplyScalar(-halfWidth));
        const right = pt.clone().add(normal.clone().multiplyScalar(halfWidth));
        
        positions.push(left.x, 0, left.z);
        positions.push(right.x, 0, right.z);
        uvs.push(0, i * 0.5);
        uvs.push(1, i * 0.5);
        
        if (i < roadRes) {
            const base = i * 2;
            indices.push(base, base + 1, base + 2);
            indices.push(base + 1, base + 3, base + 2);
        }
    }
    roadGeom.setAttribute('position', new THREE.Float32BufferAttribute(positions, 3));
    roadGeom.setAttribute('uv', new THREE.Float32BufferAttribute(uvs, 2));
    roadGeom.setIndex(indices);
    roadGeom.computeVertexNormals();

    const roadMat = new THREE.MeshStandardMaterial({ color: 0x222222, roughness: 0.9, metalness: 0.1 });
    const roadMesh = new THREE.Mesh(roadGeom, roadMat);
    roadMesh.receiveShadow = true;
    scene.add(roadMesh);

    const lineMat = new THREE.MeshStandardMaterial({ color: 0xffffff, emissive: 0x444444 });
    for (let side = -1; side <= 1; side += 2) {
        const edgePos = [];
        const edgeIdx = [];
        for (let i = 0; i <= roadRes; i++) {
            const t = i / roadRes;
            const pt = trackCurve.getPoint(t);
            const tangent = trackCurve.getTangent(t).normalize();
            const normal = new THREE.Vector3(-tangent.z, 0, tangent.x).normalize();
            const offset = normal.clone().multiplyScalar(side * (halfWidth - 0.8));
            const p = pt.clone().add(offset);
            
            edgePos.push(p.x, 0.1, p.z);
            edgePos.push(p.x, 0.1, p.z - 1.0);
            
            if (i < roadRes) {
                const base = i * 2;
                edgeIdx.push(base, base + 1, base + 2);
                edgeIdx.push(base + 1, base + 3, base + 2);
            }
        }
        const g = new THREE.BufferGeometry();
        g.setAttribute('position', new THREE.Float32BufferAttribute(edgePos, 3));
        g.setIndex(edgeIdx);
        g.computeVertexNormals();
        scene.add(new THREE.Mesh(g, lineMat));
    }

    const dashMat = new THREE.MeshStandardMaterial({ color: 0xffd700, emissive: 0x553300 });
    for (let i = 0; i < roadRes; i += 6) {
        const t1 = i / roadRes;
        const t2 = (i + 3) / roadRes;
        const p1 = trackCurve.getPoint(t1);
        const p2 = trackCurve.getPoint(t2);
        const mid = p1.clone().lerp(p2, 0.5);
        const tan = trackCurve.getTangent(t1).normalize();
        
        const g = new THREE.BoxGeometry(0.6, 0.1, p1.distanceTo(p2) * 0.8);
        const m = new THREE.Mesh(g, dashMat);
        m.position.copy(mid);
        m.position.y = 0.12;
        m.quaternion.setFromUnitVectors(new THREE.Vector3(0,0,1), tan);
        scene.add(m);
    }

    const grassGeo = new THREE.PlaneGeometry(2000, 2000);
    const grassMat = new THREE.MeshStandardMaterial({ color: 0x3a7a3a, roughness: 1 });
    const grass = new THREE.Mesh(grassGeo, grassMat);
    grass.rotation.x = -Math.PI / 2;
    grass.position.y = -0.5;
    grass.receiveShadow = true;
    scene.add(grass);

    for (let i = 0; i < 50; i++) {
        const ang = Math.random() * Math.PI * 2;
        const dist = 400 + Math.random() * 300;
        const h = 100 + Math.random() * 150;
        const mGeo = new THREE.ConeGeometry(h * 0.9, h, 5);
        const mMat = new THREE.MeshStandardMaterial({ color: 0x2e5a3e, roughness: 1, flatShading: true });
        const mountain = new THREE.Mesh(mGeo, mMat);
        mountain.position.set(Math.cos(ang)*dist, h/2 - 10, Math.sin(ang)*dist - 300);
        mountain.rotation.y = Math.random();
        scene.add(mountain);
    }

    function addTree(x, z) {
        const grp = new THREE.Group();
        const trunkH = 6;
        const trunk = new THREE.Mesh(new THREE.CylinderGeometry(0.6, 0.9, trunkH, 6), new THREE.MeshStandardMaterial({ color: 0x4a3222 }));
        trunk.position.y = trunkH / 2;
        trunk.castShadow = true;
        trunk.receiveShadow = true;
        grp.add(trunk);

        const leafMat = new THREE.MeshStandardMaterial({ color: 0x1e6b3a, flatShading: true });
        for(let j=0; j<4; j++) {
            const size = 4.5 - j;
            const leaves = new THREE.Mesh(new THREE.ConeGeometry(size, size*1.5, 7), leafMat);
            leaves.position.y = trunkH + j * 2 - 1.5;
            leaves.castShadow = true;
            grp.add(leaves);
        }
        grp.position.set(x, 0, z);
        scene.add(grp);
    }

    for (let i = 0; i < 400; i++) {
        const t = Math.random();
        const pt = trackCurve.getPoint(t);
        const tan = trackCurve.getTangent(t).normalize();
        const norm = new THREE.Vector3(-tan.z, 0, tan.x).normalize();
        const side = Math.random() > 0.5 ? 1 : -1;
        const offset = halfWidth + 12 + Math.random() * 80;
        
        const tx = pt.x + norm.x * side * offset;
        const tz = pt.z + norm.z * side * offset;
        addTree(tx, tz);
    }

    const finPt = trackCurve.getPoint(1);
    const finTan = trackCurve.getTangent(1).normalize();
    const gate = new THREE.Group();
    const pMat = new THREE.MeshStandardMaterial({ color: 0xff0000, emissive: 0x440000 });
    const pilL = new THREE.Mesh(new THREE.BoxGeometry(2, 16, 2), pMat);
    pilL.position.set(-halfWidth - 2, 8, 0);
    pilL.castShadow = true;
    gate.add(pilL);
    const pilR = new THREE.Mesh(new THREE.BoxGeometry(2, 16, 2), pMat);
    pilR.position.set(halfWidth + 2, 8, 0);
    pilR.castShadow = true;
    gate.add(pilR);
    const bnn = new THREE.Mesh(new THREE.BoxGeometry(trackWidth+5, 3, 2), new THREE.MeshStandardMaterial({ color: 0xffffff, emissive: 0xaaaaaa }));
    bnn.position.set(0, 16, 0);
    gate.add(bnn);
    gate.position.copy(finPt);
    gate.quaternion.setFromUnitVectors(new THREE.Vector3(0,0,1), finTan);
    scene.add(gate);

    const coneMat = new THREE.MeshStandardMaterial({ color: 0xff5500, emissive: 0x331100 });
    const barMat = new THREE.MeshStandardMaterial({ color: 0xff0000, emissive: 0x440000 });
    const stripeMat = new THREE.MeshStandardMaterial({ color: 0xffffff });

    function createCone() {
        const grp = new THREE.Group();
        const base = new THREE.Mesh(new THREE.BoxGeometry(2, 0.2, 2), coneMat);
        base.position.y = 0.1;
        base.castShadow = true;
        grp.add(base);
        const c = new THREE.Mesh(new THREE.ConeGeometry(0.8, 2.5, 12), coneMat);
        c.position.y = 1.35;
        c.castShadow = true;
        grp.add(c);
        return grp;
    }

    function createBarrier() {
        const grp = new THREE.Group();
        const b = new THREE.Mesh(new THREE.BoxGeometry(6, 2, 1), barMat);
        b.position.y = 1;
        b.castShadow = true;
        grp.add(b);
        for(let i=-2; i<=2; i+=2) {
            const s = new THREE.Mesh(new THREE.BoxGeometry(1, 2.1, 1.1), stripeMat);
            s.position.set(i, 1, 0);
            grp.add(s);
        }
        return grp;
    }

    const conePool = [];
    const barrierPool = [];
    for(let i=0; i<25; i++) { const c = createCone(); c.visible = false; scene.add(c); conePool.push(c); }
    for(let i=0; i<15; i++) { const b = createBarrier(); b.visible = false; scene.add(b); barrierPool.push(b); }

    function createCar(color, isPlayer) {
        const car = new THREE.Group();
        const bodyMat = new THREE.MeshStandardMaterial({ color: color, metalness: 0.9, roughness: 0.1 });
        const body = new THREE.Mesh(new THREE.BoxGeometry(2.4, 0.8, 5), bodyMat);
        body.position.y = 0.8;
        body.castShadow = true;
        body.receiveShadow = true;
        car.add(body);

        const glassMat = new THREE.MeshStandardMaterial({ color: 0x050505, metalness: 1, roughness: 0 });
        const cabin = new THREE.Mesh(new THREE.BoxGeometry(2, 0.7, 2.2), glassMat);
        cabin.position.set(0, 1.55, -0.4);
        cabin.castShadow = true;
        car.add(cabin);

        const roof = new THREE.Mesh(new THREE.BoxGeometry(2.1, 0.1, 2.4), bodyMat);
        roof.position.set(0, 1.95, -0.4);
        car.add(roof);

        const wheelGeo = new THREE.CylinderGeometry(0.6, 0.6, 0.6, 16);
        const wheelMat = new THREE.MeshStandardMaterial({ color: 0x111111, roughness: 0.9 });
        const rimMat = new THREE.MeshStandardMaterial({ color: 0xcccccc, metalness: 1 });
        const wheelPos = [ [-1.3, 0.6, 1.6], [1.3, 0.6, 1.6], [-1.3, 0.6, -1.6], [1.3, 0.6, -1.6] ];
        wheelPos.forEach(p => {
            const w = new THREE.Mesh(wheelGeo, wheelMat);
            w.rotation.z = Math.PI / 2;
            w.position.set(p[0], p[1], p[2]);
            w.castShadow = true;
            car.add(w);
            const rim = new THREE.Mesh(new THREE.CylinderGeometry(0.35, 0.35, 0.65, 8), rimMat);
            rim.rotation.z = Math.PI / 2;
            rim.position.set(p[0], p[1], p[2]);
            car.add(rim);
        });

        const lightMat = new THREE.MeshStandardMaterial({ color: 0xffffff, emissive: 0xffd700, emissiveIntensity: 3 });
        const hl1 = new THREE.Mesh(new THREE.BoxGeometry(0.6, 0.2, 0.1), lightMat);
        hl1.position.set(-0.7, 0.9, 2.55); car.add(hl1);
        const hl2 = new THREE.Mesh(new THREE.BoxGeometry(0.6, 0.2, 0.1), lightMat);
        hl2.position.set(0.7, 0.9, 2.55); car.add(hl2);

        const tlMat = new THREE.MeshStandardMaterial({ color: 0xff0000, emissive: 0xff0000, emissiveIntensity: 4 });
        const tl1 = new THREE.Mesh(new THREE.BoxGeometry(0.8, 0.2, 0.1), tlMat);
        tl1.position.set(-0.7, 0.9, -2.55); car.add(tl1);
        const tl2 = new THREE.Mesh(new THREE.BoxGeometry(0.8, 0.2, 0.1), tlMat);
        tl2.position.set(0.7, 0.9, -2.55); car.add(tl2);

        if (isPlayer) {
            const spMat = new THREE.MeshStandardMaterial({ color: 0x111111 });
            const sp = new THREE.Mesh(new THREE.BoxGeometry(2.2, 0.1, 0.6), spMat);
            sp.position.set(0, 1.6, -2.4);
            car.add(sp);
            const spL = new THREE.Mesh(new THREE.BoxGeometry(0.1, 0.5, 0.2), spMat);
            spL.position.set(-1, 1.3, -2.4); car.add(spL);
            const spR = new THREE.Mesh(new THREE.BoxGeometry(0.1, 0.5, 0.2), spMat);
            spR.position.set(1, 1.3, -2.4); car.add(spR);
        }

        return car;
    }

    const playerMesh = createCar(0xffd700, true);
    scene.add(playerMesh);

    const oppColors = [0xff3333, 0x3333ff, 0x33ff33, 0xff33ff, 0x00ffff, 0xff8800, 0x8800ff, 0xffffff];
    const oppMeshes = [];
    for(let i=0; i<8; i++) {
        const m = createCar(oppColors[i], false);
        scene.add(m);
        oppMeshes.push(m);
    }

    function updateUI() {
        ui.level.innerText = `${state.level} / ${TOTAL_LEVELS}`;
        ui.cash.innerText = state.cash;
        ui.wins.innerText = state.wins;
        
        const car = CARS[state.selectedCar];
        ui.carName.innerText = car.name;
        ui.carSpd.innerText = car.speed;
        ui.carAcc.innerText = car.accel;
        ui.carHnd.innerText = car.handling;
        ui.carCount.innerText = `${state.ownedCars.length} / ${TOTAL_LEVELS}`;

        const owned = state.ownedCars.includes(state.selectedCar);
        ui.buyBtn.disabled = owned || state.cash < car.price || state.isRacing;
        ui.buyBtn.innerText = owned ? 'OWNED' : `BUY $${car.price}`;
        ui.buyBtn.style.color = owned ? '#2ecc71' : '#fff';

        ui.raceBtn.disabled = state.isRacing || state.raceComplete;
        ui.raceBtn.innerText = state.raceComplete ? 'FINISHED' : 'START RACE';
        ui.nextBtn.disabled = !state.raceComplete || state.level >= TOTAL_LEVELS;

        ui.carList.innerHTML = '';
        CARS.forEach((c, i) => {
            const isOwned = state.ownedCars.includes(i);
            const div = document.createElement('div');
            div.className = `car-btn ${state.selectedCar === i ? 'selected' : ''} ${isOwned ? 'owned' : ''}`;
            div.innerHTML = `<div class="n">${c.name}</div><div class="p">${isOwned ? 'OWNED' : '$' + c.price}</div>`;
            div.onclick = () => {
                if(state.isRacing) return;
                state.selectedCar = i;
                updateUI();
            };
            ui.carList.appendChild(div);
        });
    }

    function showToast(msg, type = '') {
        ui.toast.innerText = msg;
        ui.toast.className = `toast show ${type}`;
        setTimeout(() => { ui.toast.className = 'toast'; }, 3000);
    }

    const handleDown = (e) => {
        if(state.isRacing) {
            state.isTouching = true;
            ui.touchHint.classList.add('racing');
            const clientX = e.touches ? e.touches[0].clientX : e.clientX;
            state.touchStartX = clientX;
        }
    };
    const handleMove = (e) => {
        if(state.isRacing && state.isTouching) {
            const clientX = e.touches ? e.touches[0].clientX : e.clientX;
            const diffX = clientX - state.touchStartX;
            state.playerLane = Math.max(-1, Math.min(1, state.playerLane + diffX * 0.006));
            state.touchStartX = clientX;
        }
    };
    const handleUp = () => {
        state.isTouching = false;
        ui.touchHint.classList.remove('racing');
    };

    const container = document.getElementById('canvas-container');
    container.addEventListener('touchstart', (e) => { e.preventDefault(); handleDown(e); }, {passive:false});
    container.addEventListener('touchmove', (e) => { e.preventDefault(); handleMove(e); }, {passive:false});
    container.addEventListener('touchend', (e) => { e.preventDefault(); handleUp(); }, {passive:false});
    container.addEventListener('mousedown', handleDown);
    container.addEventListener('mousemove', handleMove);
    container.addEventListener('mouseup', handleUp);
    container.addEventListener('mouseleave', handleUp);

    window.addEventListener('keydown', (e) => {
        if(e.key === 'ArrowLeft' || e.key === 'a') state.playerLane = Math.max(-1, state.playerLane - 0.1);
        if(e.key === 'ArrowRight' || e.key === 'd') state.playerLane = Math.min(1, state.playerLane + 0.1);
        if(e.key === ' ' && state.isRacing) { state.isTouching = true; ui.touchHint.classList.add('racing'); }
    });
    window.addEventListener('keyup', (e) => {
        if(e.key === ' ') handleUp();
    });

    function startRace() {
        if (state.isRacing || state.raceComplete) return;
        
        state.isRacing = true;
        state.raceComplete = false;
        state.playerSpeed = 0;
        state.playerDist = 0;
        state.playerLane = 0;
        state.isTouching = false;
        
        const startPt = trackCurve.getPoint(0);
        const startTan = trackCurve.getTangent(0).normalize();
        playerMesh.position.copy(startPt);
        playerMesh.position.y = 0.3;
        playerMesh.quaternion.setFromUnitVectors(new THREE.Vector3(0,0,1), startTan);

        state.opponents = [];
        for (let i = 0; i < 8; i++) {
            const laneOffset = (i - 3.5) * 3.0;
            const startT = Math.max(0, 0.002 * (i - 3));
            const pt = trackCurve.getPoint(startT);
            const tan = trackCurve.getTangent(startT).normalize();
            const norm = new THREE.Vector3(-tan.z, 0, tan.x).normalize();
            
            oppMeshes[i].position.copy(pt).add(norm.multiplyScalar(laneOffset));
            oppMeshes[i].position.y = 0.3;
            oppMeshes[i].quaternion.setFromUnitVectors(new THREE.Vector3(0,0,1), tan);
            oppMeshes[i].visible = true;

            const baseSpd = 0.55 + (state.level * 0.004) + (Math.random() * 0.05);
            state.opponents.push({
                mesh: oppMeshes[i],
                dist: startT * state.trackLength,
                speed: 0,
                maxSpd: Math.min(1.0, baseSpd),
                laneOffset: laneOffset,
                finished: false,
                hitCooldown: 0 
            });
        }

        state.obstacles = [];
        conePool.forEach(c => c.visible = false);
        barrierPool.forEach(b => b.visible = false);
        
        let coneIdx = 0;
        let barIdx = 0;
        
        for(let i=0; i<40; i++) {
            const t = 0.05 + Math.random() * 0.9; 
            const dist = t * state.trackLength;
            const lane = (Math.random() * 2) - 1; 
            
            let mesh, type;
            if (Math.random() > 0.4 && coneIdx < conePool.length) {
                mesh = conePool[coneIdx++]; type = 'cone';
            } else if (barIdx < barrierPool.length) {
                mesh = barrierPool[barIdx++]; type = 'barrier';
            } else continue;

            mesh.visible = true;
            state.obstacles.push({ mesh, dist, lane, type, hit: false, hitByOpp: [] });
        }

        ui.bottomPanel.classList.add('hidden');
        ui.raceHud.classList.add('active');
        ui.touchHint.style.display = 'flex';
        ui.touchHint.innerText = '👆 HOLD TO ACCELERATE & DRAG TO STEER';
        updateUI();
    }

    function finishRace(won) {
        state.isRacing = false;
        state.raceComplete = won;
        ui.touchHint.style.display = 'none';
        ui.touchHint.classList.remove('racing');
        ui.raceHud.classList.remove('active');
        ui.bottomPanel.classList.remove('hidden');

        if (won) {
            const reward = 800 + (state.level * 200);
            state.cash += reward;
            state.wins++;
            state.level++;
            showToast(`🏆 1ST PLACE! +$${reward}`, 'success');
        } else {
            showToast('❌ YOU CRASHED OR LOST. TRY AGAIN!', 'error');
        }
        updateUI();
    }

    const clock = new THREE.Clock();
    const camTargetPos = new THREE.Vector3();
    const camLookAt = new THREE.Vector3();
    const currentCamPos = new THREE.Vector3(0, 20, 40);

    function animate() {
        requestAnimationFrame(animate);
        const dt = Math.min(0.05, clock.getDelta());

        if (state.isRacing) {
            const carData = CARS[state.selectedCar];
            
            if (state.isTouching) {
                const targetSpd = carData.speed / 450; 
                const accelRate = 0.25 + (carData.accel * 0.025);
                state.playerSpeed = Math.min(targetSpd, state.playerSpeed + accelRate * dt);
            } else {
                state.playerSpeed = Math.max(0, state.playerSpeed - 0.35 * dt);
            }

            state.playerDist += state.playerSpeed * 80 * dt;
            state.playerDist = Math.min(state.playerDist, state.trackLength);
            
            const pT = state.playerDist / state.trackLength;
            const pPt = trackCurve.getPoint(pT);
            const pTan = trackCurve.getTangent(pT).normalize();
            const pNorm = new THREE.Vector3(-pTan.z, 0, pTan.x).normalize();
            
            const laneOffset = state.playerLane * (halfWidth - 3);
            const pPos = pPt.clone().add(pNorm.clone().multiplyScalar(laneOffset));
            
            playerMesh.position.lerp(new THREE.Vector3(pPos.x, 0.3, pPos.z), 0.5);
            
            const targetQuat = new THREE.Quaternion().setFromUnitVectors(new THREE.Vector3(0,0,1), pTan);
            const tiltQuat = new THREE.Quaternion().setFromAxisAngle(new THREE.Vector3(0,0,1), -state.playerLane * 0.25);
            targetQuat.multiply(tiltQuat);
            playerMesh.quaternion.slerp(targetQuat, 0.3);
            
            playerMesh.children.forEach((c, idx) => {
                if (idx >= 3 && idx <= 10) c.rotation.x += state.playerSpeed * 25 * dt;
            });

            let crashed = false;
            state.obstacles.forEach(obs => {
                const oT = obs.dist / state.trackLength;
                const oPt = trackCurve.getPoint(oT);
                const oTan = trackCurve.getTangent(oT).normalize();
                const oNorm = new THREE.Vector3(-oTan.z, 0, oTan.x).normalize();
                const oLaneOffset = obs.lane * (halfWidth - 3);
                const oPos = oPt.clone().add(oNorm.clone().multiplyScalar(oLaneOffset));
                
                obs.mesh.position.copy(oPos);
                obs.mesh.quaternion.setFromUnitVectors(new THREE.Vector3(0,0,1), oTan);

                if (!obs.hit) {
                    const distDiff = Math.abs(obs.dist - state.playerDist);
                    if (distDiff < 5) {
                        const laneDiff = Math.abs(obs.lane - state.playerLane);
                        const threshold = obs.type === 'barrier' ? 0.35 : 0.2;
                        if (laneDiff < threshold) {
                            obs.hit = true;
                            crashed = true;
                            obs.mesh.rotation.x += Math.PI;
                            obs.mesh.position.y = 2;
                        }
                    }
                }

                state.opponents.forEach((opp, oppIdx) => {
                    if (opp.finished || obs.hitByOpp.includes(oppIdx)) return;
                    
                    const oppLane = (opp.laneOffset / (halfWidth - 3));
                    const distDiff = Math.abs(obs.dist - opp.dist);
                    
                    if (distDiff < 5) {
                        const laneDiff = Math.abs(obs.lane - oppLane);
                        const threshold = obs.type === 'barrier' ? 0.35 : 0.2;
                        
                        if (laneDiff < threshold) {
                            opp.speed *= 0.3;
                            opp.hitCooldown = 1.0;
                            obs.hitByOpp.push(oppIdx);
                            opp.mesh.rotation.z = (Math.random() - 0.5) * 0.5;
                        }
                    }
                });
            });

            if (crashed) {
                state.playerSpeed *= 0.3;
                ui.vignette.classList.add('damage');
                setTimeout(() => { ui.vignette.classList.remove('damage'); }, 250);
            }

            let playerRank = 1;
            let oppFinishedCount = 0;

            state.opponents.forEach((opp, i) => {
                if (opp.finished) { oppFinishedCount++; return; }

                if (opp.hitCooldown > 0) {
                    opp.hitCooldown -= dt;
                } else {
                    opp.speed = Math.min(opp.maxSpd, opp.speed + 0.2 * dt);
                }

                opp.dist += opp.speed * 80 * dt;

                if (opp.dist >= state.trackLength) {
                    opp.finished = true;
                    oppFinishedCount++;
                } else if (opp.dist > state.playerDist) {
                    playerRank++;
                }

                const oT = Math.min(1, opp.dist / state.trackLength);
                const oPt = trackCurve.getPoint(oT);
                const oTan = trackCurve.getTangent(oT).normalize();
                const oNorm = new THREE.Vector3(-oTan.z, 0, oTan.x).normalize();
                
                const oWobble = Math.sin(performance.now() * 0.001 + i) * 1.2;
                const oPos = oPt.clone().add(oNorm.clone().multiplyScalar(opp.laneOffset + oWobble));

                opp.mesh.position.lerp(new THREE.Vector3(oPos.x, 0.3, oPos.z), 0.5);
                opp.mesh.rotation.z += (0 - opp.mesh.rotation.z) * 0.1;

                const qTarget = new THREE.Quaternion().setFromUnitVectors(new THREE.Vector3(0,0,1), oTan);
                opp.mesh.quaternion.slerp(qTarget, 0.5);
                
                opp.mesh.children.forEach((c, idx) => {
                    if (idx >= 3 && idx <= 10) c.rotation.x += opp.speed * 25 * dt;
                });
            });

            ui.speed.innerText = Math.round(state.playerSpeed * carData.speed);
            ui.progress.innerText = Math.floor(pT * 100) + '%';
            ui.position.innerText = `P ${playerRank}/9`;

            if (state.playerDist >= state.trackLength) {
                finishRace(playerRank <= 3);
            } else if (oppFinishedCount >= 8) {
                finishRace(false);
            }

            const backDist = 22;
            const upDist = 10;
            const lookT = Math.min(1, pT + 0.04);
            const lookPt = trackCurve.getPoint(lookT);
            
            camTargetPos.copy(pPt).sub(pTan.clone().multiplyScalar(backDist));
            camTargetPos.y = upDist;
            
            currentCamPos.lerp(camTargetPos, 0.06);
            camera.position.copy(currentCamPos);
            
            camLookAt.lerp(new THREE.Vector3(lookPt.x, 1, lookPt.z), 0.12);
            camera.lookAt(camLookAt);

            const targetFov = 65 + (state.playerSpeed * 20);
            camera.fov += (targetFov - camera.fov) * 0.05;
            camera.updateProjectionMatrix();

        } else {
            const time = performance.now() * 0.0004;
            camera.position.x = Math.sin(time) * 30;
            camera.position.z = 30 + Math.cos(time) * 30;
            camera.position.y = 15;
            camera.lookAt(0, 0, 0);
            camera.fov += (60 - camera.fov) * 0.05;
            camera.updateProjectionMatrix();
        }

        renderer.render(scene, camera);
    }

    function resize() {
        const w = window.innerWidth;
        const h = window.innerHeight;
        renderer.setSize(w, h);
        camera.aspect = w / h;
        camera.updateProjectionMatrix();
    }
    window.addEventListener('resize', resize);
    resize();

    ui.raceBtn.onclick = startRace;
    ui.buyBtn.onclick = () => {
        const car = CARS[state.selectedCar];
        if (state.cash >= car.price && !state.ownedCars.includes(state.selectedCar)) {
            state.cash -= car.price;
            state.ownedCars.push(state.selectedCar);
            showToast(`Bought ${car.name}!`, 'success');
            updateUI();
        }
    };
    ui.nextBtn.onclick = () => {
        state.raceComplete = false;
        updateUI();
        showToast(`Level ${state.level} Ready!`);
    };

    updateUI();
    animate();

</script>
</body>
</html>