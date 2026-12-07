<!--<!DOCTYPE html>-->
<html lang="en">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <!--<title>Amer Singh Shergill</title>-->
        <style>
            body {
                font-family: Arial, sans-serif;
                margin: 0;
                padding: 0;
                background-color: #e1fbff;
                height: 100%;
                margin: 0; /* Prevents default body margins from causing an outer page scrollbar */
            }
            html {
                height: 100%;
                margin: 0; /* Prevents default body margins from causing an outer page scrollbar */
            }
            #content {
                background-color: rgb(254, 254, 246);
                box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
                border-radius: 8px;
                border: 1px solid #ccc;
                position: absolute;
                top: 16%;
                bottom: 4%;   /* Replaces height: 80% and max-height: 80% cleanly */
                left: 10%;
                right: 1%;    /* Replaces width: 89% cleanly */
                overflow-y: auto;
                padding: 1rem;
            }
            h1 {
                text-align: center;
                color: #333;
                font-size: 4rem;
                position: absolute;
                top: 0%;
                left: 50%;
                transform: translateX(-50%);
            }
            button {
                /*padding: 10px 20px;*/
                font-size: 1.25rem;
                border: none;
                border-radius: 5px;
                background-color: #4CAF50;
                color: white;
                cursor: pointer;
                width: 7.81%;
                margin: 2px;
            }
            #B1 {
                position: absolute;
                top: 11.11%;
                left: 2%;
            }
            #B2 {
                position: absolute;
                top: 17.11%;
                left: 2%;
            }
            #B3 {
                position: absolute;
                top: 22.11%;
                left: 2%;
            }
            #B4 {
                position: absolute;
                top: 27.11%;
                left: 2%;
            }
            #B5 {
                position: absolute;
                top: 32.11%;
                left: 2%;
            }
            #B6 {
                position: absolute;
                top: 37.11%;
                left: 2%;
            }
            #B7 {
                position: absolute;
                top: 42.11%;
                left: 2%;
            }
            #B8 {
                position: absolute;
                top: 47.11%;
                left: 2%;
            }
            #B9 {
                position: absolute;
                top: 52.11%;
                left: 2%;
            }
            #B10 {
                position: absolute;
                top: 57.11%;
                left: 2%;
            }
            #B11 {
                position: absolute;
                top: 62.11%;
                left: 2%;
            }
            #B12 {
                position: absolute;
                top: 67.11%;
                left: 2%;
            }
            #B13 {
                position: absolute;
                top: 72.11%;
                left: 2%;
            }
            #B14 {
                position: absolute;
                top: 77.11%;
                left: 2%;
            }
            #B15 {
                position: absolute;
                top: 82.11%;
                left: 2%;
            }
            #B16 {
                position: absolute;
                top: 87.11%;
                left: 2%;
            }
            h2 {
                text-align: center;
                color: #333;
                font-size: 2rem;
                margin-top: 2rem;
            }
            p, a {
                font-size: 1.5rem;
                line-height: 1.6;
                color: #555;
                margin: 1.5rem;
            }
        </style>
    </head>
    <body>
        <button id="B1">About</button>
        <button id="B2">News</button>
        <p id="B3">Software</p>
        <button id="B4">Physics Eng.</button>
        <button id="B5">Android</button>
        <button id="B6">HTML</button>
        <button id="B7">AI</button>
        <button id="B8">C++ SFML</button>
        <button id="B9">Others</button>
        <p id="B10">Hardware</p>
        <button id="B11">Volumetric Dis.</button>
        <button id="B12">Drone</button>
        <button id="B13">Others</button>
        <button id="B14">Model Rockets</button>
        <button id="B15">Contact</button>
        <button id="B16">Space</button>
        <h1>Amer Singh Shergill</h1>
        <div id = "content">
            <p>"Every one of us is, in the cosmic perspective, precious. If a human disagrees with you, let him live. In a hundred billion galaxies, you will not find another."<br>-Carl Sagan from <i>Cosmos</i></p>
        </div>
        <script>
            const viewportHeight = window.innerHeight;
            const viewportWidth  = window.innerWidth;
            let content = document.getElementById("content");
            let B1 = document.getElementById("B1");
            B1.addEventListener("click", () => {
                content.innerHTML = "<h2>About</h2><p>This website contains a lot of my personal projects and stuff I wanted to show, a lot of it is unfinished,<br> as this website is very new, created on the 18/11/2026 and launched on the 1/12/2026. <br>I may polish up some of my old projects and put them here. <br>You can see what I have decided to add in the news section. <br>I have some good ideas of old projects that I can add here soon. <br>The source code of all is available. If you have any questions, or want to suggest a feature, you can email me. <br>This Website is currently hosted on Github pages, the original plan however was to host it on a ESP32-S3-N16R8.</p>";
            });
            let B2 = document.getElementById("B2");
            B2.addEventListener("click", () => {
                content.innerHTML = "<h2>News</h2><p>Currently, I am working on a physics engine, which is not finished. <br>It is a simple physics engine that allows you to create circles(objects) and move them around. <br>It is not very advanced, but it is a good start. <br>I will be adding more features to it soon. <br>Currently, you can only create circles and move them around. <br>You can also change the speed and direction of the circles. <br>I will be adding more shapes and features to it soon. <br><br> I am also working on a volumetric display with ESP32. <br>The CAD files are available for download. <br>The volumetric display uses a I2C 8x8 dot matrix from jaycar, <br>a 3d printed slipring, an old motor from a toy in pandamart, some copper tape and wires, and some more 3d printed parts.<br>Read more about it in the volumetric display section in the hardware area.<br><br> I am also working on a C++ SFML planet simulator, very basic,<br> I am finishing it off. <br><br> For a while now I have been building a drone as well, read more about it in the drone project section.</p>";
            });
            let B4 = document.getElementById("B4");
            B4.addEventListener("click", () => {
                content.innerHTML = "<h2>Physics Engine</h2><p>The physics engine is a simple physics engine that allows you to create circles and move them around. <br>It is not very advanced, but it is a good start. <br>I will be adding more features to it soon. <br>Currently, you can only create circles and move them around. <br>You can also change the speed and direction of the circles. <br>I will be adding more shapes and features to it soon. <br>The next feature will be collision detection. <br>It will also be able to detect future collisions, have elastic collisions, gravity, friction, UI, GUI,and more. <br>You can download it</p> <a target'_blank' href = 'https://github.com/AmerSinghShergill/Physics-Engine-incomplete-'> here.</a>";
            });
            let B5 = document.getElementById("B5");
            B5.addEventListener("click", () => {
                content.innerHTML = "<h2>Android apps</h2><p>I have made 2 android apps before, one of them was just something I made for fun, mainly for learning, <br>it isn't downloadable here. The other is something a friend asked me to make,<br> the game is called Fun FootBall, it is not finished and <p>I am not continuing to work on it at the moment, but if this person asks me again, I will consider it. <br>If i do decide to continue, I will probaly scrap the old android-Java-XML code for some faster, <br>cleaner C++ SFML code, this will increase performance, speed, and it will allow multi-platform support.</p>";
            });
            let B6 = document.getElementById("B6");
            B6.addEventListener("click", () => {
                content.innerHTML = "<h2>HTML and stuff</h2><p>There are a lot of things I have made in HTML, like this website, for example, was written in HTML(with internal CSS and JavaScript, altough technically they count as HTML because they are internal), <br>the physics engine is also written in HTML. I have also made a software calculator in HTML, <br>I made it a while ago, its quite old, and the buttons used images which have since been misplaced or deleted, so now the buttons just display alternate text. <br>Another thing is a HTML program I mase that allows to use the arrow keys to move a image (which is an mars rover, Persavance to be exact). <br>There is also a 2-player Tic-Tac-Toe game in HTML, the image I used for the grid in that has also been since misplaced or deleted as it is also rather old, <br>these are all, by the wa,y rather minor projects, barely anything, they are like sub components of something.</p><a target='_blank' href='https://github.com/AmerSinghShergill/HTML-calculator-rover-tic-tac-toe'>download</a>";
            });
            let B7 = document.getElementById("B7");
            B7.addEventListener("click", () => {
                content.innerHTML = "<h2>Neural Network with C++</h2><p>I've made a neural network in C++ called DAMN, which stands for Dimensions Activation Multilayer Network.<br>It has been finished for a while now, and it's a rather advanced project, <br>it works well, their are some bugs left which I haven't fixed, and probaly won't fix for a while as most of those bugs can be ignored with some minor improvisations. <br>It has a rectangular architecture, however the output layer can have a differnet size than the rest of the network. <br>Orignaly, the input layer was supposed to alo be a different size from the rest but a bug prevents that. <br>The size of the input, output, and hidden layers can be changed by editing a few variables in the code, remeber to change the inputsin and expectedoutput arrays for your datasets. <br>Also, the network will give you the completed generated weights in a file called array_data_text.txt, the reason it creates a file instead of outputing straight to the console is because while I was programing it, I was having an error with the weights, so I thought it might be a problem with how the console outputs data, and so I made it output the data into a .txt file instead, later I realised the error was happening for a seperate reason, not becasue of the console, but I kept the weights in a file. <br>Orignaly, this whole DAMN system waqs just one single neuron, one single perceptron, but I wanted to make it bigger, so I turned that one neuron into a 15 neuron network, and it could solve XOR, XOR is famously known in AI for being very simple, but not solvable by one neuron, to solve XOR you need at least two, and the network I made had 15, 2 input in the input layer, 4 hidden layers with 3 neurons each and one neuron in the output layer. <br>When I was making it, I was going to do 6 neurons, but then I thought, what if I added another hidden layer and made it 9? And from there it just kinda became 15 neurons. <br>Anyways, then I decided that I wanted to make a neural network that I could quickly change the size of by changing some variables, so I tried to do that, and it failed, the reason the it failed was because, what I did was change evrything in the 15 neuron code to support more or less neurons, and I did it all quickly in one go, and that meant that a lot of bugs added up, and meant that debugging with be ridiculously difficult. <br>Then, I tried again after a while, I went slowly and steadily, step by step, not as agressivly as the first one, and stopping to debug at each step. <br>Since each step was a smaller amount of change, and I went slower, their were less bugs, which made debugging significantly easier. This second attemt actually worked, and thus, DAMN was born. <br>You can download a version of DAMN set with 26 neurons with a dataset that trains it to learn XOR </p> <a target='_blank' href =''> here. </a> <p><br> You can also download the forward pass only which you can copy your trained weights into from the other one</p> <a target='_blank' href = ''>here.</a> <p><br>Note: The download links for the AI don't work yet.<br>Currently I am working on making DAMN recognise had written digits, orignaly I was using a generator to train it, but the generator wasn't very good, so now I am swapping it out for a MNIST data set.</p>";
            });
            let B8 = document.getElementById("B8");
            B8.addEventListener("click", () => {
                content.innerHTML = "<h2>C++ SFML</h2><p>A while ago I started learning SFML, which stands for Simple and Fast Multimedia Library. It is a multimedia library for C++, it allows C++ code to use the internet, connect to other computers, create windows, use computer speakers and microphones, and create and manipulate graphics on windows, it also allows C++ to manipulate windows to a disturbingly deep level, you can use SFML to make C++ create a window that can't be closed by clicking the X button, so in order to close it you have to use the task mangaer. Anaways, I made a small planet simulator, in which there is mars spinning around the sun and a button called add which opens a window(a graphical window, not a real one) that will eventually allow you to add more planets.<br> You can download it </p><a target='_blank' href = 'https://github.com/AmerSinghShergill/Others/tree/main'>here.</a>";
            });
            let B9 = document.getElementById("B9");
            B9.addEventListener("click", () => {
                content.innerHTML = "<h2>Other stuff</h2> <p>There are some other things, in both C++ and HTML that I have made, mainly in C++, because that was the first language I FULLY learnt, and I have made plenty of things, like a calculator for imaginary numbers, I stopped work on that though because when I was making it I accidentally misplaced the file and thought it had been deleted, then a few months later, I found it again, but I decided not to bother on it. The calculator used the console. Another C++ thing I made was a mathematical tool for calculating the angle between the intersection of a linear line and a parabola, and I graphed the result using MATPLOT++, and the console to handle Inputs and Outputs.</p> <a target='_blank' href = 'https://github.com/AmerSinghShergill/Others/tree/main'> I don't even know why I am adding these links but you can download them here</a>";
            });
            let B11 = document.getElementById("B11");
            B11.addEventListener("click", () => {
                content.innerHTML = "<h2>Volumetric Display</h2> <p>Volumetric displays are types of displays that project images in three dimensions, creating a立体 effect without the need for special glasses. A rotating volumetric display uses a spinning screen to create the 3D effect. If, for example the screen is a 8x8 dot matrix, if one LED/light on the matrix is lit, the screen will spin so fast that the light from that LED will look like one round donut, and if you turn that light on and off quickly enough at the right times, you can create 3d images. I am working on a Rotating Volumetric Display at the moment, it uses an motor from a toy my brother got at Panda Mart, a 8x8 I2C Dot/LED Matrix from Jaycar, a ESP32-S3-N16R8 (Any ESP32 will work though, the orignal ESP32 will probaly work best because it has a built in Hall Effects Sensor, you can use that to figure out exactly how fast you are spinning, and so figure out when and for how long to blink your LEDs, my system just uses a potentiometer (to manually tune it) and some good luck), a 7.4v LiPo battery with a 7.4v to 5v converter (although any battery system will technically work), and some 3d printed parts. I have not made the code for it yet, however, you can </p> <a target='_blank' href = 'https://github.com/AmerSinghShergill/Volumetric-Display-CAD-files'> download </a> <p>the CAD files for the 3d printed parts. Some of the part files may have some errors and will need correction or sanding.</p>";
            });
            let B12 = document.getElementById("B12");
            B12.addEventListener("click", () => {
                content.innerHTML = "<h2>Drone Project</h2> <p>'The cosmos is within us. We are made of star-stuff. We are a way for the universe to know itself.'<br>-Carl Sagan from <i>Cosmos</i></p><p>For a long time, since last year actualy, I have been building a drone, sometimes I stop to work on other things, like when I stopped to work on this website, the physics engine, DAMN, the volumetric display and others, they are merely pauses in the drone project, I have gone to far into the drone project to stop now, and I have made termendous progress, I have manufactured my own custom designed PCB, it took many months and lots of work to get it built, and it is essentially the bulk of the work on the drone project. When I get back to it, the next step is troubleshooting the PCBs untill they work. I used KiCad to design the PCB. KiCad is a good software because it is open source, and anything that is open source is good. The KiCad PCB gerbers and other files are available for download</p> <a target='_blank' href = 'https://github.com/AmerSinghShergill/DRONE-PROJECT'> here. </a>";
            });
            let B13 = document.getElementById("B13");
            B13.addEventListener("click", () => {
                content.innerHTML = "<h2>Random stuff with Arduinos and ESP32s</h2> <p>I have made some random projects using Arduinos and ESP32s, just randome displays and sensors strapped together, and sometimes TFT sheilds, I like TFT shields, but they use up all the pins on a arduino, and it is hard to find any documentation on some models.</p>";
            });
            let B14 = document.getElementById("B14");
            B14.addEventListener("click", () => {
                content.innerHTML = "<h2>Model Rockets: Apprentice</h2> <p>Model rockets are small rockets, often built by hobbists that are launced using rocket motors, wich are uncannily cheap and dangerous, especial the smaller ones, which you just need a easy to get license to buy. To by bigger ones you need L1, L2, or even better, L3 certifactes, which to get, say a L1, you need to build a rocket that uses a L1 motor, and launces and lands safely, and is also inspected py two TAPS, for L2 and L3, along with building a rocket, you also have to pass a test. There are two major rocketry assocations that offer these liscenses, they are the National Association of Rocketry (NAR), and Tripoli, NAR is only in america, while Tripoli is based in America but serves in 20+ countries including Australia. I work under Trripoli, I think my liscense is exipered, so next time I want to go to the VAR (Victorian Association of Rocketry) launch site and launch something, I have to renew my lisense. I can't get my L1/L2/L3 as I am under age for that, unless I go under the Tripoli mentor program I can't. I am currently a L0. Enough about the licenses, I have built a model rocket kit called the Apprentice, I launced it with B4-4 motors once at the VAR. It is a kit built by Apogee. I have plans to get the Apprentice ready to fly again, and this time I want to modify some things, like removeing the motor mount so I can use a 24mm Estes C11-7 motor instead of sticking with the weaker B4-4s. Since the motor is more powerful, I will add a avionics bay which uses a microcontroller and a MPU6050 to track its position using dead guesing.</p>";
            });
            let B15 = document.getElementById("B15");
            B15.addEventListener("click", () => {
                content.innerHTML = "<h2>Contact</h2> <p> You can contact me on my gmail at Arduino.visualstudio.rocket@gmail.com, or use discord, my username is Arduino.";
            });
            let B16 = document.getElementById("B16");
            B16.addEventListener("click", () => {  
                content.innerHTML = "<h2>Space</h2> <p>Look at this image, can you see that tiny dot? <BR>Yeah right their, that dot.<br> That dot, is the earth.</p> <img style='width: 30%; height: 40%;' src='https://science.nasa.gov/wp-content/uploads/2024/04/pale-blue-dot-revised.jpg?resize=2000,1979' alt='If this image doesn't show, that would be so annoying.'>Pale Blue Dot<img> <br> <p>\"The cosmos is within us. We are made of star-stuff. We are a way for the universe to know itself\"<br>-Carl Sagan from <i>Cosmos</i></p><br><br> <p>That image is called the Pale Blue Dot, and every single thing you've ever toucked, and every person you've ever met, or known, and the whole world really is on that tiny dot.</p><br><br><p>That image was taken by Voyager 1, from 6 billion km away, launched in 1977. The image is called <i>The Pale Blue Dot</i>.<br>It is currently the farthest man made object from earth, and is currentrly out side the solar system, <br>it takes just over 24 hours to send a signal to it, and another 24 hours to get a signal back. <br>It is currently  25.93 billion kilometers away from earth, and is travelling at ~16.9 km/s, or ~60,905 km/h. <br>When the Pale Blue Dot Photo was taken however, it was only 6 billion km away, in February 14, 1990. <br>Just 34 minutes after taking the pale blue dot photo, Voyager 1s <br>cameras were permanently shutdown to conserve power.</p>";
            });
        </script>
    </body>
</html>
