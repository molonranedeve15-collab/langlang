
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Robux Sender Simulator</title>

<style>
* {box-sizing:border-box}

body {
 margin:0;
 background:#111216;
 color:#fff;
 font-family:Arial,sans-serif;
}

header {
 height:65px;
 background:#191a20;
 display:flex;
 align-items:center;
 justify-content:space-between;
 padding:0 18px;
 border-bottom:1px solid #303139;
 position:sticky;
 top:0;
}

.logo {font-size:20px;font-weight:bold}
.balance {font-weight:bold}

main {
 max-width:480px;
 margin:auto;
 padding:18px;
}

.card {
 background:#202127;
 border-radius:17px;
 padding:20px;
 margin-bottom:17px;
}

h2 {font-size:23px;margin-top:0}
h3 {font-size:16px}

.subtitle {color:#aaa;font-size:14px}

input {
 width:100%;
 padding:16px;
 background:#292a32;
 color:white;
 border:1px solid #42434c;
 border-radius:10px;
 outline:none;
 font-size:16px;
 margin:10px 0;
}

button {
 width:100%;
 padding:16px;
 background:#335fff;
 color:white;
 border:0;
 border-radius:10px;
 font-size:16px;
 font-weight:bold;
 margin-top:12px;
}

button:active {opacity:.8}

.profile {
 display:none;
 background:#292a32;
 border-radius:15px;
 padding:20px;
 text-align:center;
 margin-top:18px;
}

.avatar {
 width:110px;
 height:110px;
 object-fit:cover;
 border-radius:50%;
 background:#444;
}

.muted {color:#aaa;font-size:13px}

.loader {
 display:none;
 text-align:center;
 padding:15px;
 color:#aaa;
}

.history-item {
 display:flex;
 justify-content:space-between;
 padding:14px 0;
 border-bottom:1px solid #383940;
 font-size:14px;
}

.modal {
 display:none;
 position:fixed;
 inset:0;
 background:#000c;
 align-items:center;
 justify-content:center;
 padding:20px;
}

.popup {
 background:#24252d;
 padding:25px;
 border-radius:18px;
 width:100%;
 max-width:360px;
 text-align:center;
}

.cancel {background:#44454e}

.notice {
 color:#f5c66b;
 font-size:12px;
 text-align:center;
 margin-top:20px;
}
</style>
</head>

<body>

<header>
 <div class="logo">⬡ Robux Simulator</div>
 <div class="balance">⬡ 0</div>
</header>

<main>

<div class="card">
 <h2>Send Robux</h2>
 <p class="subtitle">Search for a Roblox account</p>

 <input id="username"
 placeholder="Enter Roblox username">

 <button onclick="searchUser()">
 Search Account
 </button>

 <div class="loader" id="loader">
 Searching Roblox account...
 </div>

 <div class="profile" id="profile">
  <img class="avatar" id="avatar">

  <h2 id="displayName"></h2>
  <p id="userName" class="muted"></p>
  <p id="userId" class="muted"></p>

  <a id="profileLink"
  target="_blank"
  style="color:#91aaff">
  View Profile ↗
  </a>
 </div>

 <h3>Robux Amount</h3>

 <input id="amount"
 type="number"
 min="1"
 placeholder="Enter Robux amount">

 <button onclick="confirmSend()">
 ↑ Send Robux
 </button>

 <p class="notice">
 DEMO ONLY — No real Robux is transferred.
 </p>
</div>

<div class="card">
 <h3>Recent Transactions</h3>
 <div id="history">
 <p class="muted">No demo transactions yet.</p>
 </div>
</div>

</main>

<div class="modal" id="modal">
 <div class="popup">

 <h2>Confirm Transaction</h2>

 <img id="confirmAvatar"
 width="65"
 height="65"
 style="border-radius:50%">

 <h3 id="confirmName"></h3>

 <h1>⬡ <span id="confirmAmount"></span></h1>

 <p class="muted">
 This is a simulated transaction.
 </p>

 <button onclick="finishSend()">
 Confirm Demo
 </button>

 <button class="cancel"
 onclick="closeModal()">
 Cancel
 </button>

 </div>
</div>

<script>

let account = null;
let transactions = [];

async function searchUser() {

 const username =
 document.getElementById("username").value.trim();

 const loader = document.getElementById("loader");
 const profile = document.getElementById("profile");

 if(!username) {
  alert("Enter a Roblox username!");
  return;
 }

 account = null;
 profile.style.display = "none";
 loader.style.display = "block";

 try {

  const response = await fetch(
   "https://users.roblox.com/v1/usernames/users",
   {
    method:"POST",
    headers:{"Content-Type":"application/json"},
    body:JSON.stringify({
     usernames:[username],
     excludeBannedUsers:false
    })
   }
  );

  if(!response.ok) throw Error();

  const result = await response.json();

  if(!result.data.length) {
   throw Error("Account not found");
  }

  const user = result.data[0];

  const avatarResponse = await fetch(
   `https://thumbnails.roblox.com/v1/users/avatar-headshot?userIds=${user.id}&size=150x150&format=Png&isCircular=true`
  );

  if(!avatarResponse.ok) throw Error();

  const avatarData = await avatarResponse.json();

  account = {
   id:user.id,
   name:user.name,
   displayName:user.displayName,
   avatar:avatarData.data[0].imageUrl
  };

  document.getElementById("avatar").src =
   account.avatar;

  document.getElementById("displayName").innerText =
   account.displayName;

  document.getElementById("userName").innerText =
   "@"+account.name;

  document.getElementById("userId").innerText =
   "User ID: "+account.id;

  document.getElementById("profileLink").href =
   "https://www.roblox.com/users/"+account.id+"/profile";

  profile.style.display = "block";

 } catch(error) {

  alert("Account not found or Roblox API unavailable.");

 } finally {
  loader.style.display = "none";
 }
}

function confirmSend() {

 const amount = Number(
  document.getElementById("amount").value
 );

 if(!account) {
  alert("Search for an account first!");
  return;
 }

 if(!Number.isInteger(amount) || amount <= 0) {
  alert("Enter a valid Robux amount!");
  return;
 }

 document.getElementById("confirmName").innerText =
  account.displayName+" (@"+account.name+")";

 document.getElementById("confirmAvatar").src =
  account.avatar;

 document.getElementById("confirmAmount").innerText =
  amount.toLocaleString();

 document.getElementById("modal").style.display =
  "flex";
}

function closeModal() {
 document.getElementById("modal").style.display =
  "none";
}

function finishSend() {

 const amount = Number(
  document.getElementById("amount").value
 );

 transactions.unshift({
  name:account.name,
  amount:amount
 });

 updateHistory();
 closeModal();

 alert("Demo transaction completed! No real Robux was sent.");
}

function updateHistory() {

 document.getElementById("history").innerHTML =
 transactions.map(t => `
 <div class="history-item">
  <span>@${t.name}</span>
  <b>⬡ ${t.amount.toLocaleString()}</b>
 </div>
 `).join("");
}

</script>
</body>
</html>
