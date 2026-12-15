<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>丸丸選品店 - 模擬蝦皮商城開店企劃書</title>
  <style>
    :root {
      --primary: #8C6239;
      --secondary: #C69C6D;
      --bg-cream: #FAF6F0;
      --card-bg: #FFFFFF;
      --accent-light: #F2E6D8;
      --text-main: #3E3229;
      --text-muted: #6E5D4F;
      --border-color: #E5D5C3;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: "PingFang TC", "Microsoft JhengHei", "Noto Sans TC", sans-serif;
      background-color: var(--bg-cream);
      color: var(--text-main);
      line-height: 1.7;
      padding: 30px 15px;
    }

    .container {
      max-width: 960px;
      margin: 0 auto;
    }

    .cover {
      background: linear-gradient(135deg, #F5E8D7 0%, #EAD3B8 100%);
      border: 2px solid var(--secondary);
      border-radius: 16px;
      padding: 40px 30px;
      text-align: center;
      margin-bottom: 30px;
      box-shadow: 0 8px 20px rgba(140, 98, 57, 0.1);
    }

    .cover-badge {
      display: inline-block;
      background-color: var(--primary);
      color: #FFF;
      font-size: 0.9rem;
      padding: 4px 16px;
      border-radius: 20px;
      margin-bottom: 12px;
      letter-spacing: 1px;
    }

    .cover h1 {
      font-size: 2.4rem;
      color: var(--primary);
      margin-bottom: 10px;
      letter-spacing: 2px;
    }

    .cover .meta {
      font-size: 1.05rem;
      color: var(--text-muted);
      margin-bottom: 20px;
      font-weight: bold;
    }

    .cover-box {
      background-color: rgba(255, 255, 255, 0.85);
      border-radius: 12px;
      padding: 18px 24px;
      text-align: left;
      max-width: 760px;
      margin: 0 auto;
    }

    .cover-box p {
      margin-bottom: 8px;
    }

    .cover-box p:last-child {
      margin-bottom: 0;
    }

    .section {
      background-color: var(--card-bg);
      border: 1px solid var(--border-color);
      border-radius: 12px;
      padding: 25px 30px;
      margin-bottom: 24px;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.03);
    }

    .section h2 {
      color: var(--primary);
      font-size: 1.4rem;
      border-bottom: 2px solid var(--accent-light);
      padding-bottom: 10px;
      margin-bottom: 18px;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .section h3 {
      color: var(--primary);
      font-size: 1.1rem;
      margin: 14px 0 8px;
    }

    ul, ol {
      padding-left: 22px;
      margin-bottom: 12px;
    }

    li {
      margin-bottom: 6px;
    }

    .table-wrapper {
      overflow-x: auto;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      margin: 10px 0;
      font-size: 0.95rem;
    }

    th, td {
      border: 1px solid var(--border-color);
      padding: 12px 14px;
      text-align: left;
      vertical-align: top;
    }

    th {
      background-color: var(--accent-light);
      color: var(--primary);
      font-weight: bold;
      white-space: nowrap;
    }

    tr:nth-child(even) {
      background-color: #FCF9F5;
    }

    .desc-card {
      background-color: #FCF9F5;
      border-left: 4px solid var(--secondary);
      padding: 14px 18px;
      border-radius: 0 8px 8px 0;
      margin-bottom: 14px;
    }

    .desc-title {
      font-weight: bold;
      color: var(--primary);
      margin-bottom: 6px;
    }

    .desc-count {
      font-size: 0.85rem;
      color: var(--text-muted);
      font-weight: normal;
    }

    .kpi-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
      gap: 15px;
      margin: 15px 0;
    }

    .kpi-item {
      background-color: var(--accent-light);
      border-radius: 10px;
      padding: 16px;
      text-align: center;
    }

    .kpi-num {
      font-size: 1.6rem;
      font-weight: bold;
      color: var(--primary);
    }

    .kpi-label {
      font-size: 0.9rem;
      color: var(--text-muted);
    }

    .checklist {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 12px;
      margin-top: 12px;
    }

    .check-badge {
      background-color: #F4EFEA;
      border: 1px solid var(--border-color);
      border-radius: 8px;
      padding: 10px 14px;
      font-weight: bold;
      color: var(--primary);
      text-align: center;
    }

    @media print {
      body {
        background-color: #FFF;
        padding: 0;
      }
      .section, .cover {
        box-shadow: none;
        break-inside: avoid;
      }
    }
  </style>
</head>
<body>

<div class="container">

  <!-- 封面 -->
  <header class="cover">
    <div class="cover-badge">模擬蝦皮商城開店企劃書</div>
    <h1>🐾 丸丸選品店</h1>
    <div class="meta">學號：11312210 ｜ 姓名：李珮慈</div>
    <div class="cover-box">
      <p><strong>📌 一句話定位：</strong>專為現代忙碌毛爸媽嚴選的「高顏值、高實用性、安心無毒」貓犬居家生活選品店。</p>
      <p><strong>🌟 品牌願景：</strong>成為毛孩家庭添購日常用品的首選暖心品牌，讓每一次餵食、睡眠與互動都充滿儀式感與安全感。</p>
    </div>
  </header>

  <!-- 一、市場與定位 -->
  <section class="section">
    <h2>一、市場與定位（選品規劃）</h2>
    <ul>
      <li><strong>行業類別：</strong>寵物生活用品與食品零售業（電商平台－模擬蝦皮商城）。</li>
      <li><strong>目標客群：</strong>22～40 歲居住於都會區的貓犬飼主（以小資上班族、大學生與年輕小家庭為主），重視毛孩健康與生活品質、喜歡簡約日系或溫馨質感風格，習慣在網路上比價並一次購足耗材與日常用品。</li>
      <li><strong>標竿店與怎麼比它好：</strong>
        <ul>
          <li><strong>標竿店：</strong>蝦皮大型綜合寵物用品批發賣場（如：毛孩市集、知名綜合寵物生活館）。</li>
          <li><strong>我們的差異化優勢：</strong>
            <ol>
              <li><strong>嚴選不踩雷：</strong>大型賣場品項雜亂、品質參差不齊；丸丸選品店精選 20 款高回購、高評價實用好物，替飼主省去海選時間。</li>
              <li><strong>圖文與規格透明：</strong>每件商品皆提供清晰尺寸、材質安全說明與使用注意事項（如食品級矽膠、15度護頸科學依據），解決網購尺寸不合與材質疑慮。</li>
              <li><strong>場景化組合搭配：</strong>針對「新手養貓/狗」、「夏日消暑」、「外出散步」提供一站式搭配建議，提升購物體驗。</li>
            </ol>
          </li>
        </ul>
      </li>
    </ul>
  </section>

  <!-- 二、商品清單與定價 -->
  <section class="section">
    <h2>二、商品清單與定價（選品規劃）</h2>
    <div class="table-wrapper">
      <table>
        <thead>
          <tr>
            <th>商品</th>
            <th>角色</th>
            <th>成本 → 售價</th>
            <th>預估毛利</th>
            <th>定價法</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>天然木天蓼薄荷球自嗨逗貓棒</td>
            <td><strong>引流款</strong>（低單價衝流量）</td>
            <td>$25 → $59</td>
            <td>$34 (57.6%)</td>
            <td>心理尾數定價法（百元有找吸引湊單）</td>
          </tr>
          <tr>
            <td>100%純天然低溫烘焙原肉雞肉乾</td>
            <td><strong>回購款</strong>（高消耗常備零食）</td>
            <td>$75 → $149</td>
            <td>$74 (49.7%)</td>
            <td>競爭導向定價法（對標市售無添加凍乾/肉乾）</td>
          </tr>
          <tr>
            <td>15度傾斜護頸陶瓷寵物雙碗架</td>
            <td><strong>主力款</strong>（高顏值核心爆品）</td>
            <td>$160 → $349</td>
            <td>$189 (54.2%)</td>
            <td>價值導向定價法（強調護頸健康與高溫白瓷質感）</td>
          </tr>
          <tr>
            <td>雙層蜂巢式防水防滑貓砂墊</td>
            <td><strong>主力款</strong>（解決痛點剛需品）</td>
            <td>$110 → $249</td>
            <td>$139 (55.8%)</td>
            <td>成本加成定價法（基礎成本倍數定價）</td>
          </tr>
          <tr>
            <td>超靜音循環過濾寵物自動飲水機</td>
            <td><strong>利潤款</strong>（高單價提升客單）</td>
            <td>$350 → $690</td>
            <td>$340 (49.3%)</td>
            <td>價值與組合定價法（附贈濾芯提升高價值感）</td>
          </tr>
          <tr>
            <td>透氣網布全景太空艙寵物外出背包</td>
            <td><strong>利潤款</strong>（高客單價裝備）</td>
            <td>$380 → $750</td>
            <td>$370 (49.3%)</td>
            <td>競爭導向定價法（略低於品牌包、高於一般薄款）</td>
          </tr>
        </tbody>
      </table>
    </div>
  </section>

  <!-- 三、對手與差異化 -->
  <section class="section">
    <h2>三、對手與差異化（競爭者分析）</h2>
    <div class="table-wrapper">
      <table>
        <thead>
          <tr>
            <th>主力商品</th>
            <th>對手 A（低價白牌批發店）</th>
            <th>對手 B（知名連鎖寵物品牌）</th>
            <th>我的差異化</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td><strong>15度傾斜護頸陶瓷寵物雙碗架</strong></td>
            <td>價格極低（約 $199），但陶瓷釉面易有氣孔卡油垢、木架無防滑墊易打翻。</td>
            <td>設計精美但單價高昂（$650 以上），小資飼主入手門檻高。</td>
            <td>採用<strong>高溫釉下彩白瓷</strong>（預防黑下巴）＋<strong>實木防滑底座</strong>，定價 $349 兼具專櫃質感與親民價格。</td>
          </tr>
          <tr>
            <td><strong>超靜音循環過濾寵物自動飲水機</strong></td>
            <td>馬達運轉聲大、無缺水斷電保護，濾芯規格特殊難買。</td>
            <td>功能齊全但售價破千元，後續耗材濾芯價格昂貴。</td>
            <td>主打 <strong>30dB 以下超靜音＋缺水自動斷電</strong>安全機制，2.5L 大容量滿足一週需求，且通用濾芯替換成本低。</td>
          </tr>
          <tr>
            <td><strong>雙層蜂巢式防水防滑貓砂墊</strong></td>
            <td>材質偏硬有刺鼻塑膠味，折疊寄送後難以攤平。</td>
            <td>尺寸偏小，大體型貓咪走出砂盆依然會把砂帶到地板。</td>
            <td>嚴選<strong>無毒環保柔軟 EVA 材質</strong>，踩踏舒適無異味，55x45cm 加大尺寸搭配信封式開口，一秒倒砂不髒手。</td>
          </tr>
        </tbody>
      </table>
    </div>
  </section>

  <!-- 四、標題與關鍵字 -->
  <section class="section">
    <h2>四、標題與關鍵字（關鍵字標題）</h2>
    <div class="table-wrapper">
      <table>
        <thead>
          <tr>
            <th>商品</th>
            <th>標題（字數）</th>
            <th>主關鍵字</th>
            <th>長尾字</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>陶瓷雙碗架</td>
            <td>【丸丸選品】15度傾斜護頸陶瓷寵物雙碗架（防打翻／貓咪狗狗適用）<strong>(32字)</strong></td>
            <td>寵物碗、陶瓷碗、貓碗架</td>
            <td>15度傾斜護頸碗、防打翻寵物雙碗、預防貓咪黑下巴陶瓷碗</td>
          </tr>
          <tr>
            <td>自動飲水機</td>
            <td>【丸丸選品】超靜音循環過濾寵物自動飲水機（2.5L大容量／LED缺水提醒）<strong>(35字)</strong></td>
            <td>寵物飲水機、貓咪飲水機</td>
            <td>超靜音循環過濾飲水機、2.5L大容量自動飲水機、缺水斷電寵物水機</td>
          </tr>
          <tr>
            <td>蜂巢貓砂墊</td>
            <td>【丸丸選品】雙層蜂巢式防水防滑貓砂墊（EVA材質／一秒倒砂好清洗）<strong>(32字)</strong></td>
            <td>貓砂墊、落砂墊</td>
            <td>雙層蜂巢式貓砂墊、EVA防水防滑落砂墊、可水洗加大貓砂墊</td>
          </tr>
          <tr>
            <td>原肉雞肉乾</td>
            <td>【丸丸選品】100%純天然低溫烘焙原肉雞肉乾（無添加／貓狗獎勵零食）<strong>(33字)</strong></td>
            <td>寵物零食、雞肉乾、狗零食</td>
            <td>低溫烘焙原肉雞肉乾、無添加貓狗訓練獎勵零食、純天然手作寵物肉乾</td>
          </tr>
        </tbody>
      </table>
    </div>
  </section>

  <!-- 五、商品描述 -->
  <section class="section">
    <h2>五、商品描述（每件最終版前 120 字）</h2>
    
    <div class="desc-card">
      <div class="desc-title">1. 【丸丸選品】15度傾斜護頸陶瓷寵物雙碗架（防打翻／貓咪狗狗適用） <span class="desc-count">（120字）</span></div>
      <p>15 度黃金傾斜角度設計，減輕毛孩低頭進食時的頸椎與脊椎壓力，有效預防飯後嘔吐。高溫燒製釉下彩陶瓷碗，光滑細膩不卡油垢，遠離貓咪黑下巴困擾。加高實木底座搭配防滑矽膠墊，穩固不易推倒打翻，碗架分離設計可進微波爐與洗碗機，清潔超省力！</p>
    </div>

    <div class="desc-card">
      <div class="desc-title">2. 【丸丸選品】超靜音循環過濾寵物自動飲水機（2.5L大容量／LED缺水提醒） <span class="desc-count">（120字）</span></div>
      <p>2.5 公升超大容量，滿足成貓約 7 至 10 天飲水需求，短期出差旅遊也安心。湧泉式活水循環系統增加水中含氧量，吸引不愛喝水的毛孩主動飲水。四重精密過濾濾芯有效過濾毛髮雜質並軟化水質，30dB 以下超靜音水泵夜晚安靜無聲，具備缺水自動斷電保護。</p>
    </div>

    <div class="desc-card">
      <div class="desc-title">3. 【丸丸選品】雙層蜂巢式防水防滑貓砂墊（EVA材質／一秒倒砂好清洗） <span class="desc-count">（120字）</span></div>
      <p>上層立體六角蜂巢大孔洞設計，貓咪出砂盆時自動落砂並集中於夾層，徹底告別滿地貓砂！側邊大開口信封式設計，拎起墊子即可將落砂輕鬆倒回貓砂盆，不浪費一粒貓砂。底層採用高密度防水防滑 EVA 材質，阻隔尿液滲透保護地板，柔軟無毒可直接水洗快乾。</p>
    </div>

    <div class="desc-card">
      <div class="desc-title">4. 【丸丸選品】100%純天然低溫烘焙原肉雞肉乾（無添加／貓狗獎勵零食） <span class="desc-count">（120字）</span></div>
      <p>嚴選台灣在地新鮮國產雞胸肉，100% 純原肉製作，絕無肉粉、澱粉與人工色素。採用 72 小時低溫慢火烘焙技術，完整鎖住肉汁鮮甜與優質蛋白質營養。低脂高蛋白配方，口感酥脆紮實，適合全齡犬貓日常獎勵、訓練或拌飯增進食慾，夾鏈袋包裝好保存。</p>
    </div>
  </section>

  <!-- 六、主圖 -->
  <section class="section">
    <h2>六、主圖（商品圖任務，每件一張白底主圖）</h2>
    <ul>
      <li><strong>尺寸規格：</strong>統一採用 <code>1000 x 1000 px</code>（1:1 正方形高解析度），確保在手機版蝦皮搜尋結果頁清晰不裁切。</li>
      <li><strong>背景與構圖：</strong>商品主體置中，佔畫面面積約 <code>70%～80%</code>，四周留白乾淨，使用純白背景（<code>#FFFFFF</code>）突顯商品質感，提升點擊率（CTR）。</li>
      <li><strong>賣點標籤規範：</strong>僅在左上角放置統一的「丸丸選品店」淡奶茶色系小圓標，右下角壓上 1 個核心利益點標籤（如：「15°護頸防黑下巴」、「30dB超靜音」），文字不超過 8 個字，避免牛皮癬式雜亂排版。</li>
      <li><strong>完成進度：</strong>20 項商品皆已完成去背白底主圖與統一視覺框線製作。</li>
    </ul>
  </section>

  <!-- 七、上架排程 -->
  <section class="section">
    <h2>七、上架排程</h2>
    <div class="table-wrapper">
      <table>
        <thead>
          <tr>
            <th>批次</th>
            <th>日期</th>
            <th>上架商品</th>
            <th>搭配動作</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td><strong>第一批（暖身測試）</strong></td>
            <td>2026/12/15</td>
            <td>1. 護頸陶瓷雙碗架<br>2. 自動飲水機<br>3. 蜂巢式貓砂墊<br>4. 雲朵舒眠窩<br>5. 瓦楞紙貓抓板（共 5 件）</td>
            <td>完成賣場首頁裝修、設定關注禮優惠券、測試運費與物流設定。</td>
          </tr>
          <tr>
            <td><strong>第二批（引流擴充）</strong></td>
            <td>2026/12/17</td>
            <td>6. 原肉雞肉乾<br>7. 木天蓼逗貓棒<br>8. 電動逗貓球<br>9. 矽膠舔食墊<br>10. 嗅聞訓練地墊（共 5 件）</td>
            <td>設定「滿額免運門檻」、開啟商品加價購活動（主食碗搭配肉乾）。</td>
          </tr>
          <tr>
            <td><strong>第三批（全品項齊全）</strong></td>
            <td>2026/12/19</td>
            <td>11～20 項（行軍床、隧道窩、涼感墊、儲糧桶、外出水壺、潔牙玩具、針梳、免洗慕斯、太空艙背包、反光胸背帶，共 10 件）</td>
            <td>啟動第一個月「全店滿額折扣券」、發布賣場貼文牆與社群開賣宣傳。</td>
          </tr>
        </tbody>
      </table>
    </div>
  </section>

  <!-- 八、第一個月促銷 -->
  <section class="section">
    <h2>八、第一個月促銷（優惠券 / 加價購 / 組合 擇一）</h2>
    <ul>
      <li><strong>促銷工具：</strong>優惠券（新客關注禮 ＋ 階梯式滿額折價券）</li>
      <li><strong>內容與門檻：</strong>
        <ol>
          <li><strong>新客關注禮：</strong>關注「丸丸選品店」即贈 <strong>$20 無門檻折價券</strong>（限購買 $199 以上商品使用），快速累積初期粉絲數與提高首購轉換率。</li>
          <li><strong>階梯滿額折價券：</strong>
            <ul>
              <li>滿 <strong>$399 折 $30</strong>（引導購買單件主力款的客人加帶一包雞肉乾或逗貓棒湊單）。</li>
              <li>滿 <strong>$799 折 $70</strong>（鼓勵一次購足飲水機＋濾芯或外出裝備，拉高平均客單價）。</li>
            </ul>
          </li>
        </ol>
      </li>
    </ul>
  </section>

  <!-- 九、三個月目標 -->
  <section class="section">
    <h2>九、三個月目標</h2>
    <div class="kpi-grid">
      <div class="kpi-item">
        <div class="kpi-num">150 筆</div>
        <div class="kpi-label">三個月總訂單（每月 50 筆）</div>
      </div>
      <div class="kpi-item">
        <div class="kpi-num">67,500 元</div>
        <div class="kpi-label">三個月總營收（客單價 $450）</div>
      </div>
      <div class="kpi-item">
        <div class="kpi-num">100 則</div>
        <div class="kpi-label">累積評價（維持 4.9 星以上）</div>
      </div>
      <div class="kpi-item">
        <div class="kpi-num">6,000 人次</div>
        <div class="kpi-label">需進商品頁（轉換率 2.5%）</div>
      </div>
    </div>
    <ul>
      <li><strong>目標回推計算：</strong>
        <ul>
          <li><strong>每月訂單數：</strong><code>150 筆 ÷ 3 個月</code> ＝ 每月 <strong>50</strong> 筆（平均每週約 12～13 筆）。</li>
          <li><strong>平均客單價：</strong><code>67,500 元 ÷ 150 筆</code> ＝ <strong>450</strong> 元（約為 1 件主力款＋1 件引流/回購款的組合）。</li>
          <li><strong>需進商品頁人次：</strong>以新店平均轉換率 <strong>2.5%</strong> 計算，<code>150 筆 ÷ 2.5%</code> ＝ 三個月總計需 <strong>6,000</strong> 人次瀏覽商品頁（即每月需 <strong>2,000</strong> 人次進店瀏覽）。</li>
        </ul>
      </li>
    </ul>
  </section>

  <!-- 十、風險與開店前檢核 -->
  <section class="section">
    <h2>十、風險與開店前檢核</h2>
    <ul>
      <li><strong>最大風險：</strong>新店初期缺乏歷史銷量與買家評價，消費者容易因信任感不足而猶豫下單（冷啟動轉換率低），且寵物食品與貼身用品若尺寸或適口性不符易產生退換貨爭議。</li>
      <li><strong>對策：</strong>
        <ol>
          <li><strong>強化信任背書：</strong>在商品圖與描述中明確標示「材質檢驗安全、尺寸測量教學圖」，並針對零食提供小包裝試吃規格，降低買家試錯成本。</li>
          <li><strong>出貨附暖心小卡：</strong>每筆訂單隨貨附上手寫感謝卡與「五星好評＋實拍圖回饋下單折 $30」邀請，加速累積初期真實圖文評價以帶動自然流量。</li>
        </ol>
      </li>
    </ul>
    <h3>✅ 開店前檢核進度</h3>
    <div class="checklist">
      <div class="check-badge">商品準備：4 / 4</div>
      <div class="check-badge">平台設定：4 / 4</div>
      <div class="check-badge">視覺優化：4 / 4</div>
      <div class="check-badge">行銷規劃：4 / 4</div>
    </div>
  </section>

</div>

</body>
</html>
