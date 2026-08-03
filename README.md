# ARvisitingCard
My progress in a visiting card
For this project, I built a web-based AR visiting card using Three.js and MindAR.js. The main goal was to make an interactive card that plays a video on top of it when you scan it with a phone camera—all inside the browser, so nobody has to install any extra apps.

I started by converting the card image into a .mind target file using MindAR's compiler. Then in JavaScript, I set up the scene and camera stream. I created a video element, mapped it onto a PlaneGeometry as a VideoTexture, and attached that plane to the tracked card anchor. I also made sure the WebGL renderer background was transparent so the webcam feed shows up underneath the 3D model properly.

To keep things running smoothly and avoid playing audio in the background, I added event listeners (onTargetFound and onTargetLost). So when the camera sees the card, the video automatically plays, and as soon as you look away, it pauses. Finally, I tested everything locally using Ngrok to get an HTTPS link for my mobile camera, debugged it, and hosted the final version on GitHub Pages.
