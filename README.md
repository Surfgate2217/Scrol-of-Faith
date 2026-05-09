Scroll Of faith
A faith based website.
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>Scroll of Faith ✝️</title>

<style>

body{
    margin:0;
    font-family:Arial;
    background:white;
    overflow-x:hidden;
}

/* LOGIN PAGE */

#loginPage{
    height:100vh;
    display:flex;
    flex-direction:column;
    justify-content:center;
    align-items:center;
    gap:15px;
    padding:20px;
}

.logo{
    color:#007BFF;
    font-size:40px;
    font-weight:bold;
}

input{
    width:300px;
    padding:15px;
    border-radius:15px;
    border:1px solid #ccc;
    font-size:16px;
}

button{
    padding:15px 25px;
    border:none;
    border-radius:15px;
    background:#007BFF;
    color:white;
    font-size:18px;
    cursor:pointer;
}

/* FEED PAGE */

#feedPage{
    display:none;
    min-height:100vh;
    position:relative;
    background:white;
}

/* CROSS BACKGROUND */

.crossBackground{
    position:fixed;
    inset:0;
    background-image:
        linear-gradient(#f1f1f1 1px, transparent 1px),
        linear-gradient(90deg, #f1f1f1 1px, transparent 1px);
    background-size:40px 40px;
    opacity:0.4;
    z-index:0;
}

/* BLUE PLUS BUTTON */

.plusButton{
    position:fixed;
    bottom:110px;
    left:50%;
    transform:translateX(-50%);
    width:90px;
    height:90px;
    border-radius:50%;
    background:#007BFF;
    color:white;
    font-size:60px;
    display:flex;
    justify-content:center;
    align-items:center;
    cursor:pointer;
    z-index:10;
}

.fadeText{
    position:fixed;
    bottom:80px;
    left:50%;
    transform:translateX(-50%);
    color:rgba(0,0,0,0.3);
    font-size:18px;
    z-index:10;
}

/* POSTS */

.posts{
    padding:20px;
    position:relative;
    z-index:2;
}

.post{
    background:white;
    padding:15px;
    border-radius:20px;
    margin-bottom:20px;
    box-shadow:0 0 10px rgba(0,0,0,0.1);
}

.post img{
    width:100%;
    border-radius:15px;
}

.likeBtn{
    margin-top:10px;
    background:#007BFF;
}

/* CREATE POST */

#createPage{
    display:none;
    padding:20px;
}

.imageChoices{
    display:grid;
    grid-template-columns:repeat(2,1fr);
    gap:10px;
}

.imageChoices img{
    width:100%;
    border-radius:15px;
    cursor:pointer;
}

.selected{
    border:5px solid #007BFF;
}

textarea, select{
    width:100%;
    padding:15px;
    border-radius:15px;
    border:1px solid #ccc;
    margin-top:15px;
    font-size:16px;
}

/* BOTTOM NAV */

.bottomBar{
    position:fixed;
    bottom:0;
    width:100%;
    background:white;
    display:flex;
    justify-content:space-around;
    padding:20px;
    border-top:1px solid #ddd;
    z-index:20;
}

.navBtn{
    font-size:20px;
    cursor:pointer;
}

/* PROFILE */

#profilePage{
    display:none;
    padding:20px;
}

.profilePic{
    width:120px;
    height:120px;
    border-radius:50%;
    background:#007BFF;
    display:flex;
    justify-content:center;
    align-items:center;
    color:white;
    font-size:50px;
    margin:auto;
}

.profilePosts{
    display:grid;
    grid-template-columns:repeat(3,1fr);
    gap:10px;
    margin-top:20px;
}

.miniPost{
    height:100px;
    background:#eee;
    border-radius:15px;
}

</style>
</head>

<body>

<!-- LOGIN PAGE -->

<div id="loginPage">

    <div class="logo">✝️ Scroll of Faith</div>

    <input type="email" placeholder="Email">

    <input type="password" placeholder="Password">

    <input type="text" placeholder="Username">

    <button onclick="login()">Create Account</button>

</div>

<!-- FEED PAGE -->

<div id="feedPage">

    <div class="crossBackground"></div>

    <div class="plusButton" onclick="openCreatePage()">+</div>

    <div class="fadeText">Create your first post</div>

    <div class="posts" id="postsContainer">

        <div class="post">
            <h3>@FaithBuilder</h3>

            <img src="https://images.unsplash.com/photo-1506744038136-46273834b3fb">

            <p><b>Philippians 4:13</b></p>

            <p>#faith #jesus #hope</p>

            <button class="likeBtn">❤️ 22</button>
        </div>

    </div>

    <div class="bottomBar">

        <div class="navBtn" onclick="showFeed()">🏠 Home</div>

        <div class="navBtn" onclick="showProfile()">👤 You</div>

    </div>

</div>

<!-- CREATE PAGE -->

<div id="createPage">

    <h1>Create Post ✝️</h1>

    <h2>Choose Your Photo</h2>

    <div class="imageChoices">

        <img src="https://images.unsplash.com/photo-1500530855697-b586d89ba3ee" onclick="selectImage(this)">

        <img src="https://images.unsplash.com/photo-1493246507139-91e8fad9978e" onclick="selectImage(this)">

        <img src="https://images.unsplash.com/photo-1506744038136-46273834b3fb" onclick="selectImage(this)">

        <img src="https://images.unsplash.com/photo-1511497584788-876760111969" onclick="selectImage(this)">

    </div>

    <h2>Choose A Bible Verse</h2>

    <select id="verseSelect">

        <option>John 3:16</option>
        <option>Philippians 4:13</option>
        <option>Jeremiah 29:11</option>
        <option>Romans 8:28</option>
        <option>Psalm 23:1</option>
        <option>Genesis 1:1</option>
        <option>Isaiah 41:10</option>
        <option>Matthew 5:14</option>
        <option>Psalm 46:5</option>
        <option>Proverbs 3:5</option>

    </select>

    <textarea id="hashtags" placeholder="#faith #jesus #love"></textarea>

    <button onclick="createPost()">Post</button>

</div>

<!-- PROFILE PAGE -->

<div id="profilePage">

    <div class="profilePic">✝️</div>

    <h1 style="text-align:center;">@YourUsername</h1>

    <p style="text-align:center;">Child of God 🙏</p>

    <div class="profilePosts">

        <div class="miniPost"></div>
        <div class="miniPost"></div>
        <div class="miniPost"></div>

    </div>

</div>

<script>

let selectedImage = "";

function login(){
    document.getElementById("loginPage").style.display = "none";
    document.getElementById("feedPage").style.display = "block";
}

function openCreatePage(){
    document.getElementById("feedPage").style.display = "none";
    document.getElementById("createPage").style.display = "block";
}

function showFeed(){
    document.getElementById("feedPage").style.display = "block";
    document.getElementById("profilePage").style.display = "none";
    document.getElementById("createPage").style.display = "none";
}

function showProfile(){
    document.getElementById("feedPage").style.display = "none";
    document.getElementById("profilePage").style.display = "block";
}

function selectImage(img){

    let allImages = document.querySelectorAll(".imageChoices img");

    allImages.forEach(image=>{
        image.classList.remove("selected");
    });

    img.classList.add("selected");

    selectedImage = img.src;
}

function createPost(){

    let verse =
        document.getElementById("verseSelect").value;

    let hashtags =
        document.getElementById("hashtags").value;

    let postsContainer =
        document.getElementById("postsContainer");

    let post = document.createElement("div");

    post.className = "post";

    post.innerHTML = `
        <h3>@YourUsername</h3>

        <img src="${selectedImage}">

        <p><b>${verse}</b></p>

        <p>${hashtags}</p>

        <button class="likeBtn">❤️ 0</button>
    `;

    postsContainer.prepend(post);

    document.getElementById("createPage").style.display = "none";

    document.getElementById("feedPage").style.display = "block";
}

</script>

</body>
</html>

