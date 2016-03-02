# Video streaming
To set up the camera follow the instructions to enable and install the camera at the [raspberry pi documentation](https://www.raspberrypi.org/documentation/usage/camera/python/README.md).

Using the [basic recipe](http://picamera.readthedocs.org/en/release-1.10/recipes1.html#recording-to-a-network-stream) to stream video over the network, we can connect to the raspberry pi video stream using vlc:

`vlc tcp/h264://my_pi_address:8000/ `

<pre><code>import socket
import time
import picamera

with picamera.PiCamera() as camera:
    camera.resolution = (640, 480)
    camera.framerate = 24

    server_socket = socket.socket()
    server_socket.bind(('0.0.0.0', 8000))
    server_socket.listen(0)

    # Accept a single connection and make a file-like object out of it
    connection = server_socket.accept()[0].makefile('wb')
    try:
        camera.start_recording(connection, format='h264')
        camera.wait_recording(60)
        camera.stop_recording()
    finally:
        connection.close()
        server_socket.close()
</code></pre>