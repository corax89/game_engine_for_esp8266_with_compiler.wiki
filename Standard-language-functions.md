## Working with the screen
### void setimagesize(fixed size); 
sets the size of the Image using a multiplier indicating the size.Affects only the functions putimage, putimage, putimagerle
* `setimagesize(2.1)`;

### void setclip(int x, int y, int width, int height);
sets the area in which the drawing and scrolling takes place. Does not affect sprites.

### void gotoxy(int x, int y);
moves the Cursor to the Text screen co-ordinates denoted by x & y.
* `gotoxy(6,6);`

### void scroll(int dir);
scrolls the Screen in the direction indicated by dir.
2 = x – 1 (i.e. Left)
1 = y – 1 (i.e. Up)
0 = x+ 1 (i.e. Right)
any other number = y + 1 (i.e. Down)
* `scroll(2);`

### void delayredraw();
delays the redrawing of the Screen for a small period of time

### void clearscreen();
Clears the entire screen with the color setbgcolor. Does not affect sprites.

## Image work
### void putimage(int address, int x, int y, int w, int h);
puts an image on the Screen. The image is denoted by address.
The Screen co-ordinates by x & y, and the image width & height
by w & h.
* `putimage(eat_spr, eatx * 3, eaty * 3, 3, 3);`

### void putimage1bit(int address, int x, int y, int w, int h);
puts a 1bit image on the Screen. The image is denoted by address.
The Screen co-ordinates by x & y, and the image width & height
by w & h.
* `putimage1bit(startscreen, 0, 16, 64, 32);`

### void putimagerle(int address, int x, int y, int w, int h);
puts an RLE image on the Screen. The image is denoted by
address. The Screen co-ordinates by x & y, and the image width &
height by w & h.
* `putimagerle(earth, 0, 0, 16, 16);`

## Work with palette and colors.
### void setpallette(int n, int r5g6b5);
changes the Palette colour denoted by n to the colour denoted by
r5g6b5 (as an RGB value).
* `setpallette(14, 0xE718);`

### void setcolor(int color);
sets the current Pen colour to the colour from the Palette denoted
by col (i.e. a value between 0 & 15).
* `setcolor(0);`

### void setbgcolor(int color); 
sets the current Background colour to the colour from the Palette denoted
by col (i.e. a value between 0 & 15).
* `setcolor(0);`

## Working with sprites
int spritegetvalue(int n, int type);

void spritesetvalue(int n, int type, int value);

int angbetweenspr(int n1, int n2);

void getsprite(int n, int address);

void putsprite(int n, int x, int y);

void spritespeed(int n, int speed, int direction);

int getspriteinxy(int x, int y);

/*type is 
 S_X, S_Y, S_SPEEDX, S_SPEEDY, S_WIDTH, S_HEIGHT, S_IS_ONEBIT,
 S_ANGLE, S_LIVES, S_COLLISION, S_SOLID, S_GRAVITY, S_ON_COLLISION,
 S_ON_EXIT_SCREEN, S_IS_SCROLLED, S_FLIP_HORIZONTAL*/

## Working with geometry
void putpixel(int x, int y);

int getpixel(int x, int y);

void line(int x, int y, int x1, int y1);

void rect(int x, int y, int x1, int y1);

void fillrect(int x, int y, int x1, int y1);

void triangle(int x, int y, int x1, int y1, int x2, int y2);

void filltriangle(int x, int y, int x1, int y1, int x2, int y2);

void circle(int x, int y, int radius);

void fillcircle(int x, int y, int radius);

## Working with strings
char putchar(char c);

int puts(char[] message);

int putn(int number);

int printf(char[] formatString, arg-list...);

int getchar();

## Working with a tile map.
void loadtile(int adress, int imgwidth, int imgheight, int width, int height);

void drawtile(int x, int y);

int gettileinxy(int x, int y); 

## Working with particles
void setparticle(int gravity, int count, int time);

void setemitter(int time, int dir, int dir1, int speed);

void emittersize(int width, int height, int size);

void drawparticle(int x, int y, int color);

## Button operation
int getkey();
/*key is KEY_UP, KEY_LEFT, KEY_DOWN, KEY_RIGHT, 
KEY_A, KEY_B, KEY_SELECT, KEY_START */

## Working with timers
void settimer(int n, int time);

int gettimer(int n);

/* n: 0 - 7 */

## Working with data storage
int savedata(int name, int array, int count);

int loaddata(int name, int array);

## Working with sound and music
void tone(int freq, int delay);

void loadrtttl(int address, int isLoop);

void playrtttl();

void pausertttl();

void stoprtttl();

## Mathematical functions

fixed sin(int angle);
fixed cos(int angle);
int distance(int x1, int y1, int x2,  int y2);

## Working with memory
*int malloc(int size);

void free(*int array);

void memcpy(*int array1, *int array2, int size);