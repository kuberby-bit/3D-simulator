# 3D-simulator
교통약자 시뮬레이터

<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>3D 도시 횡단보도</title>
  <style>
    html, body {
      margin: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      background: #87c9ff;
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
    }
    #ui {
      position: fixed;
      top: 12px;
      left: 12px;
      z-index: 10;
      color: white;
      background: rgba(0, 0, 0, 0.35);
      padding: 10px 12px;
      border-radius: 10px;
      backdrop-filter: blur(4px);
      line-height: 1.5;
      font-size: 14px;
      user-select: none;
    }
    #posBox {
      position: fixed;
      top: 12px;
      right: 12px;
      z-index: 10;
      color: white;
      background: rgba(0, 0, 0, 0.35);
      padding: 10px 12px;
      border-radius: 10px;
      backdrop-filter: blur(4px);
      line-height: 1.5;
      font-size: 14px;
      user-select: none;
      min-width: 150px;
      text-align: left;
    }
    #crosshair {
      position: fixed;
      left: 50%;
      top: 50%;
      width: 10px;
      height: 10px;
      transform: translate(-50%, -50%);
      pointer-events: none;
      z-index: 10;
    }
    #crosshair::before, #crosshair::after {
      content: "";
      position: absolute;
      background: rgba(255,255,255,0.9);
      border-radius: 1px;
    }
    #crosshair::before {
      width: 10px;
      height: 2px;
      left: 0;
      top: 4px;
    }
    #crosshair::after {
      width: 2px;
      height: 10px;
      left: 4px;
      top: 0;
    }
    canvas {
      display: block;
    }
  </style>
</head>
<body>
  <div id="ui">
    <div><b>조작</b>: WASD 이동</div>
    <div>마우스로 시점 회전</div>
    <div>클릭하면 포인터 락 활성화</div>
  </div>
  <div id="posBox">
    <div><b>현재 위치</b></div>
    <div>X: <span id="posX">0.00</span></div>
    <div>Y: <span id="posY">0.00</span></div>
    <div>Z: <span id="posZ">0.00</span></div>
  </div>
  <div id="crosshair"></div>

  <script type="importmap">
  {
    "imports": {
      "three": "https://unpkg.com/three@0.160.0/build/three.module.js",
      "three/addons/": "https://unpkg.com/three@0.160.0/examples/jsm/"
    }
  }
  </script>

  <script type="module">
    import * as THREE from "three";
    import { PointerLockControls } from "three/addons/controls/PointerLockControls.js";

    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x87c9ff);
    scene.fog = new THREE.Fog(0x87c9ff, 30, 180);

    const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
    camera.position.set(10, 1.7, 1.5);
    camera.rotation.y = Math.PI / 2;

    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(window.devicePixelRatio);
    document.body.appendChild(renderer.domElement);

    const controls = new PointerLockControls(camera, document.body);
    document.body.addEventListener("click", () => controls.lock());
    scene.add(controls.object);

    scene.add(new THREE.AmbientLight(0xffffff, 1.2));

    const sun = new THREE.DirectionalLight(0xffffff, 1.5);
    sun.position.set(-20, 30, 10);
    scene.add(sun);

    const roadY = 0.01;
    const sidewalkHeight = 0.18;
    const playerEyeHeight = 1.7;

    const posXEl = document.getElementById("posX");
    const posYEl = document.getElementById("posY");
    const posZEl = document.getElementById("posZ");

    const ground = new THREE.Mesh(
      new THREE.PlaneGeometry(400, 400),
      new THREE.MeshStandardMaterial({ color: 0x5fa35f })
    );
    ground.rotation.x = -Math.PI / 2;
    scene.add(ground);

    const road = new THREE.Mesh(
      new THREE.PlaneGeometry(14, 80),
      new THREE.MeshStandardMaterial({ color: 0x2b2b2b, roughness: 1 })
    );
    road.rotation.x = -Math.PI / 2;
    road.position.y = roadY;
    scene.add(road);

    const laneMat = new THREE.MeshStandardMaterial({ color: 0xf4d03f });
    for (let z = -34; z <= 34; z += 6) {
      const dash = new THREE.Mesh(new THREE.BoxGeometry(0.3, 0.02, 3), laneMat);
      dash.position.set(0, roadY + 0.02, z);
      scene.add(dash);
    }

    const crossMat = new THREE.MeshStandardMaterial({ color: 0xf2f2f2 });
    for (let x = -5; x <= 5; x += 1.8) {
      const stripe = new THREE.Mesh(new THREE.BoxGeometry(1.1, 0.02, 8), crossMat);
      stripe.position.set(x, roadY + 0.021, 0);
      scene.add(stripe);
    }

    const curbMat = new THREE.MeshStandardMaterial({ color: 0xcfcfcf });
    const curb1 = new THREE.Mesh(new THREE.BoxGeometry(0.7, sidewalkHeight, 80), curbMat);
    curb1.position.set(-7.35, sidewalkHeight / 2 + roadY, 0);
    scene.add(curb1);

    const curb2 = new THREE.Mesh(new THREE.BoxGeometry(0.7, sidewalkHeight, 80), curbMat);
    curb2.position.set(7.35, sidewalkHeight / 2 + roadY, 0);
    scene.add(curb2);

    const sidewalkMat = new THREE.MeshStandardMaterial({ color: 0x9aa0a6 });
    const leftSidewalk = new THREE.Mesh(new THREE.BoxGeometry(10, 0.5, 80), sidewalkMat);
    leftSidewalk.position.set(-12, sidewalkHeight + 0.25 + roadY, 0);
    scene.add(leftSidewalk);

    const rightSidewalk = new THREE.Mesh(new THREE.BoxGeometry(10, 0.5, 80), sidewalkMat);
    rightSidewalk.position.set(12, sidewalkHeight + 0.25 + roadY, 0);
    scene.add(rightSidewalk);

    function createWindowsForBuilding(building, width, height, depth) {
      const windows = new THREE.Group();
      const windowMat = new THREE.MeshStandardMaterial({
        color: 0x8fd3ff,
        emissive: 0x4aaef0,
        emissiveIntensity: 0.25,
        transparent: true,
        opacity: 0.95
      });

      const cols = 3;
      const rows = Math.max(2, Math.floor(height / 3.5));
      const windowW = 1.0;
      const windowH = 0.9;
      const xStep = width / (cols + 1);
      const yStep = height / (rows + 1);

      for (let r = 0; r < rows; r++) {
        for (let c = 0; c < cols; c++) {
          const win = new THREE.Mesh(new THREE.BoxGeometry(windowW, windowH, 0.06), windowMat);
          const localX = -width / 2 + xStep * (c + 1);
          const localY = -height / 2 + yStep * (r + 1);
          const localZ = depth / 2 + 0.04;
          win.position.set(localX, localY, localZ);
          windows.add(win);
        }
      }

      building.add(windows);
    }

    const buildingColors = [0x111111, 0x777777, 0xf2f2f2, 0x7a4a2a];
    const buildingMaterials = new Map();

    function getBuildingMaterial(color) {
      if (!buildingMaterials.has(color)) {
        buildingMaterials.set(color, new THREE.MeshStandardMaterial({ color }));
      }
      return buildingMaterials.get(color);
    }

    function addBuilding(x, z, w, h, d, color, backSide = false) {
      const b = new THREE.Mesh(
        new THREE.BoxGeometry(w, h, d),
        getBuildingMaterial(color)
      );
      b.position.set(x, h / 2 + roadY, z);
      b.rotation.y = backSide ? Math.PI * 1.5 : Math.PI / 2;
      scene.add(b);
      createWindowsForBuilding(b, w, h, d);
      return b;
    }

    for (let i = 0; i < 8; i++) {
      const z = -35 + i * 10;
      const color1 = buildingColors[i % buildingColors.length];
      const color2 = buildingColors[(i + 2) % buildingColors.length];
      addBuilding(-25, z, 8, 8 + (i % 3) * 4, 8, color1, false);
      addBuilding(25, z + 4, 8, 10 + (i % 4) * 3, 8, color2, true);
    }

    function createCarBody() {
      const bodyGroup = new THREE.Group();
      bodyGroup.rotation.y = Math.PI / 2;
      bodyGroup.scale.set(2, 2, 2);

      const bodyMat = new THREE.MeshStandardMaterial({
        color: 0xff5533,
        roughness: 0.45,
        metalness: 0.1
      });

      const body = new THREE.Mesh(new THREE.BoxGeometry(3.2, 0.85, 1.6), bodyMat);
      body.position.y = 0.85;
      bodyGroup.add(body);

      const cabin = new THREE.Mesh(
        new THREE.BoxGeometry(1.7, 0.7, 1.45),
        new THREE.MeshStandardMaterial({
          color: 0xff6f4c,
          roughness: 0.4,
          metalness: 0.08
        })
      );
      cabin.position.set(-0.1, 1.35, 0);
      bodyGroup.add(cabin);

      const front = new THREE.Mesh(
        new THREE.CylinderGeometry(0.42, 0.42, 0.6, 12),
        bodyMat
      );
      front.rotation.z = Math.PI / 2;
      front.position.set(1.3, 0.9, 0);
      bodyGroup.add(front);

      const rear = new THREE.Mesh(
        new THREE.CylinderGeometry(0.34, 0.34, 0.55, 12),
        bodyMat
      );
      rear.rotation.z = Math.PI / 2;
      rear.position.set(-1.35, 0.9, 0);
      bodyGroup.add(rear);

      const windshield = new THREE.Mesh(
        new THREE.BoxGeometry(1.0, 0.45, 1.33),
        new THREE.MeshStandardMaterial({
          color: 0x9fd8ff,
          transparent: true,
          opacity: 0.65,
          roughness: 0.1,
          metalness: 0.0
        })
      );
      windshield.position.set(0.35, 1.48, 0);
      bodyGroup.add(windshield);

      const wheelMat = new THREE.MeshStandardMaterial({ color: 0x222222, roughness: 1 });
      const rimMat = new THREE.MeshStandardMaterial({ color: 0xaaaaaa, roughness: 0.8 });

      function addWheel(x, z) {
        const wheel = new THREE.Group();
        const tire = new THREE.Mesh(new THREE.CylinderGeometry(0.26, 0.26, 0.22, 18), wheelMat);
        tire.rotation.x = Math.PI / 2;
        wheel.add(tire);

        const rim = new THREE.Mesh(new THREE.CylinderGeometry(0.14, 0.14, 0.23, 16), rimMat);
        rim.rotation.x = Math.PI / 2;
        wheel.add(rim);

        wheel.position.set(x, 0.26, z);
        bodyGroup.add(wheel);
      }

      addWheel(1.0, 0.58);
      addWheel(1.0, -0.58);
      addWheel(-1.0, 0.58);
      addWheel(-1.0, -0.58);

      return bodyGroup;
    }

    const car = createCarBody();
    car.position.set(-3.5, roadY, -35);
    scene.add(car);

    function createCarBody2() {
      const bodyGroup = new THREE.Group();
      bodyGroup.rotation.y = -Math.PI / 2;
      bodyGroup.scale.set(2, 2, 2);

      const bodyMat = new THREE.MeshStandardMaterial({
        color: 0x2e8bff,
        roughness: 0.45,
        metalness: 0.12
      });

      const body = new THREE.Mesh(new THREE.BoxGeometry(3.2, 0.85, 1.6), bodyMat);
      body.position.y = 0.85;
      bodyGroup.add(body);

      const cabin = new THREE.Mesh(
        new THREE.BoxGeometry(1.7, 0.7, 1.45),
        new THREE.MeshStandardMaterial({
          color: 0x62b0ff,
          roughness: 0.4,
          metalness: 0.08
        })
      );
      cabin.position.set(-0.1, 1.35, 0);
      bodyGroup.add(cabin);

      const front = new THREE.Mesh(
        new THREE.CylinderGeometry(0.42, 0.42, 0.6, 12),
        bodyMat
      );
      front.rotation.z = Math.PI / 2;
      front.position.set(1.3, 0.9, 0);
      bodyGroup.add(front);

      const rear = new THREE.Mesh(
        new THREE.CylinderGeometry(0.34, 0.34, 0.55, 12),
        bodyMat
      );
      rear.rotation.z = Math.PI / 2;
      rear.position.set(-1.35, 0.9, 0);
      bodyGroup.add(rear);

      const windshield = new THREE.Mesh(
        new THREE.BoxGeometry(1.0, 0.45, 1.33),
        new THREE.MeshStandardMaterial({
          color: 0xc5ebff,
          transparent: true,
          opacity: 0.65,
          roughness: 0.1,
          metalness: 0.0
        })
      );
      windshield.position.set(0.35, 1.48, 0);
      bodyGroup.add(windshield);

      const wheelMat = new THREE.MeshStandardMaterial({ color: 0x222222, roughness: 1 });
      const rimMat = new THREE.MeshStandardMaterial({ color: 0xaaaaaa, roughness: 0.8 });

      function addWheel(x, z) {
        const wheel = new THREE.Group();
        const tire = new THREE.Mesh(new THREE.CylinderGeometry(0.26, 0.26, 0.22, 18), wheelMat);
        tire.rotation.x = Math.PI / 2;
        wheel.add(tire);

        const rim = new THREE.Mesh(new THREE.CylinderGeometry(0.14, 0.14, 0.23, 16), rimMat);
        rim.rotation.x = Math.PI / 2;
        wheel.add(rim);

        wheel.position.set(x, 0.26, z);
        bodyGroup.add(wheel);
      }

      addWheel(1.0, 0.58);
      addWheel(1.0, -0.58);
      addWheel(-1.0, 0.58);
      addWheel(-1.0, -0.58);

      return bodyGroup;
    }

    const car2 = createCarBody2();
    car2.position.set(3.5, roadY, 35);
    scene.add(car2);

    function addPole(x, z) {
      const pole = new THREE.Mesh(
        new THREE.CylinderGeometry(0.12, 0.12, 5, 12),
        new THREE.MeshStandardMaterial({ color: 0x4f4f4f })
      );
      pole.position.set(x, 2.5 + roadY, z);
      scene.add(pole);

      const arm = new THREE.Mesh(
        new THREE.BoxGeometry(1.8, 0.12, 0.12),
        new THREE.MeshStandardMaterial({ color: 0x4f4f4f })
      );
      arm.position.set(x + 0.8 * Math.sign(x), 4.8 + roadY, z);
      scene.add(arm);

      const lamp = new THREE.Mesh(
        new THREE.BoxGeometry(0.3, 0.2, 0.3),
        new THREE.MeshStandardMaterial({ color: 0xfff2b0, emissive: 0xffe08a, emissiveIntensity: 0.7 })
      );
      lamp.position.set(x + 1.5 * Math.sign(x), 4.6 + roadY, z);
      scene.add(lamp);
    }
    addPole(-8, -10);
    addPole(8, 10);

    function addTrafficLight(x, z, rotateY) {
      const group = new THREE.Group();

      const pole = new THREE.Mesh(
        new THREE.CylinderGeometry(0.14, 0.14, 6, 12),
        new THREE.MeshStandardMaterial({ color: 0x3a3a3a })
      );
      pole.position.y = 3 + roadY;
      group.add(pole);

      const arm = new THREE.Mesh(
        new THREE.BoxGeometry(2.2, 0.18, 0.18),
        new THREE.MeshStandardMaterial({ color: 0x3a3a3a })
      );
      arm.position.set(0, 5.4 + roadY, 0);
      group.add(arm);

      const box = new THREE.Mesh(
        new THREE.BoxGeometry(0.6, 1.6, 0.6),
        new THREE.MeshStandardMaterial({ color: 0x222222 })
      );
      box.position.set(1.1, 4.8 + roadY, 0);
      group.add(box);

      const red = new THREE.Mesh(
        new THREE.SphereGeometry(0.13, 16, 16),
        new THREE.MeshStandardMaterial({ color: 0xff3b30, emissive: 0x330000, emissiveIntensity: 0.5 })
      );
      red.position.set(1.1, 5.35 + roadY, 0.31);
      group.add(red);

      const yellow = new THREE.Mesh(
        new THREE.SphereGeometry(0.13, 16, 16),
        new THREE.MeshStandardMaterial({ color: 0xffcc00, emissive: 0x332200, emissiveIntensity: 0.15 })
      );
      yellow.position.set(1.1, 4.8 + roadY, 0.31);
      group.add(yellow);

      const green = new THREE.Mesh(
        new THREE.SphereGeometry(0.13, 16, 16),
        new THREE.MeshStandardMaterial({ color: 0x34c759, emissive: 0x003300, emissiveIntensity: 0.15 })
      );
      green.position.set(1.1, 4.25 + roadY, 0.31);
      group.add(green);

      group.position.set(x, 0, z);
      group.rotation.y = rotateY + Math.PI / 2;
      scene.add(group);
      return { red, yellow, green };
    }

    const tl1 = addTrafficLight(-7.5, -2, 0);
    const tl2 = addTrafficLight(7.5, 2, Math.PI);

    const keys = { w: false, a: false, s: false, d: false };
    window.addEventListener("keydown", (e) => {
      const k = e.key.toLowerCase();
      if (k in keys) keys[k] = true;
    });
    window.addEventListener("keyup", (e) => {
      const k = e.key.toLowerCase();
      if (k in keys) keys[k] = false;
    });

    const clock = new THREE.Clock();

    function getSurfaceY(x) {
      return (x >= -7.35 && x <= -6.65) || (x >= 6.65 && x <= 7.35) || x < -7.35 || x > 7.35
        ? roadY + sidewalkHeight
        : roadY;
    }

    function updatePositionBox() {
      const p = controls.getObject().position;
      posXEl.textContent = p.x.toFixed(2);
      posYEl.textContent = p.y.toFixed(2);
      posZEl.textContent = p.z.toFixed(2);
    }

    function animate() {
      requestAnimationFrame(animate);
      const delta = Math.min(clock.getDelta(), 0.05);

      car.position.z += 0.08;
      if (car.position.z > 35) car.position.z = -35;

      car2.position.z -= 0.08;
      if (car2.position.z < -35) car2.position.z = 35;

      if (controls.isLocked) {
        const moveSpeed = 7.5 * delta;
        if (keys.w) controls.moveForward(moveSpeed);
        if (keys.s) controls.moveForward(-moveSpeed);
        if (keys.a) controls.moveRight(-moveSpeed);
        if (keys.d) controls.moveRight(moveSpeed);

        const p = controls.getObject().position;
        const targetY = getSurfaceY(p.x) + playerEyeHeight;

        if (p.y > targetY) {
          p.y = Math.max(targetY, p.y - 0.015 * (delta * 60));
        } else {
          p.y = targetY;
        }
      }

      updatePositionBox();
      renderer.render(scene, camera);
    }
    animate();

    window.addEventListener("resize", () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });
  </script>
</body>
</html>
