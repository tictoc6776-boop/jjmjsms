<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>단백질 변형 및 인공 단백질 디자인 탐구</title>
  <link rel="stylesheet" href="style.css">
  <!-- 3Dmol.js 라이브러리 (CIF 렌더링용) -->
  <script src="https://3dmol.org/build/3Dmol-min.js"></script>
</head>
<body>

  <!-- 헤더 -->
  <header>
    <div class="header-container">
      <div class="logo">
        <span class="logo-icon">🧬</span> Protein Design Hub
      </div>
      <p class="subtitle">단백질 변형 현상 분석 및 해결을 위한 인공 단백질 설계 탐구</p>
    </div>
  </header>

  <!-- 메인 컨테이너 -->
  <main class="container">

    <!-- 카테고리 선택 버튼 -->
    <section class="category-section">
      <div class="category-buttons">
        <button class="cat-btn active" data-category="all">전체보기</button>
        <button class="cat-btn" data-category="normal">정상 단백질</button>
        <button class="cat-btn" data-category="mutated">변형 단백질 (질환/현상)</button>
        <button class="cat-btn" data-category="designed">디자인된 인공 단백질</button>
      </div>
    </section>

    <!-- 3D 뷰어 섹션 -->
    <section class="viewer-section">
      <div class="viewer-header">
        <h2 id="viewer-title">3D 단백질 구조 시각화 (AlphaFold3)</h2>
        <span class="file-tag">fold_2026_05_13_15_06_model_0.cif</span>
      </div>
      
      <div class="viewer-wrapper">
        <!-- 3Dmol.js가 그려질 캔버스 영역 -->
        <div id="protein-viewer" class="mol-container"></div>
        
        <!-- 뷰어 조작 컨트롤 -->
        <div class="viewer-controls">
          <label>표현 방식:</label>
          <button class="style-btn active" onclick="setStyle('cartoon')">Cartoon</button>
          <button class="style-btn" onclick="setStyle('stick')">Stick</button>
          <button class="style-btn" onclick="setStyle('sphere')">Sphere</button>
          <button class="style-btn" onclick="resetView()">뷰 리셋</button>
        </div>
      </div>
    </section>

    <!-- 단백질 정보 카드 목록 -->
    <section class="cards-section">
      <h2>탐구 대상 단백질 목록</h2>
      <div class="card-grid" id="card-grid">
        <!-- app.js에서 카드가 동적으로 생성/필터링됩니다 -->
      </div>
    </section>

  </main>

  <footer>
    <p>© 2026 Protein Structure & Design Research. Powered by GitHub Pages & 3Dmol.js</p>
  </footer>

  <script src="app.js"></script>
</body>
</html>
