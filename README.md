# workportfolio
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Anubhav Mondal | Urban Planning and GeoAI Research</title>
<meta name="description" content="Academic portfolio of Anubhav Mondal: urban and regional planner and GeoAI researcher applying remote sensing and deep learning to urban change.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Newsreader:ital,opsz,wght@0,6..72,400;0,6..72,600;1,6..72,400&family=Public+Sans:wght@400;500;600&display=swap" rel="stylesheet">
<style>
:root{color-scheme:light;--bg:#fcfcfa;--ink:#262b2e;--mute:#6a7377;--line:#e6e8e3;--acc:#3a6f86;--soft:#f3f4f0}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{margin:0;background:var(--bg);color:var(--ink);font:17px/1.65 "Newsreader",Georgia,serif}
a{color:var(--acc)}
a:focus-visible{outline:2px solid var(--acc);outline-offset:3px}
.wrap{max-width:860px;margin:0 auto;padding:0 24px}
nav{position:sticky;top:0;background:#fff;border-bottom:1px solid var(--line);z-index:5;font:500 14px "Public Sans",sans-serif}
nav .wrap{display:flex;gap:20px;overflow-x:auto;padding-top:12px;padding-bottom:12px;white-space:nowrap}
nav a{text-decoration:none;color:var(--mute)}
nav a:hover{color:var(--acc)}
header{padding:72px 0 40px;display:grid;grid-template-columns:1fr 170px;gap:32px;align-items:center}
h1{font-size:clamp(2.4rem,6vw,3.6rem);line-height:1.05;margin:0 0 8px;font-weight:600;letter-spacing:-.02em}
.role{font:500 15px "Public Sans",sans-serif;color:var(--acc);margin:0 0 20px}
.links{font:400 14px "Public Sans",sans-serif;display:flex;flex-wrap:wrap;gap:6px 18px;margin-top:16px}
.photo{width:170px;height:210px;border-radius:4px;object-fit:cover;background:var(--soft);border:1px solid var(--line)}
section{padding:36px 0;border-top:1px solid var(--line)}
h2{font-size:1.6rem;margin:0 0 20px;font-weight:600}
h3{font-size:1.1rem;margin:0;font-weight:600}
.row{display:grid;grid-template-columns:130px 1fr;gap:4px 24px;margin-bottom:20px}
.when{font:400 14px "Public Sans",sans-serif;color:var(--mute);padding-top:4px}
.row p,.row ul{margin:4px 0}
ul{padding-left:20px}
li{margin:3px 0}
.chips{display:flex;flex-wrap:wrap;gap:8px;padding:0;list-style:none}
.chips li{font:400 14px "Public Sans",sans-serif;border:1px solid var(--line);background:#fff;padding:4px 12px;border-radius:99px;margin:0}
figure{margin:14px 0}
figure img{width:100%;border:1px solid var(--line);border-radius:4px;display:block}
figcaption{font:400 13px "Public Sans",sans-serif;color:var(--mute);margin-top:6px}
.todo{background:var(--soft);padding:0 4px}
.status{font:400 14px "Public Sans",sans-serif;color:var(--mute);margin:0}
.btns{display:flex;gap:12px;margin:18px 0 6px}
.btn{font:500 14px "Public Sans",sans-serif;padding:9px 18px;border:1px solid var(--acc);border-radius:4px;text-decoration:none;color:var(--acc)}
.btn.pri{background:var(--acc);color:#fff}
#education .row{position:relative;border-left:2px solid var(--line);padding-left:22px;margin-left:4px}
#education .row::before{content:"";position:absolute;left:-6px;top:10px;width:10px;height:10px;border-radius:50%;background:var(--acc)}
footer{padding:36px 0 60px;border-top:1px solid var(--line);font:400 14px "Public Sans",sans-serif;color:var(--mute)}
@media(max-width:640px){header{grid-template-columns:1fr}.photo{order:-1}.row{grid-template-columns:1fr}}
</style>
</head>
<body>
<nav><div class="wrap">
<a href="#about">About</a><a href="#research">Research</a><a href="#education">Education</a><a href="#publications">Publications</a><a href="#projects">Projects</a><a href="#awards">Awards</a><a href="#experience">Experience</a><a href="#skills">Skills</a><a href="#cv">CV</a><a href="#contact">Contact</a>
</div></nav>

<main class="wrap">
<header>
<div>
<h1>Anubhav Mondal</h1>
<p class="role">Urban and Regional Planner · GeoAI and GIS Researcher</p>
<p>Detecting and explaining physical and functional change in cities with remote sensing and deep learning.</p>
<p class="status">Applying for PhD admission · Planner Analyst, Tractebel Engineering</p>
<div class="btns"><a class="btn pri" href="cv.pdf">Download CV</a><a class="btn" href="#contact">Get in touch</a></div>
<div class="links">
<a href="https://orcid.org/0009-0000-0488-5895">ORCID</a>
<a href="#">Google Scholar</a>
<a href="#">ResearchGate</a>
<a href="#">LinkedIn</a>
<a href="https://github.com/nbhvmondal-source">GitHub</a>
<a href="#">GeoMind Journal</a>
</div>
</div>
<img class="photo" src="images/profile.jpg" alt="Portrait of Anubhav Mondal" onerror="this.style.visibility='hidden'">
</header>

<section id="about">
<h2>About</h2>
<p>I work where urban planning meets geospatial AI. My research detects and explains physical and functional change in cities, mostly through remote sensing and deep learning, and I am moving toward street-level imagery and crowdsourced data. For two years I have applied these methods to master plans and detailed project reports for Indian development authorities. I now want to take the research questions behind that work further in a PhD.</p>
</section>

<section id="research">
<h2>Research</h2>
<p>My work asks how cities change physically and functionally, and how that change can be detected, measured and explained at scale.</p>
<div class="row"><div class="when">Direction 1</div><div><h3>Urban change detection with deep learning</h3>
<p>Segmentation and detection models on satellite, drone and point cloud data for land cover, roads and settlement growth.</p></div></div>
<div class="row"><div class="when">Direction 2</div><div><h3>Street-level imagery and crowdsourced data</h3>
<p>Moving from overhead views to the street to read functional change: land use, informality and green infrastructure.</p></div></div>
<div class="row"><div class="when">Direction 3</div><div><h3>Environmental planning and wetlands</h3>
<p>Wetland conservation, flood risk and sprawl impacts, from the East Kolkata Wetlands and Bhoj Wetland to Indian lakes and catchments.</p></div></div>
<ul class="chips"><li>Remote sensing</li><li>GeoAI</li><li>Informal settlements</li><li>Green infrastructure</li><li>Flood risk</li></ul>
</section>

<section id="education">
<h2>Education</h2>
<div class="row"><div class="when">2022–2024</div><div>
<h3>Master of Planning (Regional Planning)</h3>
<p>School of Planning and Architecture, Delhi</p>
<p>Thesis: <em>Geospatial AI for wetland conservation, case study of Bhoj Wetland, Bhopal.</em> Supervisor: <span class="todo">[add name]</span></p></div></div>
<div class="row"><div class="when">2020–2022</div><div>
<h3>Master of Arts (Geography)</h3>
<p>Delhi School of Economics, University of Delhi</p>
<p>Dissertation: <em>Land use and land cover change and livelihood security in the East Kolkata Wetlands.</em> Supervisor: <span class="todo">[add name]</span></p></div></div>
<div class="row"><div class="when">to 2019</div><div>
<h3>Bachelor of Science (Geography)</h3>
<p>Presidency University, Kolkata</p></div></div>
</section>

<section id="publications">
<h2>Publications and presentations</h2>
<div class="row"><div class="when">2026</div><div>
<p>Mondal, A. (2026). Informal settlements in urban landscapes: drivers, issues, and pathways toward inclusive urban development, through the lens of Chandigarh. <em>Cadernos de Pós-Graduação em Direito Político e Econômico</em>, 26(2). ISSN 1678-2127.</p></div></div>
<div class="row"><div class="when">Oct 2026</div><div>
<p>Urban typology, green infrastructure and environmental sustainability: a GIS-based comparative analysis of six neighbourhoods in India's National Capital Region. 3rd International Conference on Wellness, Chhatrapati Shahu Ji Maharaj University, Kanpur. <strong>First Prize.</strong></p></div></div>
</section>

<section id="projects">
<h2>Selected research and project work</h2>
<p>Applied work from planning practice. Each project is a testbed for a research question on urban change.</p>

<div class="row"><div class="when">2024–now</div><div>
<h3>Master Plan 2041, New Agra Urban Center (YEIDA)</h3>
<p>Mask R-CNN road detection across 44 villages, GeoAI growth-corridor prediction, land suitability and flood susceptibility mapping.</p>
<figure><img src="images/agra-road-detection.png" alt="Village roads detected by Mask R-CNN" onerror="this.closest('figure').hidden=true"><figcaption>Village roads detected with Mask R-CNN.</figcaption></figure></div></div>

<div class="row"><div class="when">2024–now</div><div>
<h3>DPRs for Tehri Lake and Catchment (Uttarakhand)</h3>
<p>Satellite image classification, change detection, catchment and ecological zoning, GeoAI heritage assessment.</p>
<figure><img src="images/tehri-change-detection.png" alt="Land cover change around Tehri Lake" onerror="this.closest('figure').hidden=true"><figcaption>Land cover change around Tehri Lake.</figcaption></figure></div></div>

<div class="row"><div class="when">2024–now</div><div>
<h3>Lake Zone of Drain No. 10 (Bhubaneswar)</h3>
<p>Watershed delineation, GeoAI-assisted 3D flood models, machine-learning land cover from multi-temporal imagery.</p>
<figure><img src="images/bhubaneswar-flood.png" alt="3D flood model, Bhubaneswar" onerror="this.closest('figure').hidden=true"><figcaption>3D flood model.</figcaption></figure></div></div>

<div class="row"><div class="when">2024–now</div><div>
<h3>Harnandipuram Township DPR (Ghaziabad)</h3>
<p>3D city models from drone photogrammetry and Gaussian Splatting; WebGIS with automated data refresh.</p>
<figure><img src="images/harnandipuram-3d.png" alt="3D model of Harnandipuram" onerror="this.closest('figure').hidden=true"><figcaption>3D model from drone photogrammetry.</figcaption></figure></div></div>

<div class="row"><div class="when">2024–now</div><div>
<h3>Other projects</h3>
<ul><li>Donakonda Industrial Hub (NICDIT): AI population forecast, multi-criteria land suitability, automated Python workflows.</li>
<li>Kedarnath and Vijayawada ropeways: point-cloud classification, terrain, viewshed and line-of-sight analysis.</li></ul></div></div>

<div class="row"><div class="when">2023</div><div>
<h3>Universal Design Innovation for Heritage (Ministry of Education)</h3>
<p>Research intern, SPA Bhopal. GIS pedestrian accessibility mapping and object detection on drone imagery to plan barrier-free routes.</p></div></div>

<div class="row"><div class="when">2022–2024</div><div>
<h3>SPA Delhi studio and editorial work</h3>
<p>Lucknow Metropolitan Regional Plan 2043, Parseoni Block Development Plan 2043, Jalna ODP 2043. Report editor for the Jalna ODP and Lucknow Regional Plan.</p></div></div>
</section>

<section id="awards">
<h2>Awards</h2>
<div class="row"><div class="when">2026</div><div><p>First Prize, 3rd International Conference on Wellness, Kanpur.</p></div></div>
<div class="row"><div class="when">2025</div><div><p>Winner, IIT Bombay FOSSEE Mapathon. Sprawl-induced environmental degradation in Coimbatore.</p></div></div>
<div class="row"><div class="when">2023</div><div><p>IIT Bombay FOSSEE Mapathon. Machine-learning flood risk assessment, Brahmaputra, Tezpur Block, Assam.</p></div></div>
<div class="row"><div class="when">2022</div><div><p>UGC-NET qualified (Assistant Professor eligibility).</p></div></div>
</section>

<section id="experience">
<h2>Professional experience</h2>
<div class="row"><div class="when">Sep 2024–now</div><div>
<h3>Planner Analyst, and Research and Innovation (internal)</h3>
<p>Tractebel Engineering Pvt. Ltd., Gurugram</p>
<ul><li>GIS, GeoAI and WebGIS on master plans, DPRs and infrastructure projects for authorities across India.</li>
<li>Lead internal work on AI and GeoAI methods for geoinformatics.</li>
<li>Built a workforce-optimisation agent and contributed to Urban GPT and department-level AI agents.</li></ul></div></div>
</section>

<section id="skills">
<h2>Technical skills</h2>
<div class="row"><div class="when">Programming</div><div>Python (GeoPandas, Shapely, Rasterio, scikit-learn, pandas, Plotly, ArcPy), SQL, PostgreSQL/PostGIS, Google Earth Engine, Google Colab</div></div>
<div class="row"><div class="when">Deep learning</div><div>UNET, Mask R-CNN, YOLO, ResNet, SSD on satellite, drone and point cloud data</div></div>
<div class="row"><div class="when">GIS and RS</div><div>QGIS, ArcGIS Pro, ERDAS Imagine, Global Mapper, drone photogrammetry</div></div>
<div class="row"><div class="when">Web and data</div><div>REST and feature services, spatial ETL, JavaScript (Leaflet, ArcGIS Maps SDK), dashboards</div></div>
<h3 style="margin-top:28px">Training</h3>
<ul><li>Geospatial Technology for Climate Smart Agriculture, IIRS, 2023</li>
<li>Basics of Remote Sensing, GIS and GNSS, IIRS, 2020</li>
<li>Python Using AI workshop, 2025</li></ul>
</section>
<section id="cv">
<h2>Curriculum vitae</h2>
<p>The full CV, with supervisors and referees, is available as a PDF.</p>
<div class="btns"><a class="btn pri" href="cv.pdf">Download CV (PDF)</a></div>
</section>
</main>

<footer id="contact"><div class="wrap">
<p><strong>Contact:</strong> <a href="mailto:manubhavmondal@gmail.com">manubhavmondal@gmail.com</a> · ORCID 0009-0000-0488-5895 · Kolkata, West Bengal, India</p>
<p>© 2026 Anubhav Mondal</p>
</div></footer>
</body>
</html>
