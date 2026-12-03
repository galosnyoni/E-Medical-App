# E-Medical-App
medical studying app

<div class="container hidden" id="dashboard">
  <h2>Welcome to E-Medical App</h2>
  <p id="userEmail"></p>

  <h2>Anatomy Learning</h2>
  <p>Select a subject to begin studying.</p>

  <div class="card">
    <h3>1. Osteology</h3>
    <p>Study bones of the human skeleton.</p>
    <button onclick="showTopic('Osteology')">Open Notes</button>
  </div>

  <div class="card">
    <h3>2. Arthrology</h3>
    <p>Study joints and articulations.</p>
    <button onclick="showTopic('Arthrology')">Open Notes</button>
  </div>

  <div class="card">
    <h3>3. Myology</h3>
    <p>Study muscles of the human body.</p>
    <button onclick="showTopic('Myology')">Open Notes</button>
  </div>

  <div class="card">
    <h3>4. Neuroanatomy</h3>
    <p>Study the brain, spinal cord and nerves.</p>
    <button onclick="showTopic('Neuroanatomy')">Open Notes</button>
  </div>

  <div class="card">
    <h3>5. Cardiovascular System</h3>
    <p>Study the heart and blood vessels.</p>
    <button onclick="showTopic('Cardiovascular System')">Open Notes</button>
  </div>

  <div class="card">
    <h3>6. Respiratory System</h3>
    <p>Study the respiratory organs.</p>
    <button onclick="showTopic('Respiratory System')">Open Notes</button>
  </div>

  <div id="topicContent" class="card hidden">
    <h2 id="topicTitle"></h2>
    <p id="topicDescription"></p>
    <button onclick="closeTopic()">Back to Anatomy</button>
  </div>

  <button onclick="logout()">Logout</button>
</div>

<script>
function showTopic(topic) {
  document.getElementById("topicTitle").textContent = topic;
  document.getElementById("topicDescription").textContent =
    "Lecture notes and learning materials for " + topic +
    " will be available here.";
  document.getElementById("topicContent").classList.remove("hidden");
}

function closeTopic() {
  document.getElementById("topicContent").classList.add("hidden");
}
</script>
