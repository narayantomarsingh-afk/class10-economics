<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>India — Thematic Maps (Geography & History) — Student View</title>

<!-- === AdSense (your ID) === -->
<script async crossorigin="anonymous" src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-1738077068661575"></script>

<style>
  :root{
    --blue:#003366; --accent:#0b66c2; --muted:#444;
    --card:#ffffff; --bg:#fbfcfe;
  }
  body{margin:0;font-family: "Segoe UI", Arial, sans-serif;background:var(--bg);color:#111}
  header{padding:14px 18px;border-bottom:1px solid #e6eef8;display:flex;align-items:center;gap:14px}
  header h1{margin:0;color:var(--blue);font-size:1.15rem}
  header .lead{color:var(--muted);font-size:0.95rem}
  #wrap{display:flex;gap:18px;padding:16px;flex-wrap:wrap}
  /* left area (maps) */
  .maps {flex:1 1 760px;min-width:280px}
  .map-frame{width:100%;height:520px;border-radius:8px;border:1px solid #e6eef8;background:#fff;display:none}
  .map-frame.active{display:block}
  /* right area (controls/accordions) */
  .controls {width:420px;max-width:420px;min-width:260px}
  .accordion{background:var(--card);border:1px solid #dfeaf8;border-radius:10px;margin-bottom:12px;overflow:hidden;box-shadow:0 3px 12px rgba(2,27,56,0.04)}
  .accordion-button{width:100%;background:var(--blue);color:#fff;border:0;padding:12px 14px;font-weight:700;text-align:left;cursor:pointer;font-size:1rem}
  .accordion-button:focus{outline:3px solid #aad4ff}
  .panel{display:none;padding:12px 14px;background:var(--card);color:#111}
  .panel.show{display:block}
  .legend{margin-top:10px;padding:10px;border-radius:8px;background:#f7fbff;border:1px solid #eef6ff}
  .legend ul{margin:6px 0 0 18px}
  .qblock{margin-top:10px;font-size:0.95rem}
  footer{padding:16px;border-top:1px solid #eef6ff;text-align:center;color:#333;margin-top:10px}
  a{color:var(--accent);text-decoration:none}
  /* responsive */
  @media (max-width:1020px){#wrap{flex-direction:column}.controls{width:100%}}
  /* helpful note box */
  .note{background:#fff3db;border-left:4px solid #ffc107;padding:10px;border-radius:6px;margin-bottom:12px;color:#623a00}
</style>
</head>
<body>

<header>
  <div style="flex:1">
    <h1>India — Thematic Maps (Geography & History)</h1>
    <div class="lead">Six interactive maps — Soils, Water (Dams), Agriculture, Minerals & Energy, Industries, Lifelines, plus History sites. Click an accordion to load that map.</div>
  </div>

  <!-- Google Translate placeholder (will load below) -->
  <div id="google_translate_element"></div>
</header>

<main id="wrap">
  <!-- LEFT: Map frames (one per topic). Only the active frame is shown -->
  <section class="maps" aria-label="Maps area">
    <div id="map-soils" class="map-frame" aria-hidden="true"></div>
    <div id="map-water" class="map-frame" aria-hidden="true"></div>
    <div id="map-agri" class="map-frame" aria-hidden="true"></div>
    <div id="map-minerals" class="map-frame" aria-hidden="true"></div>
    <div id="map-industry" class="map-frame" aria-hidden="true"></div>
    <div id="map-lifelines" class="map-frame" aria-hidden="true"></div>
    <div id="map-history" class="map-frame" aria-hidden="true"></div>

    <div class="note" id="map-note">
      Tip: The maps are loaded only when you open a topic (to save bandwidth). Replace <code>YOUR_API_KEY</code> with your Google Maps JavaScript API key in the script tag near the end of this file.
    </div>
  </section>

  <!-- RIGHT: accordions -->
  <aside class="controls" role="navigation" aria-label="Map topics">
    <!-- Accordion — Soils -->
    <div class="accordion">
      <button class="accordion-button" data-target="panel-soils" data-map="map-soils" aria-expanded="false">1. Major Soil Types</button>
      <div id="panel-soils" class="panel" role="region" aria-hidden="true">
        <div class="legend"><strong>Soil types (representative)</strong>
          <ul>
            <li>Alluvial — Indo-Gangetic Plains (rice & wheat)</li>
            <li>Black / Regur — Deccan Plateau (cotton)</li>
            <li>Red Soil — Eastern & Southern plateau (millets)</li>
            <li>Laterite — Western Ghats (plantations)</li>
            <li>Desert — Rajasthan (arid)</li>
          </ul>
        </div>
        <div class="qblock"><strong>Practice — 5 × 2 marks</strong>
          <ol>
            <li>Where are alluvial soils found? — Indo-Gangetic Plains.</li>
            <li>Which soil is best for cotton? — Black/Regur soil.</li>
            <li>Where are laterite soils common? — Western Ghats.</li>
            <li>Which region has desert soils? — Rajasthan.</li>
            <li>Name a crop associated with red soils. — Millets/pulses.</li>
          </ol>
        </div>
      </div>
    </div>

    <!-- Water Resources -->
    <div class="accordion">
      <button class="accordion-button" data-target="panel-water" data-map="map-water" aria-expanded="false">2. Water Resources — Major Dams & Reservoirs</button>
      <div id="panel-water" class="panel" role="region" aria-hidden="true">
        <div class="legend"><strong>Major projects</strong>
          <ul>
            <li>Salal, Bhakra Nangal, Sardar Sarovar, Hirakud, Tehri, Nagarjuna Sagar, Tungabhadra, Rana Pratap Sagar</li>
          </ul>
        </div>
        <div class="qblock"><strong>Practice — 5 × 2 marks</strong>
          <ol>
            <li>Which dam is on Narmada? — Sardar Sarovar.</li>
            <li>Which dam is on Sutlej? — Bhakra Nangal.</li>
            <li>Which dam is in Uttarakhand? — Tehri.</li>
            <li>Which is on Krishna? — Nagarjuna Sagar.</li>
            <li>Which is on Chambal? — Rana Pratap Sagar.</li>
          </ol>
        </div>
      </div>
    </div>

    <!-- Agriculture -->
    <div class="accordion">
      <button class="accordion-button" data-target="panel-agri" data-map="map-agri" aria-expanded="false">3. Agriculture — Major Areas & Producer States</button>
      <div id="panel-agri" class="panel" role="region" aria-hidden="true">
        <div class="legend"><strong>Crops & regions</strong>
          <ul>
            <li>Rice: West Bengal/Eastern coast; Wheat: Punjab/Haryana/UP; Tea: Assam; Coffee: Karnataka; Rubber: Kerala; Jute: West Bengal</li>
          </ul>
        </div>
        <div class="qblock"><strong>Practice — 5 × 2 marks</strong>
          <ol>
            <li>Largest tea producer? — Assam.</li>
            <li>Major coffee state? — Karnataka.</li>
            <li>Rubber leader? — Kerala.</li>
            <li>Jute major state? — West Bengal.</li>
            <li>Wheat belt examples? — Punjab, Haryana, UP.</li>
          </ol>
        </div>
      </div>
    </div>

    <!-- Minerals & Energy -->
    <div class="accordion">
      <button class="accordion-button" data-target="panel-minerals" data-map="map-minerals" aria-expanded="false">4. Minerals & Energy — Mines, Oilfields & Power Plants</button>
      <div id="panel-minerals" class="panel" role="region" aria-hidden="true">
        <div class="legend"><strong>Examples</strong>
          <ul>
            <li>Iron: Mayurbhanj, Bailadila, Bellary; Coal: Raniganj, Bokaro, Talcher; Oil: Digboi, Mumbai High; Power: Singrauli, Tarapur, Kalpakkam</li>
          </ul>
        </div>
        <div class="qblock"><strong>Practice — 5 × 2 marks</strong>
          <ol>
            <li>Bellary known for? — Iron ore.</li>
            <li>Digboi famous for? — Oil.</li>
            <li>Talcher known for? — Coal.</li>
            <li>Tarapur hosts? — Nuclear plant.</li>
            <li>Singrauli is known for? — Thermal power cluster.</li>
          </ol>
        </div>
      </div>
    </div>

    <!-- Manufacturing -->
    <div class="accordion">
      <button class="accordion-button" data-target="panel-industry" data-map="map-industry" aria-expanded="false">5. Manufacturing — Textiles, Steel & IT Parks</button>
      <div id="panel-industry" class="panel" role="region" aria-hidden="true">
        <div class="legend"><strong>Industry sites</strong>
          <ul>
            <li>Textiles: Mumbai, Surat, Kanpur, Coimbatore; Steel: Jamshedpur, Bokaro; IT: Bengaluru, Hyderabad</li>
          </ul>
        </div>
        <div class="qblock"><strong>Practice — 5 × 2 marks</strong>
          <ol>
            <li>Textile centres — Mumbai & Surat.</li>
            <li>Steel plants — Jamshedpur & Bokaro.</li>
            <li>IT hubs — Bengaluru & Hyderabad.</li>
            <li>Textile city in TN? — Coimbatore.</li>
            <li>Karnataka industrial region? — Vijayanagar.</li>
          </ol>
        </div>
      </div>
    </div>

    <!-- Lifelines -->
    <div class="accordion">
      <button class="accordion-button" data-target="panel-lifelines" data-map="map-lifelines" aria-expanded="false">6. Lifelines — Ports & Airports</button>
      <div id="panel-lifelines" class="panel" role="region" aria-hidden="true">
        <div class="legend"><strong>Ports & Airports</strong>
          <ul>
            <li>Ports: Kandla, Mumbai, Marmagao, New Mangalore, Kochi, Visakhapatnam, Paradip, Haldia; Airports: Amritsar, Delhi, Mumbai, Chennai, Kolkata, Hyderabad</li>
          </ul>
        </div>
        <div class="qblock"><strong>Practice — 5 × 2 marks</strong>
          <ol>
            <li>Give a west coast port: Kandla / Mumbai.</li>
            <li>Give an east coast port: Visakhapatnam / Paradip.</li>
            <li>International airport in Delhi: IGI.</li>
            <li>Major port in Kerala: Kochi.</li>
            <li>Port in Goa: Marmagao.</li>
          </ol>
        </div>
      </div>
    </div>

    <!-- History (Nationalism) -->
    <div class="accordion">
      <button class="accordion-button" data-target="panel-history" data-map="map-history" aria-expanded="false">7. History — Nationalism: Sessions & Movements</button>
      <div id="panel-history" class="panel" role="region" aria-hidden="true">
        <div class="legend"><strong>Events & Sites</strong>
          <ul>
            <li>Congress sessions: 1920 Calcutta (Kolkata), 1920 Nagpur, 1927 Madras (Chennai)</li>
            <li>Satyagraha: Champaran, Kheda, Ahmedabad mill workers; Jallianwala Bagh (Amritsar); Dandi (Salt March)</li>
          </ul>
        </div>
        <div class="qblock"><strong>Practice — 5 × 2 marks</strong>
          <ol>
            <li>Jallianwala Bagh location? — Amritsar (1919).</li>
            <li>Dandi March start? — Sabarmati Ashram (Ahmedabad).</li>
            <li>Who led Champaran? — Gandhi.</li>
            <li>1927 session held at? — Madras (Chennai).</li>
            <li>1920 session hosted in? — Calcutta (Kolkata).</li>
          </ol>
        </div>
      </div>
    </div>

  </aside>
</main>

<footer>
  <div>© Narayan Singh Tomar — all rights reserved. Contact:
    <a href="https://www.facebook.com/narayan.singh.90475/" target="_blank" rel="noreferrer">Facebook</a> |
    <a href="https://twitter.com/Narayansingh001" target="_blank" rel="noreferrer">X</a> |
    <a href="https://whatsapp.com/channel/0029VbBdYby5K3zSFC6KHx0M" target="_blank" rel="noreferrer">WhatsApp</a>
  </div>

  <div style="margin-top:10px;">
    <ins class="adsbygoogle" style="display:block; text-align:center;"
      data-ad-client="ca-pub-1738077068661575"
      data-ad-slot="1234567890"
      data-ad-format="auto"
      data-full-width-responsive="true"></ins>
    <script>(adsbygoogle = window.adsbygoogle || []).push({});</script>
  </div>
</footer>

<!-- === Google Maps JS API: replace YOUR_API_KEY with your real key === -->
<script src="https://maps.googleapis.com/maps/api/js?key=YOUR_API_KEY&callback=initMaps" async defer></script>

<!-- Google Translate widget (attempt to include many Indian languages) -->
<script type="text/javascript">
function googleTranslateElementInit() {
  new google.translate.TranslateElement({
    pageLanguage: 'en',
    // includedLanguages can list codes of many; here are common Indian languages plus Urdu etc.
    includedLanguages: 'hi,bn,te,ta,ml,kn,gu,mr,pa,or,as,ne,sd,ks,sa,mai,doi,kok,brx,sat,ur,si',
    layout: google.translate.TranslateElement.InlineLayout.SIMPLE
  }, 'google_translate_element');
}
</script>
<script type="text/javascript" src="//translate.google.com/translate_a/element.js?cb=googleTranslateElementInit"></script>

<script>
/* ============================
   Marker data (approx lat,long)
   ============================ */

const MARKERS = {
  soils: [
    {pos:[25.6,85.1], title:'Alluvial soils — Indo-Gangetic Plains', info:'Fertile river-deposited soils; rice & wheat.'},
    {pos:[21.15,79.09], title:'Black / Regur soil (Nagpur region)', info:'Moisture-retaining; ideal for cotton.'},
    {pos:[17.7,83.3], title:'Red soil (Visakhapatnam/Telangana)', info:'Found on old crystalline rocks; millets & pulses.'},
    {pos:[15.5,74.0], title:'Laterite soil (Western Ghats)', info:'High rainfall plantations.'},
    {pos:[26.9,70.9], title:'Desert soil (Rajasthan)', info:'Arid sandy soils.'}
  ],
  water: [
    {pos:[33.0,75.2], title:'Salal Dam (Chenab)', info:'Chenab — Jammu & Kashmir'},
    {pos:[31.4,76.4], title:'Bhakra Nangal', info:'Sutlej — Himachal/Punjab'},
    {pos:[22.3,73.7], title:'Sardar Sarovar', info:'Narmada — Gujarat side'},
    {pos:[21.4,83.8], title:'Hirakud', info:'Mahanadi — Odisha'},
    {pos:[30.4,78.5], title:'Tehri Dam', info:'Bhagirathi — Uttarakhand'},
    {pos:[16.52,80.03], title:'Nagarjuna Sagar', info:'Krishna — Telangana/Andhra'},
    {pos:[15.1,76.9], title:'Tungabhadra', info:'Karnataka/Andhra'},
    {pos:[25.1,76.6], title:'Rana Pratap Sagar', info:'Chambal — Rajasthan/MP'}
  ],
  agri: [
    {pos:[22.6,88.4], title:'Rice belt — West Bengal', info:'Coastal rice region'},
    {pos:[30.9,76.8], title:'Wheat belt — Punjab/Haryana/UP', info:'Major wheat region'},
    {pos:[26.8,80.9], title:'Sugarcane — Uttar Pradesh', info:'Sugarcane area'},
    {pos:[26.0,91.7], title:'Tea — Assam', info:'Tea producing region'},
    {pos:[12.5,75.6], title:'Coffee — Karnataka (Coorg)', info:'Coffee plantations'},
    {pos:[9.6,76.5], title:'Rubber — Kerala', info:'Rubber plantations'},
    {pos:[22.7,88.4], title:'Jute — West Bengal', info:'Jute producing area'}
  ],
  minerals: [
    {pos:[21.9,86.5], title:'Mayurbhanj (Iron ore)', info:'Iron ore — Odisha'},
    {pos:[19.3,83.4], title:'Bailadila / Durg (Iron ore)', info:'Chhattisgarh iron ore belt'},
    {pos:[15.14,76.92], title:'Bellary / Kudremukh (Iron ore)', info:'Karnataka iron ore'},
    {pos:[23.6,87.1], title:'Raniganj (Coal)', info:'Raniganj coalfields (WB)'},
    {pos:[23.7,86.15], title:'Bokaro (Coal & Steel)', info:'Bokaro — coal & steel'},
    {pos:[20.9,85.0], title:'Talcher (Coal)', info:'Talcher coalfield (Odisha)'},
    {pos:[11.6,79.5], title:'Neyveli (Lignite)', info:'Neyveli — lignite (TN)'},
    {pos:[27.3,95.0], title:'Digboi (Oil)', info:'Digboi — oil (Assam)'},
    {pos:[19.1,72.8], title:'Mumbai High (Offshore oil)', info:'Offshore oilfield'},
    {pos:[22.4,73.1], title:'Ankaleshwar / Kalol (Oil & Gas)', info:'Gujarat oil/gas'}
  ],
  industry: [
    {pos:[19.07,72.87], title:'Mumbai (Textiles & Industry)', info:'Historic textile & commercial centre'},
    {pos:[21.19,72.83], title:'Surat (Textiles)', info:'Major textile & diamond hub'},
    {pos:[26.45,80.34], title:'Kanpur (Textiles)', info:'Textile & leather industries'},
    {pos:[11.0,77.0], title:'Coimbatore (Textiles)', info:'Textile & engineering'},
    {pos:[22.8,86.2], title:'Jamshedpur / Bokaro (Steel)', info:'Major steel plants'},
    {pos:[12.97,77.59], title:'Bengaluru (IT hub)', info:'Major IT & startup hub'},
    {pos:[17.3850,78.4867], title:'Hyderabad (IT hub)', info:'IT & biotech hub'}
  ],
  lifelines: [
    {pos:[23.0,70.2], title:'Kandla Port', info:'Gujarat port'},
    {pos:[18.95,72.82], title:'Mumbai Port', info:'Mumbai commercial port'},
    {pos:[15.4,73.8], title:'Marmagao (Goa)', info:'Goa port'},
    {pos:[12.9,74.9], title:'New Mangalore', info:'Karnataka port'},
    {pos:[9.96,76.24], title:'Kochi Port', info:'Kerala port'},
    {pos:[17.7,83.3], title:'Visakhapatnam Port', info:'Andhra port'},
    {pos:[28.5562,77.1000], title:'Indira Gandhi Intl (Delhi)', info:'IGI Airport'},
    {pos:[19.09,72.87], title:'Chhatrapati Shivaji (Mumbai)', info:'Mumbai airport'},
    {pos:[12.9941,80.1709], title:'Chennai International', info:'Chennai airport'},
    {pos:[22.6540,88.4467], title:'Kolkata (Netaji)', info:'Kolkata airport'}
  ],
  history: [
    {pos:[22.57,88.36], title:'1920 Calcutta (Kolkata) — Congress session', info:'1920 session (INC)'},
    {pos:[21.15,79.09], title:'1920 Nagpur — Congress session', info:'1920 session'},
    {pos:[13.08,80.28], title:'1927 Madras (Chennai) — Congress session', info:'1927 session'},
    {pos:[26.9,84.5], title:'Champaran (Satyagraha)', info:'Champaran site'},
    {pos:[23.63,72.12], title:'Kheda (Satyagraha)', info:'Kheda site'},
    {pos:[31.62,74.87], title:'Jallianwala Bagh (Amritsar)', info:'1919 massacre site'},
    {pos:[23.0689,72.5662], title:'Sabarmati Ashram', info:'Start of Salt Satyagraha'},
    {pos:[20.95,72.98], title:'Dandi (Salt March destination)', info:'Dandi - 1930'}
  ]
};

/* Track created maps */
const createdMaps = {};

/* Called by Google Maps API (callback) */
function initMaps() {
  // placeholder — maps are created lazily when user opens accordions
  console.log('Google Maps API loaded. Open an accordion to initialize each map.');
}

/* Create a map instance for the container and add markers */
function createMapInstance(containerId, key) {
  if (createdMaps[containerId]) return createdMaps[containerId];

  const el = document.getElementById(containerId);
  // create map
  const map = new google.maps.Map(el, {
    center: { lat: 22.0, lng: 80.0 },
    zoom: 5,
    mapTypeId: google.maps.MapTypeId.ROADMAP,
    fullscreenControl: true
  });

  // add markers
  const infoWindow = new google.maps.InfoWindow();
  const bounds = new google.maps.LatLngBounds();

  (MARKERS[key] || []).forEach(m => {
    const marker = new google.maps.Marker({
      position: { lat: m.pos[0], lng: m.pos[1] },
      map: map,
      title: m.title
    });
    marker.addListener('click', () => {
      infoWindow.setContent('<strong>' + m.title + '</strong><br>' + m.info);
      infoWindow.open(map, marker);
    });
    // hover tooltip uses title property (native)
    bounds.extend(marker.position);
  });

  if (!bounds.isEmpty) {
    map.fitBounds(bounds);
    // if map too zoomed, set a min zoom
    const listener = google.maps.event.addListener(map, "idle", function() {
      if (map.getZoom() > 8) map.setZoom(6);
      google.maps.event.removeListener(listener);
    });
  }

  createdMaps[containerId] = map;
  // mark accessibility
  el.setAttribute('aria-hidden', 'false');
  return map;
}

/* Show/hide map frames and initialize map on demand */
function showMap(mapId, markersKey) {
  // Hide all frames
  document.querySelectorAll('.map-frame').forEach(d => {
    d.classList.remove('active');
    d.setAttribute('aria-hidden','true');
  });
  // Show selected
  const el = document.getElementById(mapId);
  el.classList.add('active');
  el.setAttribute('aria-hidden','false');

  // Initialize if Google API available
  if (window.google && google.maps) {
    createMapInstance(mapId, markersKey);
  } else {
    // API not available
    el.innerHTML = '<div style="display:flex;align-items:center;justify-content:center;height:100%;color:#a00">Google Maps API not loaded. Ensure your API key is valid and the script URL includes it.</div>';
  }
}

/* Accordion behavior */
document.querySelectorAll('.accordion-button').forEach(btn => {
  btn.setAttribute('aria-expanded','false');
  btn.addEventListener('click', function() {
    const target = this.getAttribute('data-target');
    const mapId = this.getAttribute('data-map');

    // collapse all panels
    document.querySelectorAll('.panel').forEach(p => p.classList.remove('show'));
    document.querySelectorAll('.accordion-button').forEach(b => b.setAttribute('aria-expanded','false'));

    // hide all maps
    document.querySelectorAll('.map-frame').forEach(d => d.classList.remove('active'));

    // toggle
    const panel = document.getElementById(target);
    const expanded = this.getAttribute('aria-expanded') === 'true';

    if (!expanded) {
      panel.classList.add('show');
      this.setAttribute('aria-expanded','true');
      // determine markers key
      let key = '';
      switch(mapId) {
        case 'map-soils': key = 'soils'; break;
        case 'map-water': key = 'water'; break;
        case 'map-agri': key = 'agri'; break;
        case 'map-minerals': key = 'minerals'; break;
        case 'map-industry': key = 'industry'; break;
        case 'map-lifelines': key = 'lifelines'; break;
        case 'map-history': key = 'history'; break;
        default: key = 'soils';
      }
      // show map frame and init
      showMap(mapId, key);
    } else {
      panel.classList.remove('show');
      this.setAttribute('aria-expanded','false');
      // hide maps
      document.querySelectorAll('.map-frame').forEach(d => d.classList.remove('active'));
    }
  });
});

/* If Google API fails to load in 8 seconds, show message in frames */
setTimeout(() => {
  if (!window.google || !google.maps) {
    document.querySelectorAll('.map-frame').forEach(el => {
      el.innerHTML = '<div style="display:flex;align-items:center;justify-content:center;height:100%;color:#a33">Google Maps API could not be loaded. Check your API key, billing and referrer restrictions. Using an iframe-hosted copy often avoids Blogger script stripping.</div>';
      el.classList.add('active');
    });
  }
}, 8000);
</script>

</body>
</html>