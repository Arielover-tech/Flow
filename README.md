
// Flow - Starter Code


let px = [];     
let py = [];     
let x = [];     
let y = [];     
let life = [];   
let num = 200;   

let mode = 0;    

function setup() {
  createCanvas(windowWidth, windowHeight);
  noStroke();

 
  for (let i = 0; i < num; i++) {
    px[i] = width / 2;
    py[i] = height / 2;
    x[i] = random(-1, 1);
    y[i] = random(-1, 1);
    life[i] = 255;
  }
}

function draw() {
  background(0, 20); 

  
  px.push(mouseX);
  py.push(mouseY);
  x.push(random(-1, 1));
  y.push(random(-1, 1));
  life.push(255);

  
  if (px.length > num) {
    px.shift();
    py.shift();
    x.shift();
    y.shift();
    life.shift();
  }

  for (let i = 0; i < px.length; i++) {

   
    let mx = mouseX - px[i];
    let my = mouseY - py[i];

    x[i] += mx * 0.0005;
    y[i] += my * 0.0005;

    px[i] += x[i];
    py[i] += y[i];

    life[i] -= 2;

    
    if (mode == 0) {
      fill(120, 180, 255, 190);   
    } else if (mode == 1) {
      fill(255, 140, 190, 200);   
    } else if (mode == 2) {
      fill(140, 255, 160, 400);  
     }223
  
    circle(px[i], py[i], 10);
  }

 
  fill(255);
  textSize(16);
  text("Move mouse | Click = burst | Keys 1–3 change colors", 20, 30);
}


function mousePressed() {
  for (let i = 0; i < 40; i++) {
    px.push(mouseX);
    py.push(mouseY);
    x.push(random(-4, 4));
    y.push(random(-4, 4));
    life.push(255);
  }
}


function keyPressed() {
  if (key == '1') mode = 0;
  if (key == '2') mode = 1;
  if (key == '3') mode = 2;
}


function windowResized() {
  resizeCanvas(windowWidth, windowHeight);
}
