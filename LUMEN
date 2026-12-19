
<!DOCTYPE html>
<html>
<head>
    <title>LUMEN System</title>
    <style>
        body {
            font-family: Arial;
            background: #101827;
            color: white;
            text-align: center;
            padding: 50px 15px;
        }
        .container {
            background: #1e293b;
            padding: 30px;
            border-radius: 15px;
            max-width: 350px;
            margin: auto;
        }
        h1 { color: #38bdf8; }
        input {
            width: 90%;
            padding: 12px;
            margin: 10px;
            border: none;
            border-radius: 6px;
        }
        button {
            background: #0284c7;
            color: white;
            padding: 12px 25px;
            border: none;
            border-radius: 6px;
            cursor: pointer;
        }
        #dashboard { display: none; }
    </style>
</head>
<body>

<div class="container" id="login">
    <h1>LUMEN</h1>
    <p>Welcome to LUMEN System</p>

    <input id="username" placeholder="Enter Username">
    <input id="password" type="password"
           placeholder="Enter Password">

    <button onclick="loginUser()">Sign In</button>
    <p id="message"></p>
</div>

<div class="container" id="dashboard">
    <h1>LUMEN DASHBOARD</h1>
    <h2>Welcome!</h2>
    <p>You successfully logged in.</p>
    <button onclick="logoutUser()">Log Out</button>
</div>

<script>
function loginUser() {
    let user = document.getElementById("username").value;
    let pass = document.getElementById("password").value;

    if (user === "admin" && pass === "12345") {
        document.getElementById("login").style.display = "none";
        document.getElementById("dashboard").style.display = "block";
    } else {
        document.getElementById("message").innerHTML =
            "Invalid username or password!";
    }
}

function logoutUser() {
    document.getElementById("dashboard").style.display = "none";
    document.getElementById("login").style.display = "block";
    document.getElementById("password").value = "";
}
</script>

</body>
</html>
