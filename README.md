<!DOCTYPE html>

<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>College Gallery</title>
<style>
  body { font-family: Arial, sans-serif; background: #f0f2f5; margin: 0; }
  header { background: #4e73df; color: white; padding: 15px; text-align: center; }
  nav { display: flex; justify-content: center; gap: 20px; margin: 10px 0; display:flex; gap:200px;}
  nav a { text-decoration: none; color: #4e73df; font-weight: bold; }
  .container { max-width: 900px; margin: auto; padding: 20px; background: white; border-radius: 10px; box-shadow: 0 5px 15px rgba(0,0,0,0.1);}
  #media-slider { position: relative; overflow: hidden; height: 400px; border-radius: 10px; margin-bottom: 20px; display: flex; align-items: center; justify-content: center; background: #eee;}
  #media-slider img, #media-slider video { max-width: 100%; max-height: 100%; display: none; border-radius: 10px;}
  #media-slider .active { display: block; }
  .buttons { text-align: center; margin-bottom: 20px; }
  .buttons button { padding: 10px 20px; margin: 0 10px; background: #4e73df; color: white; border: none; border-radius: 5px; cursor: pointer; }
  #uploadForm { display: flex; flex-direction: column; gap: 10px; }
  #uploadForm input { padding: 10px; }
  .floating-bg{
    
background: #8e9eab;  /* fallback for old browsers */
background: -webkit-linear-gradient(to top, #eef2f3, #8e9eab);  /* Chrome 10-25, Safari 5.1-6 */
background: linear-gradient(to top, #eef2f3, #8e9eab); /* W3C, IE 10+/ Edge, Firefox 16+, Chrome 26+, Opera 12+, Safari 7+ */

  }
  
  header{
    background: #41295a;  /* fallback for old browsers */
background: -webkit-linear-gradient(to bottom, #2F0743, #41295a);  /* Chrome 10-25, Safari 5.1-6 */
background: linear-gradient(to bottom, #2F0743, #41295a); /* W3C, IE 10+/ Edge, Firefox 16+, Chrome 26+, Opera 12+, Safari 7+ */


  }
</style>
</head>
<body>
<div class="floating-bg">
  
<header>
  <h1>LET'S STORE OUR COLLEGE MEMORIES❤️</h1>
</header>

<nav>
  <a href="#home">Home</a>
  <a href="#gallery">Gallery</a>
  <a href="#upload">Upload</a>
</nav>

<div class="container" id="home">
  <h2>STORE MEMORY OF OUR FRIENDSHIP❤️ </h2>
  <p>its specially made for our NEXO's group that we can upload our picture here</p>
</div>

<div class="container" id="gallery">
  <h2>Gallery</h2>
  <div id="media-slider"></div>
  <div class="buttons">
    <button onclick="prevMedia()">Prev</button>
    <button onclick="nextMedia()">Next</button>
    <button onclick="downloadMedia()">Download</button>
    <button onclick="deleteMedia()">Delete</button>
  </div>
</div>

<div class="container" id="upload">
  <h2>Upload Media</h2>
  <form id="uploadForm">
    <input type="file" id="mediaInput" placeholder="choose file" accept="image/*,video/*">
    <button type="button" onclick="uploadMedia()">Upload</button>
  </form>
  </div>
</div>

<script>
let media = JSON.parse(localStorage.getItem('media')) || [];
let currentIndex = 0;

function renderSlider() {
  const slider = document.getElementById('media-slider');
  slider.innerHTML = '';
  if(media.length === 0) return;
  media.forEach((item, index) => {
    let element;
    if(item.type.startsWith('image')) {
      element = document.createElement('img');
      element.src = item.data;
    } else if(item.type.startsWith('video')) {
      element = document.createElement('video');
      element.src = item.data;
      element.controls = true;
    }
    if(index === currentIndex) element.classList.add('active');
    slider.appendChild(element);
  });
}

function nextMedia() { if(media.length===0) return; currentIndex = (currentIndex+1)%media.length; renderSlider(); }
function prevMedia() { if(media.length===0) return; currentIndex = (currentIndex-1+media.length)%media.length; renderSlider(); }
function downloadMedia() {
  if(media.length===0) return;
  const link = document.createElement('a');
  link.href = media[currentIndex].data;
  const ext = media[currentIndex].type.startsWith('image') ? 'png' : 'mp4';
  link.download = `college_media.${ext}`;
  link.click();
}
function deleteMedia() {
  if(media.length===0) return;
  if(confirm('Are you sure you want to delete this media?')) {
    media.splice(currentIndex, 1);
    localStorage.setItem('media', JSON.stringify(media));
    currentIndex = currentIndex >= media.length ? media.length - 1 : currentIndex;
    renderSlider();
  }
}

function uploadMedia() {
  const file = document.getElementById('mediaInput').files[0];
  if(!file) return alert('Select a file!');
  const reader = new FileReader();
  reader.onload = function(e) {
    media.push({ data: e.target.result, type: file.type });
    localStorage.setItem('media', JSON.stringify(media));
    currentIndex = media.length-1;
    renderSlider();
    alert('Media Uploaded!');
  };
  reader.readAsDataURL(file);
}

// Initialize
renderSlider();
</script>

</body>
</html>
