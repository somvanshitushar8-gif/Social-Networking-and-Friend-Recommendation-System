# Social-Networking-and-Friend-Recommendation-System
A6 PROJECT
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ConnectHub - Friend Recommendation System</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: #f1f5f9;
    color: #1e293b;
}

header {
    background: #172554;
    color: white;
    padding: 22px 7%;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

header h1 {
    font-size: 26px;
}

header span {
    color: #60a5fa;
}

.container {
    width: 90%;
    max-width: 1200px;
    margin: 30px auto;
}

.welcome {
    background: linear-gradient(120deg,#1d4ed8,#6366f1);
    color: white;
    padding: 30px;
    border-radius: 14px;
    margin-bottom: 25px;
}

.welcome h2 {
    margin-bottom: 10px;
}

.stats {
    display: grid;
    grid-template-columns: repeat(auto-fit,minmax(150px,1fr));
    gap: 15px;
    margin-bottom: 25px;
}

.stat, .card {
    background: white;
    padding: 20px;
    border-radius: 12px;
    box-shadow: 0 3px 12px #0000000c;
}

.stat h2 {
    color: #2563eb;
    margin-bottom: 5px;
}

.grid {
    display: grid;
    grid-template-columns: repeat(auto-fit,minmax(280px,1fr));
    gap: 20px;
    margin-bottom: 25px;
}

.card h3 {
    margin-bottom: 15px;
    color: #1e40af;
}

input, select {
    width: 100%;
    padding: 11px;
    margin: 7px 0;
    border: 1px solid #cbd5e1;
    border-radius: 7px;
    outline: none;
}

button {
    padding: 10px 15px;
    border: none;
    border-radius: 7px;
    background: #2563eb;
    color: white;
    cursor: pointer;
    margin: 5px 3px 5px 0;
}

button:hover {
    background: #1d4ed8;
}

.secondary {
    background: #475569;
}

.success {
    background: #16a34a;
}

.danger {
    background: #dc2626;
}

.user {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 10px;
    padding: 12px 0;
    border-bottom: 1px solid #e2e8f0;
}

.user-info {
    flex: 1;
}

.avatar {
    width: 42px;
    height: 42px;
    border-radius: 50%;
    background: #dbeafe;
    color: #1d4ed8;
    display: flex;
    align-items: center;
    justify-content: center;
    font-weight: bold;
    flex-shrink: 0;
}

.small {
    color: #64748b;
    font-size: 12px;
    margin-top: 4px;
}

.result {
    background: #eff6ff;
    padding: 12px;
    border-radius: 8px;
    margin-top: 12px;
    line-height: 1.7;
}

.network {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    margin-top: 12px;
}

.node {
    padding: 12px;
    border-radius: 8px;
    background: #dbeafe;
    color: #1e40af;
    font-weight: bold;
}

footer {
    text-align: center;
    padding: 25px;
    background: #172554;
    color: white;
    margin-top: 40px;
}

.empty {
    color: #94a3b8;
    padding: 12px 0;
}
</style>
</head>

<body>

<header>
    <h1>Connect<span>Hub</span></h1>
    <p>Social Networking System</p>
</header>

<div class="container">

    <section class="welcome">
        <h2>Find Your Right Connections!</h2>
        <p>Connect with students, discover mutual friends
        and explore your social network.</p>
    </section>

    <div class="stats">
        <div class="stat">
            <h2 id="totalUsers">0</h2>
            <p>Total Users</p>
        </div>
        <div class="stat">
            <h2 id="totalFriends">0</h2>
            <p>Friend Connections</p>
        </div>
        <div class="stat">
            <h2 id="totalRequests">0</h2>
            <p>Pending Requests</p>
        </div>
    </div>

    <div class="grid">

        <section class="card">
            <h3>👤 Create Profile</h3>
            <input id="name" placeholder="Enter your name">
            <input id="college" placeholder="Enter college name">
            <input id="course" placeholder="Enter course">
            <input id="skills" placeholder="Skills (comma separated)">
            <input id="interests" placeholder="Interests (comma separated)">
            <button onclick="createProfile()">Create Profile</button>
            <p id="profileMessage"></p>
        </section>

        <section class="card">
            <h3>🔍 Search People</h3>
            <input id="search" placeholder="Search name, college or interest"
                   oninput="searchUsers()">
            <div id="searchResults"></div>
        </section>

    </div>

    <div class="grid">

        <section class="card">
            <h3>👥 All Members</h3>
            <div id="allUsers"></div>
        </section>

        <section class="card">
            <h3>🤝 My Friends</h3>
            <div id="myFriends"></div>
        </section>

    </div>

    <div class="grid">

        <section class="card">
            <h3>📩 Friend Requests</h3>
            <div id="requests"></div>
        </section>

        <section class="card">
            <h3>⭐ Friend Recommendations</h3>
            <p class="small">Suggestions are ranked by mutual friends.</p>
            <div id="recommendations"></div>
        </section>

    </div>

    <div class="grid">

        <section class="card">
            <h3>🔗 Mutual Friends Finder</h3>
            <select id="personOne"></select>
            <select id="personTwo"></select>
            <button onclick="findMutual()">Find Mutual Friends</button>
            <div id="mutualResult"></div>
        </section>

        <section class="card">
            <h3>🛣️ Shortest Friendship Path (BFS)</h3>
            <select id="pathStart"></select>
            <select id="pathEnd"></select>
            <button onclick="findPath()">Find Shortest Path</button>
            <div id="pathResult"></div>
        </section>

    </div>

    <section class="card">
        <h3>🌐 Social Network</h3>
        <p class="small">Users and their accepted friendship connections.</p>
        <div id="network" class="network"></div>
    </section>

</div>

<footer>
    <h3>ConnectHub</h3>
    <p>DSA Mini Project | Social Networking & Friend Recommendation System</p>
    <p>Developed using Graph, BFS, DFS, Hash Maps and Sets.</p>
</footer>

<script>

const users = new Map();


const graph = new Map();

let requests = [];

let nextId = 1;

function addSampleUser(name, college, course, skills, interests) {
    const id = nextId++;

    users.set(id, {
        id, name, college, course, skills, interests
    });

    graph.set(id, new Set());

    return id;
}

function addSampleFriend(a, b) {
    graph.get(a).add(b);
    graph.get(b).add(a);
}

const a = addSampleUser("Tushar", "VGU", "B.Tech CSE",
    ["Java", "Python"], ["Coding", "AI"]);

const b = addSampleUser("Sanjeev", "VGU", "B.Tech CSE",
    ["HTML", "CSS"], ["Web Development", "Coding"]);

const c = addSampleUser("Riya", "VGU", "B.Tech CSE",
    ["Python", "ML"], ["AI", "Coding"]);

const d = addSampleUser("Rahul", "VGU", "B.Tech CSE",
    ["Java", "DSA"], ["Coding", "Gaming"]);

const e = addSampleUser("Priya", "Other College", "B.Tech IT",
    ["JavaScript", "CSS"], ["Web Development", "Design"]);

const f = addSampleUser("Aman", "VGU", "B.Tech CSE",
    ["Python", "ML"], ["AI", "Robotics"]);

addSampleFriend(a,b);
addSampleFriend(a,c);
addSampleFriend(b,d);
addSampleFriend(c,d);
addSampleFriend(c,e);
addSampleFriend(d,f);


function createProfile() {
    const name = document.getElementById("name").value.trim();
    const college = document.getElementById("college").value.trim();
    const course = document.getElementById("course").value.trim();

    const skills = document.getElementById("skills").value
        .split(",").map(x => x.trim()).filter(Boolean);

    const interests = document.getElementById("interests").value
        .split(",").map(x => x.trim()).filter(Boolean);

    if (!name || !college || !course) {
        alert("Please enter name, college and course!");
        return;
    }

    const id = nextId++;

    users.set(id, {
        id, name, college, course, skills, interests
    });

    graph.set(id, new Set());

    document.getElementById("profileMessage").innerText =
        "Profile created successfully! Your ID is " + id;

    ["name","college","course","skills","interests"].forEach(
        x => document.getElementById(x).value = ""
    );

    render();
}



function sendRequest(id) {
    const currentUser = 1;

    if (id === currentUser) return;

    if (graph.get(currentUser).has(id)) {
        alert("You are already friends!");
        return;
    }

    if (requests.some(r => r.from === currentUser && r.to === id)) {
        alert("Request already sent!");
        return;
    }

    if (requests.some(r => r.from === id && r.to === currentUser)) {
        alert("This user has already sent you a request!");
        return;
    }

    requests.push({
        from: currentUser,
        to: id
    });

    render();
}


function acceptRequest(index) {
    const request = requests[index];

    graph.get(request.from).add(request.to);
    graph.get(request.to).add(request.from);

    requests.splice(index, 1);
    render();
}

function rejectRequest(index) {
    requests.splice(index, 1);
    render();
}


function removeFriend(id) {
    if (!confirm("Remove this friend?")) return;

    graph.get(1).delete(id);
    graph.get(id).delete(1);

    render();
}


function getMutualFriends(user1, user2) {
    const friends1 = graph.get(user1);
    const friends2 = graph.get(user2);

    return [...friends1].filter(id => friends2.has(id));
}

function findMutual() {
    const x = Number(document.getElementById("personOne").value);
    const y = Number(document.getElementById("personTwo").value);

    if (!x || !y || x === y) return;

    const mutual = getMutualFriends(x,y);

    document.getElementById("mutualResult").innerHTML =
        `<div class="result">
        <b>Common Friends: ${mutual.length}</b><br>
        ${mutual.map(id => escapeHTML(users.get(id).name)).join(", ") || "No mutual friends"}
        </div>`;
}


function getRecommendations(userId) {
    const existingFriends = graph.get(userId);
    const candidates = new Map();

    
    existingFriends.forEach(friendId => {

        graph.get(friendId).forEach(candidateId => {

            if (
                candidateId === userId ||
                existingFriends.has(candidateId)
            ) return;

            candidates.set(
                candidateId,
                (candidates.get(candidateId) || 0) + 1
            );
        });
    });

       return [...candidates.entries()]
        .sort((x,y) => y[1] - x[1]);
}

function showRecommendations() {
    const results = getRecommendations(1);

    document.getElementById("recommendations").innerHTML =
        results.length
        ? results.map(([id,count]) => `
            <div class="user">
                <div class="user-info">
                    <b>${escapeHTML(users.get(id).name)}</b>
                    <p class="small">${count} mutual friends</p>
                </div>
                <button onclick="sendRequest(${id})">Add</button>
            </div>
        `).join("")
        : '<p class="empty">No recommendations available.</p>';
}


function bfs(start, target) {

    const queue = [[start]];
    const visited = new Set([start]);

    while (queue.length > 0) {

        const path = queue.shift();
        const current = path[path.length - 1];

        if (current === target) {
            return path;
        }

        for (const neighbor of graph.get(current)) {

            if (!visited.has(neighbor)) {

                visited.add(neighbor);

                queue.push([...path, neighbor]);
            }
        }
    }

    return null;
}

function findPath() {
    const start = Number(document.getElementById("pathStart").value);
    const end = Number(document.getElementById("pathEnd").value);

    if (!start || !end || start === end) return;

    const path = bfs(start,end);

    document.getElementById("pathResult").innerHTML = path
        ? `<div class="result">
            <b>Shortest Path Found!</b><br>
            ${path.map(id => escapeHTML(users.get(id).name)).join(" → ")}
            <br><b>Friendship Links: ${path.length - 1}</b>
           </div>`
        : `<div class="result">No connection found between these users.</div>`;
}


function dfs(start, visited = new Set()) {
    visited.add(start);

    for (const neighbor of graph.get(start)) {
        if (!visited.has(neighbor)) {
            dfs(neighbor, visited);
        }
    }

    return visited;
}


function searchUsers() {
    const query = document.getElementById("search")
        .value.toLowerCase().trim();

    const result = [...users.values()].filter(user =>
        user.name.toLowerCase().includes(query) ||
        user.college.toLowerCase().includes(query) ||
        user.interests.some(x => x.toLowerCase().includes(query))
    );

    document.getElementById("searchResults").innerHTML =
        result.length
        ? result.map(user => `
            <div class="user">
                <div class="user-info">
                    <b>${escapeHTML(user.name)}</b>
                    <p class="small">${escapeHTML(user.college)}</p>
                </div>
                ${user.id !== 1
                    ? `<button onclick="sendRequest(${user.id})">Add</button>`
                    : ""}
            </div>
        `).join("")
        : '<p class="empty">No users found.</p>';
}


function escapeHTML(value) {
    return String(value).replace(/[&<>"']/g, char => ({
        "&": "&amp;",
        "<": "&lt;",
        ">": "&gt;",
        '"': "&quot;",
        "'": "&#39;"
    })[char]);
}


function updateDropdowns() {
    const options = [...users.values()].map(u =>
        `<option value="${u.id}">${escapeHTML(u.name)}</option>`
    ).join("");

    ["personOne","personTwo","pathStart","pathEnd"].forEach(id => {
        const el = document.getElementById(id);
        const previous = el.value;
        el.innerHTML = options;

        if ([...el.options].some(o => o.value === previous)) {
            el.value = previous;
        }
    });

    if (users.size > 1) {
        document.getElementById("personTwo").selectedIndex = 1;
        document.getElementById("pathEnd").selectedIndex = 1;
    }
}


function showAllUsers() {
    document.getElementById("allUsers").innerHTML =
        [...users.values()].map(user => `
            <div class="user">
                <div class="avatar">${escapeHTML(user.name[0].toUpperCase())}</div>
                <div class="user-info">
                    <b>${escapeHTML(user.name)}</b>
                    <p class="small">${escapeHTML(user.college)} | ${escapeHTML(user.course)}</p>
                </div>
                ${user.id !== 1
                    ? `<button onclick="sendRequest(${user.id})">Add</button>`
                    : '<span class="small">You</span>'}
            </div>
        `).join("");
}


function showFriends() {
    const friends = [...graph.get(1)];

    document.getElementById("myFriends").innerHTML =
        friends.length
        ? friends.map(id => `
            <div class="user">
                <div class="user-info">
                    <b>${escapeHTML(users.get(id).name)}</b>
                </div>
                <button class="danger"
                    onclick="removeFriend(${id})">Remove</button>
            </div>
        `).join("")
        : '<p class="empty">No friends yet.</p>';
}


function showRequests() {
    const incoming = requests.filter(r => r.to === 1);

    document.getElementById("requests").innerHTML =
        incoming.length
        ? incoming.map(r => {
            const index = requests.indexOf(r);
            return `
                <div class="user">
                    <div class="user-info">
                        <b>${escapeHTML(users.get(r.from).name)}</b>
                    </div>
                    <button class="success"
                        onclick="acceptRequest(${index})">Accept</button>
                    <button class="danger"
                        onclick="rejectRequest(${index})">Reject</button>
                </div>
            `;
        }).join("")
        : '<p class="empty">No pending requests.</p>';
}


function showNetwork() {
    document.getElementById("network").innerHTML =
        [...users.values()].map(user => `
            <div class="node">
                ${escapeHTML(user.name)}
                <p class="small">
                    ${graph.get(user.id).size} friends
                </p>
            </div>
        `).join("");
}


function updateStats() {
    document.getElementById("totalUsers").innerText = users.size;

    let edges = 0;

    graph.forEach(friends => edges += friends.size);

    document.getElementById("totalFriends").innerText = edges / 2;

    document.getElementById("totalRequests").innerText =
        requests.filter(r => r.to === 1).length;
}

function render() {
    updateStats();
    updateDropdowns();
    showAllUsers();
    showFriends();
    showRequests();
    showRecommendations();
    showNetwork();
}

// Start application
render();

</script>

</body>
</html>

