<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Custom Spine Web Viewer (Multi-Skin)</title>
  <!-- Spine 4.2 WebGL 런타임 CDN -->
  <script src="https://unpkg.com"></script>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background-color: #18181b;
      color: #f4f4f5;
      display: flex;
      height: 100vh;
      overflow: hidden;
    }

    /* 좌측 뷰포트 영역 */
    #viewport {
      flex: 1;
      position: relative;
      background-image: 
        linear-gradient(45deg, #222226 25%, transparent 25%), 
        linear-gradient(-45deg, #222226 25%, transparent 25%), 
        linear-gradient(45deg, transparent 75%, #222226 75%), 
        linear-gradient(-45deg, transparent 75%, #222226 75%);
      background-size: 24px 24px;
      background-position: 0 0, 0 12px, 12px -12px, -12px 0;
    }
    canvas {
      width: 100%;
      height: 100%;
      display: block;
      cursor: grab;
    }
    canvas:active { cursor: grabbing; }

    /* 드래그 앤 드롭 오버레이 */
    #drop-overlay {
      position: absolute;
      inset: 16px;
      border: 2px dashed #6366f1;
      border-radius: 12px;
      background: rgba(24, 24, 27, 0.85);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      pointer-events: none;
      opacity: 0;
      transition: opacity 0.15s ease;
      z-index: 10;
    }
    #drop-overlay.active { opacity: 1; }
    #empty-guide {
      position: absolute;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      text-align: center;
      color: #a1a1aa;
      pointer-events: none;
    }

    /* 우측 컨트롤 사이드바 */
    #sidebar {
      width: 320px;
      background-color: #27272a;
      border-left: 1px solid #3f3f46;
      display: flex;
      flex-direction: column;
      padding: 16px;
      gap: 16px;
      overflow-y: auto;
    }
    h2 { font-size: 15px; font-weight: 600; color: #e4e4e7; margin-bottom: 8px; }
    .panel {
      background: #1f1f23;
      padding: 12px;
      border-radius: 8px;
      border: 1px solid #3f3f46;
    }

    /* 버튼 및 입력 요소 */
    .btn {
      width: 100%;
      padding: 10px;
      background: #4f46e5;
      color: white;
      border: none;
      border-radius: 6px;
      font-weight: 600;
      cursor: pointer;
      transition: background 0.15s;
    }
    .btn:hover { background: #4338ca; }
    .btn-secondary {
      background: #3f3f46;
      margin-top: 6px;
      padding: 6px 10px;
      font-size: 12px;
    }
    .btn-secondary:hover { background: #52525b; }

    select, input[type="range"], input[type="color"] {
      width: 100%;
      background: #27272a;
      color: #f4f4f5;
      border: 1px solid #3f3f46;
      border-radius: 6px;
      padding: 6px 8px;
      margin-top: 4px;
    }
    .row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      font-size: 13px;
      margin-top: 8px;
    }

    /* 복수 스킨 체크박스 목록 */
    #skin-list {
      max-height: 220px;
      overflow-y: auto;
      display: flex;
      flex-direction: column;
      gap: 6px;
      margin-top: 8px;
    }
    .skin-item {
      display: flex;
      align-items: center;
      gap: 8px;
      font-size: 13px;
      padding: 4px 6px;
      border-radius: 4px;
      cursor: pointer;
      user-select: none;
    }
    .skin-item:hover { background: #27272a; }
    .skin-item input { accent-color: #6366f1; width: 15px; height: 15px; }
  </style>
</head>
<body>

  <div id="viewport">
    <canvas id="canvas"></canvas>
    <div id="empty-guide">
      <p style="font-size: 16px; font-weight: 600; margin-bottom: 6px;">Spine 파일을 드래그해서 놓으세요</p>
      <p style="font-size: 13px;">(.json 또는 .skel + .atlas + .png 모두 함께 선택)</p>
    </div>
    <div id="drop-overlay">
      <p style="font-size: 18px; font-weight: bold;">여기에 파일을 놓아 로드하기</p>
    </div>
  </div>

  <div id="sidebar">
    <!-- 1. 파일 업로드 -->
    <div class="panel">
      <h2>1. 로컬 파일 불러오기</h2>
      <input type="file" id="file-input" multiple accept=".json,.skel,.atlas,.png" style="display: none;" />
      <button class="btn" onclick="document.getElementById('file-input').click()">파일 선택 (JSON/SKEL, ATLAS, PNG)</button>
      <p id="file-status" style="font-size: 12px; color: #a1a1aa; margin-top: 8px;">로드된 파일 없음</p>
    </div>

    <!-- 2. 애니메이션 제어 -->
    <div class="panel">
      <h2>2. 애니메이션</h2>
      <select id="anim-select" disabled></select>
      <div class="row">
        <label><input type="checkbox" id="loop-check" checked /> 반복 재생 (Loop)</label>
        <button class="btn btn-secondary" id="play-pause-btn" style="width: auto; margin: 0;">일시정지</button>
      </div>
      <div class="row">
        <span>재생 속도: <strong id="speed-val">1.0x</strong></span>
      </div>
      <input type="range" id="speed-range" min="0" max="2" step="0.1" value="1" />
    </div>

    <!-- 3. 복수 스킨 선택 (핵심 기능) -->
    <div class="panel">
      <h2>3. 스킨 다중 선택 (Mix & Match)</h2>
      <div style="display: flex; gap: 6px;">
        <button class="btn btn-secondary" id="skin-all-btn">전체 선택</button>
        <button class="btn btn-secondary" id="skin-clear-btn">전체 해제</button>
      </div>
      <div id="skin-list">
        <span style="font-size: 12px; color: #71717a;">스켈레톤을 먼저 로드하세요.</span>
      </div>
    </div>

    <!-- 4. 뷰어 옵션 -->
    <div class="panel">
      <h2>4. 뷰포트 및 디버그</h2>
      <div class="row">
        <label><input type="checkbox" id="pma-check" checked /> Premultiplied Alpha (PMA)</label>
      </div>
      <div class="row">
        <label><input type="checkbox" id="debug-bones-check" /> 본(Bones) 표시</label>
      </div>
      <div class="row">
        <span>배경색 (단색 전환)</span>
        <input type="color" id="bg-color" value="#18181b" style="width: 60px; height: 26px; padding: 0;" />
      </div>
      <button class="btn btn-secondary" id="reset-cam-btn">카메라 위치/줌 초기화</button>
    </div>
  </div>

  <script>
    const canvas = document.getElementById("canvas");
    const gl = canvas.getContext("webgl", { alpha: true });

    let renderer = new spine.SceneRenderer(canvas, gl);
    let skeleton = null;
    let animationState = null;
    let skeletonBounds = new spine.SkeletonBounds();
    let debugRenderer = new spine.SkeletonDebugRenderer(gl);

    // 카메라 상태
    let camX = 0, camY = 0, camZoom = 1;
    let isDragging = false, lastMouseX = 0, lastMouseY = 0;
    let isPlaying = true;
    let lastFrameTime = performance.now() / 1000;
    let customBgColor = null;

    // UI 요소 참조
    const fileInput = document.getElementById("file-input");
    const fileStatus = document.getElementById("file-status");
    const animSelect = document.getElementById("anim-select");
    const loopCheck = document.getElementById("loop-check");
    const playPauseBtn = document.getElementById("play-pause-btn");
    const speedRange = document.getElementById("speed-range");
    const speedVal = document.getElementById("speed-val");
    const skinList = document.getElementById("skin-list");
    const pmaCheck = document.getElementById("pma-check");
    const debugBonesCheck = document.getElementById("debug-bones-check");

    // 1. 드래그 앤 드롭 및 파일 입력 처리
    const viewport = document.getElementById("viewport");
    const dropOverlay = document.getElementById("drop-overlay");

    viewport.addEventListener("dragover", (e) => {
      e.preventDefault();
      dropOverlay.classList.add("active");
    });
    viewport.addEventListener("dragleave", () => dropOverlay.classList.remove("active"));
    viewport.addEventListener("drop", (e) => {
      e.preventDefault();
      dropOverlay.classList.remove("active");
      if (e.dataTransfer.files.length > 0) loadLocalFiles(e.dataTransfer.files);
    });
    fileInput.addEventListener("change", (e) => {
      if (e.target.files.length > 0) loadLocalFiles(e.target.files);
    });

    // 로컬 파일 파싱 및 Spine 스켈레톤 빌드
    async function loadLocalFiles(fileList) {
      const files = Array.from(fileList);
      const atlasFile = files.find(f => f.name.endsWith(".atlas"));
      const jsonFile = files.find(f => f.name.endsWith(".json"));
      const skelFile = files.find(f => f.name.endsWith(".skel"));
      const pngFiles = files.filter(f => f.name.endsWith(".png"));

      if (!atlasFile || (!jsonFile && !skelFile) || pngFiles.length === 0) {
        alert(".atlas 파일, (.json 또는 .skel) 파일, 그리고 .png 텍스처 파일을 모두 함께 선택해주세요.");
        return;
      }

      try {
        // PNG 파일들을 WebGL 텍스처로 로드
        const textureMap = {};
        for (const png of pngFiles) {
          const url = URL.createObjectURL(png);
          const img = await loadImage(url);
          const tex = new spine.GLTexture(gl, img);
          textureMap[png.name] = tex;
          URL.revokeObjectURL(url);
        }

        // Atlas 로드 및 텍스처 매핑
        const atlasText = await atlasFile.text();
        const atlas = new spine.TextureAtlas(atlasText);
        for (const page of atlas.pages) {
          const tex = textureMap[page.name] || Object.values(textureMap)[0];
          if (tex) page.setTexture(tex);
        }

        // SkeletonData 로드 (JSON 또는 Binary .skel)
        const atlasLoader = new spine.AtlasAttachmentLoader(atlas);
        let skeletonData;
        if (jsonFile) {
          const jsonText = await jsonFile.text();
          const skeletonJson = new spine.SkeletonJson(atlasLoader);
          skeletonData = skeletonJson.readSkeletonData(jsonText);
        } else {
          const buffer = await skelFile.arrayBuffer();
          const skeletonBinary = new spine.SkeletonBinary(atlasLoader);
          skeletonData = skeletonBinary.readSkeletonData(new Uint8Array(buffer));
        }

        initSkeleton(skeletonData, (jsonFile || skelFile).name);
      } catch (err) {
