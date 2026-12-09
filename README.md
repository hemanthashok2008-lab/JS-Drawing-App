<img width="683" height="532" alt="image" src="https://github.com/user-attachments/assets/6d2567b8-2085-43e3-8ed6-1b407d083b59" /># Ex07 Smiley Drawing using HTML5 Canvas
## Date:09-12-2026
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM

    <canvas id="myCanvas" width="300" height="300" style="border: 1px solid yellow;">
    
    </canvas>
    <script>
        let canvas=document.getElementById("myCanvas");
        let ctx=canvas.getContext("2d");

    ctx.beginPath();
    ctx.arc(150,150,100,0,2*Math.PI);
    ctx.fillStyle="yellow";
    ctx.fill();

    ctx.beginPath();
    ctx.arc(115,120,10,0,2*Math.PI);
    ctx.fillStyle=("black");
    ctx.fill();

    ctx.beginPath();
    ctx.arc(185,120,10,0,2*Math.PI);
    ctx.fillStyle=("black");
    ctx.fill();

    ctx.beginPath();
    ctx.arc(150,150,50,0,Math.PI);
    ctx.strokeStyle=("black");
    ctx.lineWidth="5";
    ctx.stroke();

    ctx.beginPath();
    ctx.arc(150,150,100,0,2*Math.PI);
    ctx.strokeStyle=("black");
    ctx.lineWidth="2";
    ctx.stroke();
    
    </script>

## OUTPUT
<img width="683" height="532" alt="Screenshot 2026-12-09 123031" src="https://github.com/user-attachments/assets/9b67542b-268e-4efa-80e3-43f697842c63" />



## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
