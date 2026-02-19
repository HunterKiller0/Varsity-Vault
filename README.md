# Varsity-Vault
Varsity Vault MVP - Basketball practice
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Varsity Vault - Highlight Tracker</title>
<style>
body { font-family: Arial; background: #111; color: #fff; text-align:center; }
button { padding:10px 20px; margin:5px; background:#ff3; border:none; cursor:pointer; font-weight:bold; }
input { margin:5px; padding:5px; width:80%; max-width:300px; }
.container { max-width:600px; margin:auto; }
.clip-preview { margin-top:10px; width:100%; }
.highlight-list { text-align:left; margin-top:10px; }
h1, h2 { color:#ff3; }
</style>
</head>
<body>
<h1>Varsity Vault - Highlight Tracker</h1>

<div class="container">
  <h2>Upload Practice Clip</h2>
  <input type="file" id="clipInput" accept="video/*">
  <video id="clipPreview" class="clip-preview" controls></video>

  <h2>Tag Highlights</h2>
  <button onclick="tagHighlight('Shot Made')">Shot Made</button>
  <button onclick="tagHighlight('Shot Missed')">Shot Missed</button>
  <button onclick="tagHighlight('Rebound')">Rebound</button>
  <button onclick="tagHighlight('Vertical Jump')">Vertical Jump</button>

  <h2>Highlights</h2>
  <ul id="highlightList" class="highlight-list"></ul>

  <h2>Export Highlight Stats</h2>
  <button onclick="exportHighlights()">Export #watchthisclip CSV</button>
</div>

<script>
let highlights = [];
const video = document.getElementById('clipPreview');

document.getElementById('clipInput').addEventListener('change', function(e){
  const file = e.target.files[0];
  video.src = URL.createObjectURL(file);
});

function tagHighlight(type){
  const time = video.currentTime.toFixed(2);
  highlights.push({type, time});
  updateHighlightList();
}

function updateHighlightList(){
  const list = document.getElementById('highlightList');
  list.innerHTML = '';
  highlights.forEach((h, index) => {
    const li = document.createElement('li');
    li.innerText = `${index+1}. ${h.type} at ${h.time}s`;
    list.appendChild(li);
  });
}

function exportHighlights(){
  if(highlights.length === 0){
    alert("No highlights to export!");
    return;
  }
  let csv = 'Type,Time(s)\n';
  highlights.forEach(h => { csv += `${h.type},${h.time}\n`; });
  const blob = new Blob([csv], {type: 'text/csv'});
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = 'VarsityVault_Highlights.csv';
  a.click();
  alert('#watchthisclip highlights exported!');
}
</script>
</body>
</html>
