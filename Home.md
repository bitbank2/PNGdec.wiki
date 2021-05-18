## Public API
The PNG class exposes a few simple methods detailed below. The more challenging part of using it is when you're using a new type of media/file and/or display and need to write your own callback functions. Those are documented below the API section.<br>

This is the entire class definition for PNG:<br>

```C
class PNG {
  public:
    int openRAM(uint8_t *pData, int iDataSize, PNG_DRAW_CALLBACK *pfnDraw);
    int openFLASH(uint8_t *pData, int iDataSize, PNG_DRAW_CALLBACK *pfnDraw);
    int open(char *szFilename, PNG_OPEN_CALLBACK *pfnOpen, PNG_CLOSE_CALLBACK *pfnClose, PNG_READ_CALLBACK *pfnRead, PNG_SEEK_CALLBACK *pfnSeek, PNG_DRAW_CALLBACK *pfnDraw);
    void close();
    int decode(void *pUser, int iOptions);
    int getWidth();
    int getHeight();
    int getBpp();
    int hasAlpha();
    uint32_t getTransparentColor();
    int isInterlaced();
    uint8_t * getPalette();
    int getPixelType();
    int getLastError();
    int getBufferSize();
    uint8_t *getBuffer();
    void setBuffer(uint8_t *pBuffer);
    void getLineAsRGB565(PNGDRAW *pDraw, uint16_t *pPixels, int iEndianness, uint32_t u32Bkgd);

  private:
    PNGIMAGE _png;
};
```

The class is basically a C++ wrapper of C code which does all of the actual work. The PNGIMAGE structure is kept private, but is passed as a pointer to the 'worker' functions. This makes it easy to lift out the C code if you want to use it in a pure C project. Here are details of each method:<br>
<br>
**open()**<br>
There are two versions of the open method - one for PNG images in memory and another for images coming from a file. Both return 1 for success, 0 for failure. The success or failure depends not just on the file successfully opening, but also on the PNG image file being parsed a little to gather the size and options. Once this function returns successfully, you can use `getWidth()` and `getHeight()`.<br>
<br>
**close()**<br>
You can call this any time to close the file handle associated with your PNG image. For PNG files coming from memory, this has no effect.<br>
<br>
**playFrame()**<br>
This method decodes the current frame, updates the internal file pointer to the start of the next frame and return 1 if there are additional frames to decode or 0 if the last frame has just been decoded. You can optionally have the AnimatedGIF code manage the timing of the frames by setting bSync to true. For example, if the GIF file frameDelay is set to 100ms (10 FPS) and it takes 20ms to decode+display the frame, bSync set to true will wait for the other 80ms to pass. If you want to draw frames as fast as possible or manage the timing in your code, set bSync to false. The delayMilliseconds parameter (optional - set to NULL to ignore) will return the number of milliseconds the frame is to be displayed. Each frame can have a unique delay value.<br>
It's important to understand the each frame in a GIF animation only has to contain the changed pixels. In other words, if you want to jump forwards or backwards by N frames, you would have to re-decode the entire sequence from the start. This is why I don't offer a method to let you navigate the frames except in a forward direction, one at a time.<br>
<br>
**getWidth()**<br>
Returns the width in pixels. This can be called any time after a successful open().<br>
<br>
**getHeight()**<br>
Returns the height in pixels. This can be called any time after a successful open().<br>
<br>
**allocFrameBuf(GIF_ALLOC_CALLBACK *pfnAlloc)**<br>
If your MCU/System has enough RAM to hold the entire canvas image, use this option to simplify and potentially speed up the drawing. By allocating a buffer, you allow the disposal options and transparent pixels to be drawn internally and then the draw function only needs to display the pixels instead of doing lower level operations on them. You provide a simple callback function that can allocate a block of memory.<br>
<br>
**freeFrameBuf(GIF_FREE_CALLBACK *pfnFree)**<br>
When you're finished decoding the current image, this will free the internal buffer.<br>
<br>
**getFrameBuf()**<br>
Returns the internal pointer to the canvas image. If you don't want to draw the GIF line by line, then after decoding a frame, this pointer will point to the start of the entire frame. You must successfully call allocFrameBuf() before using this.<br>
<br>
**setDrawType(int iDrawType)**<br>
Another option to simplify the GIF_DRAW_CALLBACK code. By default, the pixels passed to the draw callback are 'raw' in that they need to be translated through the current palette. Call this function with GIF_DRAW_COOKED to have the AnimatedGIF library do the palette translation for you and then the draw function will get pixels read to send to the display. This option is only available when allocFrameBuf() has been called successfully because it requires more memory.<br>
<br>
**getLastError()**<br>
Returns the last error or 0 (GIF_SUCCESS) if there was none. See AnimatedGIF.h for a list of error codes<br>
<br>
**getInfo(GIFINFO *pINFO)**<br>
Returns information about animated sequences (see structure below). This function may take a long time to return depending on the size of the file and if it's stored on a slow media such as a SDCard.<br>
<br>

## The Callback Functions
There are 7 callback functions defined by PNGdec. If you're displaying a PNG from memory and providing a buffer which can hold the entire image, then you don't need to provide any callback functions. If you are decoding from memory and want the image sent a line at a time, then you only need to provide a single function - PNG_DRAW_CALLBACK because the memory 'file' functions are provided for you inside the PNGdec library code. The example sketches contain code which implements this sufficiently to display most PNGs properly on any LCD. Let's see what's involved in implementing it. Here's the function prototype:<br>

```C
typedef void (PNG_DRAW_CALLBACK)(PNGDRAW *pDraw);
```

The PNGDRAW structure:<br>

```C
typedef struct png_draw_tag
{
  int y; // current line being drawn (0 = top line of image)
  int iWidth; // width of the current line
  uint8_t *pPixels; // source pixels for this line (native format)
  uint8_t *pPalette; // palette entries (if defined)
} PNGDRAW;
```

Hopefully you find the comments for each member variable pretty clear. The PNGDRAW callback is tasked with drawing the current scanline on the display. It's provided with the native pixels and possibly a palette (for indexed color images).<br>
<br>
The other 4 callback functions need to be implemented if you're working with files. They implement the standard functions of open, close, read, and seek:<br>

```C
typedef void * (PNG_OPEN_CALLBACK)(char *szFilename, int32_t *pFileSize);
typedef void (PNG_CLOSE_CALLBACK)(void *pHandle);
typedef int32_t (PNG_READ_CALLBACK)(PNGFILE *pFile, uint8_t *pBuf, int32_t iLen);
typedef int32_t (PNG_SEEK_CALLBACK)(PNGFILE *pFile, int32_t iPosition);
typedef void * (PNG_ALLOC_CALLBACK)(uint32_t iSize);
typedef void (PNG_FREE_CALLBACK)(void *buffer);
```

The challenge with the file system callbacks is that file access on Arduino is usually not associated with a simple file handle, but with a C++ class. In order to manage this in a generic way that will work for all possible systems, the PNGdec class holds onto a `void *` pointer which you would like use to hold a class pointer. Let's look at the PNG_CLOSE_CALLBACK function I wrote for the Arduino SD library to understand how this is done:<br>

```C
void PNGCloseFile(void *pHandle)
{
  File *f = static_cast<File *>(pHandle);
  if (f != NULL)
    f->close();
}
```

The trick to making it all work is just to use `static_cast` to convert the `void *` into whatever class you need to access files.<br>
<br>
See any of the sdcard example sketches for how to implement the other callback functions.<br>



