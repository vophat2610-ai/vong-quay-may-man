<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<title>Vòng quay may mắn Spa</title>

<style>
body {
    text-align: center;
    font-family: Arial;
    background: #8C6344;
    color: white;
}

canvas {
    margin-top: 20px;
}

button {
    margin-top: 20px;
    padding: 15px 30px;
    font-size: 20px;
    background: #ff4081;
    color: white;
    border: none;
    border-radius: 10px;
    cursor: pointer;
}

/* Kim chỉ */
.pointer {
    width: 0;
    height: 0;
    border-left: 20px solid transparent;
    border-right: 20px solid transparent;
    border-bottom: 40px solid red;
    margin: auto;
}
</style>
</head>

<body>

<h1>🎁 Vòng quay may mắn</h1>

<div class="pointer"></div>
<canvas id="wheel" width="1000" height="1000"></canvas>

<br>
<button onclick="spin()">QUAY NGAY</button>

<script>
const canvas = document.getElementById("wheel");
const ctx = canvas.getContext("2d");

const prizes = [
"Voucher 100k","Voucher 100k","Voucher 100k",
"Voucher 200k",
"Gội đầu 160k",
"Nước uống 50k","Nước uống 50k","Nước uống 50k","Nước uống 50k",
"Chúc may mắn"
];

const colors = [
"#FFCDD2","#F8BBD0","#E1BEE7","#D1C4E9","#C5CAE9",
"#BBDEFB","#B2EBF2","#C8E6C9","#DCEDC8","#FFF9C4"
];

let angle = 0;
let spinning = false;

function drawWheel() {
    const arc = Math.PI * 2 / prizes.length;

    for (let i = 0; i < prizes.length; i++) {
        const a = angle + i * arc;

        ctx.beginPath();
        ctx.fillStyle = colors[i % colors.length];
        ctx.moveTo(500, 500);
        ctx.arc(500, 500, 480, a, a + arc);
        ctx.fill();

        ctx.save();
        ctx.fillStyle = "#000";
        ctx.translate(500, 500);
        ctx.rotate(a + arc / 2);
        ctx.textAlign = "right";
        ctx.font = "22px Arial";
        ctx.fillText(prizes[i], 450, 10);
        ctx.restore();
    }
}

function spin() {
    if (spinning) return;
    spinning = true;

    const spinTime = 4000;
    const start = performance.now();
    const startAngle = angle;
    const extraSpin = Math.random() * 360 + 720; // quay thêm

    function animate(time) {
        let progress = (time - start) / spinTime;
        if (progress > 1) progress = 1;

        // easing mượt
        let ease = 1 - Math.pow(1 - progress, 3);
        angle = startAngle + extraSpin * ease * Math.PI / 180;

        ctx.clearRect(0, 0, 1000, 1000);
        drawWheel();

        if (progress < 1) {
            requestAnimationFrame(animate);
        } else {
            spinning = false;
            showResult();
        }
    }

    requestAnimationFrame(animate);
}

function showResult() {
    const arc = Math.PI * 2 / prizes.length;
    let index = Math.floor((2 * Math.PI - (angle % (2 * Math.PI))) / arc) % prizes.length;
    alert("🎉 Bạn trúng: " + prizes[index]);
}

drawWheel();
</script>

</body>
</html>
