# Overview
The entire Java API class is located in the package `in.derros.jni` and class `UDPStreamer`. The API provides a general interface to stream, store, and display video frames. LZ4 as well as JPEG compressions are enabled by default in UDPStreamer, providing better speed for network transportation. The streamer comprises of two parts:
 - The **Client**: The client is connected to a camera. The client grabs frames from a camera and sends them to the server for display. The client can also return a frame to Java for manipulation or store the frame to a specified location on disk. The client can also send a custom frame.
 - The **Server**: The server accepts the frames sent by the client. The server reconstructs the frames, decompresses them, and can either display them, return them to Java for processing, or store them to disk.

The general idea behind designing the Java interface is to use as much C++ as possible to reduce performance overheads; as you can see, very little work is done through Java and most of the work is done by C++ methods through the Native Interface.

It is notable here that the server displays the images through a native JNI method calling OpenCV's `highgui` instead of using JavaFX or Swing. Therefore, the speed is faster and no transformation into BufferedImage or other Java-style image classes is needed.

# Documentation

## Available Constructors

### Default constructor
Takes in the *full* library path, and the mode of operation. `mode` can be either `client` or `server`, but nothing else. Values such as server address and port will be taken from the default values defined in `Library.cpp`. Testing only.
```
    public UDPStreamer(String lp, String mode)
```
### Client-specific constructor
This constructor takes in custom parameters for the client. The camera number specifies which camera to use, and the encode quality can be anything between 1 and 100 (with 100 being no compression at all). Compression is provided by LZ4 and JPEG. Frame width and height are the size of the frame you want to use. By default the frame width and height is `1280w` x `720h`. Again, `lp` specifies the FULL library path to the `.so` file, e.g. `/home/somebody/lib/libUDPStreamer.so`.
```
    public UDPStreamer(String lp,
                       String serverAddress,
                       short serverPort,
                       int cameraNumber,
                       int encodeQuality,
                       int frameWidth,
                       int frameHeight)
```
### Server specific constructor
The short value after the full library path specifies which port the server is to listen on.
```
    public UDPStreamer(String lp, short portOfThisServer)
```
### Constructors using `System.loadLibrary()` instead of `System.load()`
By utilizing these constructors, you can simply use the relative name, e.g. `libUDPStreamer` instead of a full path. However you'll need to run Java by specifying a path to the .so file, e.g. `java -D/home/somebody/somelib`. Java automatically searches the library to find matches. To use these constructor, you simply have to pass in one extra boolean value (doesn't matter whether it's `true` or `false`).
#### Default
```
    public UDPStreamer(String libraryName, String mode, boolean useSystemLibraryPath)
```
#### Client
```
    public UDPStreamer(String libraryName,
                       String serverAddress,
                       short serverPort,
                       int cameraNumber,
                       int encodeQuality,
                       int frameWidth,
                       int frameHeight,
                       boolean useSystemLibraryPath)
```
#### Server
```
    public UDPStreamer(String libraryName, short portOfThisServer, boolean useSystemLibraryPath)
```
## Generic Methods
These methods are usable for both the server and the client.
### `close()`
Properly closes the socket and the connection. **MUST BE** explicitly called when a program ends, otherwise the socket won't be properly closed.
```
    public void close()
```
### `genericGrabFrame()`
Grabs a frame, and
 - For the client, send the frame and return the frame as a byte array for manipulation
 - For the server, returns the frame sent by the client (blocking)
```
    public byte[] genericGrabFrame()
```
### `genericWriteAndSendFrame()`
For the client:
Grabs a frame, writes the frame to a specified file path, and sends it.

For the server:
Grabs a frame and writes it to the specified location on disk.

**Note**: `path` must be the FULL path to a location. e.g. `/home/somebody/Pictures/test.jpg`. Images formatted in JPEG.
```
    public void genericWriteAndSendFrame(String path)
```
## Client-Specific Methods
These methods can only be called by client. They use an assertion check to check whether if the operation mode is correctly set to the client. **Note**: Calling methods belonging to the correct mode is important. Otherwise the C++ objects instantialized via JNI won't be properly called, thus they'll cause strange problems.

### `clientGrabFrame()` - Sends and returns a frame
The method takes a frame from the camera, sends it, and returns it in a byte array format for manipulation.
```
    public byte[] clientGrabFrame() {
        assert this.mode == 0;
        return _n_Client_grabFrame();
    }
```
### `clientSendOneFrame()` - Only sends ONE frame
This method takes one frame from the camera, and sends it (without returning anything).
```
    public void clientSendOneFrame() {
        assert this.mode == 0;
        _n_Client_sendFrame();
    }
```
### `clientStreamFrame` - Only returns ONE frame
This method only returns one newest frame from the camera WITHOUT sending it. Useful if you want UDPStreamer to act as a standalone library for image grabbing and manipulation, or if you want to send the manipulated image.
```
    public byte[] clientStreamFrame() {
        assert this.mode == 0;
        return _n_Client_streamFrame();
    }
```
### `clientBlockingSendFrame()` - Uses a while(true) loop to send frames
This method is blocking and never quits. This method utilizes a loop to send fresh frames grabbed from the camera.
```
    public void clientBlockingSendFrame() {
        assert this.mode == 0;
        while (true) {
            _n_Client_sendFrame();
        }
    }
```
### `clientSendCustomFrame()` - Sends custom frame in byte array
This method sends one custom frame provided by byte array.
```
    public void clientSendCustomFrame(byte[] bs) {
        assert this.mode == 0;
        _n_Client_sendCustomFrame(bs);
    }
```
### `clientWriteAndSendFrame()` - Writes a frame to file and sends it
This method writes a frame to a file on disk and sends the frame to the server. **Note**: The `path` variable must provide the **FULL** path to the image file, and the file must end in .jpeg or .jpg extension.
```
    public void clientWriteAndSendFrame(String path) {
        assert this.mode == 0;
        _n_Client_writeAndSend(path);
    }
```
### `clientWriteFrame()`
This method only writes a frame to disk without sending it.
```
    public void clientWriteFrame(String path) {
        assert this.mode == 0;
        _n_Client_writeFrame(path);
    }
```
### `clientWriteAndSendCustomFrame()` - writes and sends custom frame
This method writes a custom frame provided in a byte array to disk, and sends the frame to the remote server.
```
    public void clientWriteAndSendCustomFrame(String path, byte[] bs) {
        assert this.mode == 0;
        _n_Client_writeAndSendCustom(path, bs);
    }
```
### `clientWriteCustomFrame()` - writes custom frame to disk
This method writes a custom frame given in a byte array to disk without sending it. The format is JPEG and the path must be provided as a full path, specifying the file extension as .jpeg/.jpg.
```
    public void clientWriteCustomFrame(String path, byte[] bs) {
        assert this.mode == 0;
        _n_Client_writeCustomFrame(path, bs);
    }
```
## Server-specific methods
These methods are server-specific. Again, do not call them when not operating in the `server` mode.
### `serverShowFrameBlocking()` - shows a video stream using Opencv's `highgui`
This method shows a video stream using OpenCV's `highgui` utility. It is blocking and never quits.
```
    public void serverShowFrameBlocking() {
        assert this.mode == 1;
        _n_Server_showFrame_blocking();
    }
```
### `serverRetrieveFrame()` - retrieves one frame from the client
This method retrieves one frame in byte array format from the client.
```
    public byte[] serverRetrieveFrame() {
        assert this.mode == 1;
        return _n_Server_retrieveFrame();
    }
```
### `serverWriteReceivedFrame()` - writes received frame to disk
This method writes a received frame to disk with the specified full `path` variable.
```
    public void serverWriteReceivedFrame(String path) {
        assert this.mode == 1;
        _n_Server_writeRetrivedFrame(path);
    }
```
### `serverWriteAndShowReceivedFrame()` - writes and shows a frame
This method writes the received frame to disk at the location specified by `path`, and then shows it using `highgui`.
```
    public void serverWriteAndShowReceivedFrame(String path) {
        assert this.mode == 1;
        _n_Server_showAndWriteFrame(path);
    }
```

