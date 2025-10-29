# dhl-tracking
Package tracking link
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>DHI Express Demo – Tracking JD0015528025</title>
<style>
  body{margin:0;font-family:system-ui,Roboto,Arial;background:#fff;color:#111;}
  header{background:#ffcc00;color:#b30000;padding:14px 16px;font-weight:700;font-size:20px;text-align:center;}
  .sub{font-size:13px;color:#222;}
  .card{padding:16px;margin:12px;border-radius:10px;background:#fafafa;box-shadow:0 2px 6px rgba(0,0,0,0.08);}
  .tracking{font-size:28px;font-weight:700;margin:8px 0;text-align:center;}
  .status{font-weight:600;text-align:center;margin-bottom:10px;}
  .progressbar{height:8px;background:#eee;border-radius:5px;overflow:hidden;margin:0 20px;}
  .progress{height:8px;background:#e30613;width:60%;animation:move 4s linear infinite alternate;}
  @keyframes move{0%{width:50%;}100%{width:70%;}}
  .info{display:grid;grid-template-columns:1fr 1fr;gap:8px;font-size:14px;margin-top:10px;}
  .info div{background:#fff;padding:10px;border-radius:6px;box-shadow:0 1px 3px rgba(0,0,0,0.05);}
  .timeline{margin-top:16px;font-size:14px;}
  .timeline li{margin:6px 0;}
  .mapouter{position:relative;text-align:right;height:260px;width:100%;margin-top:10px;}
  .gmap_canvas{overflow:hidden;background:none!important;height:260px;width:100%;}
  button{display:block;width:90%;margin:20px auto;padding:10px;background:#e30613;color:#fff;
    border:none;border-radius:8px;font-size:15px;font-weight:600;cursor:pointer;}
  footer{text-align:center;font-size:12px;color:#666;padding:20px 0;}
</style>
</head>
<body>

<header>DHI Express Demo<br><span class="sub">Shipment Tracking</span></header>

<div class="card">
  <div class="tracking">JD0015528025</div>
  <div class="status">Status: In Transit</div>
  <div class="progressbar"><div class="progress"></div></div>

  <div class="info">
    <div><strong>From:</strong><br>Mexico</div>
    <div><strong>To:</strong><br>Frisco, Texas</div>
    <div><strong>Sent Date:</strong><br>Oct 18 2025</div>
    <div><strong>Expected Delivery:</strong><br>Oct 30 2025</div>
  </div>

  <ul class="timeline">
    <li>Picked up – Mexico</li>
    <li>Departed origin facility</li>
    <li>Arrived destination facility – Frisco TX</li>
    <li>Out for delivery (pending)</li>
  </ul>

  <div class="mapouter">
    <div class="gmap_canvas">
      <iframe width="100%" height="260" id="gmap_canvas"
        src="https://www.google.com/maps/embed/v1/directions?key=YOUR_API_KEY&origin=Mexico&destination=Frisco,Texas"
        frameborder="0" scrolling="no"></iframe>
    </div>
  </div>

  <button onclick="alert('Demo only – no live tracking available.')">Track Another Package</button>
</div>

<footer>Demo page generated for display purposes only.</footer>

</body>
</html>
