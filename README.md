<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0" />
  <title>LEOWOOD E-Catalog | Floor & Door Solution</title>
  <link href="https://fonts.googleapis.com/css2?family=Prompt:wght@400;500;600&display=swap" rel="stylesheet">
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body, html {
      width: 100%; height: 100%;
      font-family: 'Prompt', sans-serif;
      background: #1a1a1a;
      display: flex; flex-direction: column;
      overflow: hidden;
    }
    header {
      background: #ffffff;
      padding: 10px 16px;
      display: flex; align-items: center; justify-content: space-between;
      border-bottom: 1px solid #e5e7eb;
      box-shadow: 0 2px 6px rgba(0,0,0,0.08);
      z-index: 10;
      gap: 10px;
    }
    .brand {
      font-weight: 600; font-size: 16px; color: #1b4332;
      letter-spacing: 0.5px; white-space: nowrap;
    }
    .tabs {
      display: flex; gap: 6px; background: #f3f4f6;
      padding: 4px; border-radius: 10px;
    }
    .tab-btn {
      border: none; background: transparent;
      padding: 7px 14px; border-radius: 7px;
      font-family: 'Prompt', sans-serif;
      font-size: 13px; font-weight: 500; color: #4b5563;
      cursor: pointer; transition: all 0.2s;
      white-space: nowrap;
    }
    .tab-btn.active {
      background: #1b4332; color: #ffffff;
      box-shadow: 0 1px 3px rgba(0,0,0,0.15);
    }
    .open-direct {
      font-size: 12px; color: #1b4332; text-decoration: none;
      border: 1px solid #1b4332; padding: 6px 10px; border-radius: 7px;
      white-space: nowrap;
    }
    .viewer-wrap {
      flex: 1; width: 100%; height: 100%; position: relative;
    }
    iframe {
      width: 100%; height: 100%; border: none; display: block;
    }
    @media (max-width: 480px) {
      .brand { font-size: 14px; }
      .tab-btn { padding: 6px 10px; font-size: 12px; }
      .open-direct { display: none; }
    }
  </style>
</head>
<body>

  <header>
    <div class="brand">LEOWOOD</div>
    <div class="tabs">
      <button class="tab-btn active" onclick="switchCatalog('floor', this)">แคตตาล็อกไม้พื้น</button>
      <button class="tab-btn" onclick="switchCatalog('door', this)">แคตตาล็อกประตู</button>
    </div>
    <a id="directLink" class="open-direct" href="CL_Floor_รวม.pdf" target="_blank">เปิดเต็มจอ</a>
  </header>

  <div class="viewer-wrap">
    <!-- ใช้ Google Docs Viewer ครอบเพื่อให้เปิดอ่านบนมือถือ iOS/Android ใน LINE In-App Browser ได้ลื่น ไม่บังคับดาวน์โหลด -->
    <iframe id="pdfFrame" src=""></iframe>
  </div>

  <script>
    // ใส่ชื่อไฟล์หรือ URL เต็มของไฟล์ PDF ทั้ง 2 เล่มตรงนี้
  const CATALOGS = {
    floor: 'floor.pdf',
    door: 'door.pdf'
    };

    function getViewerUrl(pdfPath) {
      // แปลงเป็น Full URL อัตโนมัติเมื่อขึ้นโฮสต์จริง
      const fullUrl = new URL(pdfPath, window.location.href).href;
      return `https://docs.google.com/gview?embedded=true&url=${encodeURIComponent(fullUrl)}`;
    }

    function switchCatalog(type, btn) {
      document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
      btn.classList.add('active');

      const pdfFile = CATALOGS[type];
      document.getElementById('pdfFrame').src = getViewerUrl(pdfFile);
      document.getElementById('directLink').href = pdfFile;
    }

    // โหลดแคตตาล็อกไม้พื้นเป็นหน้าแรก (รองรับ ?tab=door หากต้องการทำลิงก์แยกปุ่มใน Rich Menu)
    const params = new URLSearchParams(window.location.search);
    const initialTab = params.get('tab') === 'door' ? 'door' : 'floor';
    const initialBtn = document.querySelectorAll('.tab-btn')[initialTab === 'door' ? 1 : 0];
    switchCatalog(initialTab, initialBtn);
  </script>

</body>
</html>
