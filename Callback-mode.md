This is now only a quick overview for me to make sure I don't forget.
A more expanded version on things will come later.

~~~C++
// Always
void BUB_Draw();
void BUB_Update();
void BUB_Load();
// Callback mode only
void BUB_KeyPressed(string name,int code);
void BUB_KeyReleased(string name,int code);
void BUB_MousePressed(string button,int x, int y); // button could be "Left", "Right" or "Center"
void BUB_MouseReleased(string button,int x, int y); 
void BUB_MouseMove(int x, int y); 
~~~