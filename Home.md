# Welcome to the robotarmjs wiki!

Here you will find information on how to properly use the RobotArm

To get started, create a new html page with a canvas and a script with the src attribute set to robot-arm.js.

Example html:
	~~~~
    <html>
        <body>
            <canvas id="myCanvas" width="800" height="600" />
            <script src="./robot-arm.js"></script>
            <script>
                 var canvas = document.getElementById("myCanvas");
                 robotArm.initialize(canvas);
                 // My instructions here

                 robotArm.run();
            </script>
        </body>
    </html>
	~~~~