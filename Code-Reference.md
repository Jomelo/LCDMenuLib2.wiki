Defines:

#Makros
All Makros start "LCDML_"
```
LCDML_createMenu(count_of_menu_elements);
LCDML_setup(count_of_menu_elements);
LCDML_add(id, parent, child, content, callback);
LCDML_addAdvanced(id, parent, child, condetion, content, callback, param, settings);
LCDML_getContent(var, id);
```

#LCDMenuLib methods
All methods can be called with "LCDML."
```
// constructor
LCDMenuLib2(LCDMenuLib2_menu &p_r ,const uint8_t p_rows, const uint8_t p_cols, LCDML_FuncPtr contentUpdate, LCDML_FuncPtr contentClear, LCDML_FuncPtr menuControl);
              
// public methods
void loop();
void loop_menu();
void loop_control();

 // Menu           
LCDMenuLib2_menu * MENU_getObj();
void    MENU_display(uint8_t update=0);   
void    MENU_goRoot();                    
uint8_t MENU_getLayer();                  
uint8_t MENU_getCursorPos();              
uint8_t MENU_getCursorPosAbs();           
uint8_t MENU_getChilds();                 
uint8_t MENU_getParentId();               
uint8_t MENU_getParentId(uint8_t p_layer);
uint8_t MENU_getScroll(void);
void    MENU_enRollover(void);
void    MENU_disRollover(void);

// BT = Button
boolean BT_setup();     
void    BT_enter();     
void    BT_up();        
void    BT_down();      
void    BT_left();      
void    BT_right();     
void    BT_quit();     
void    BT_resetAll();  
void    BT_resetEnter();
void    BT_resetUp();   
void    BT_resetDown(); 
void    BT_resetLeft(); 
void    BT_resetRight();
boolean BT_checkAny();  
boolean BT_checkEnter();
boolean BT_checkUp();                      
boolean BT_checkDown();                    
boolean BT_checkLeft();                    
boolean BT_checkRight();                   

// Display              
void    DISP_menuUpdate();                 
void    DISP_clear();                      
boolean DISP_checkMenuUpdate();            
boolean DISP_checkMenuCursorUpdate();      
uint8_t DISP_getMenuContentId(uint8_t n);  
           
// Menu function
boolean FUNC_setup();                      
boolean FUNC_loop();                       
boolean FUNC_close();                      
void    FUNC_goBackToMenu(uint8_t e=0);    
uint8_t FUNC_getID();                                   
void    FUNC_setLoopInterval(unsigned long t);
void    FUNC_disableScreensaver();
  
// Timmer
boolean TIMER_ms(unsigned long &var, unsigned long t);  
void    TIMER_msReset(unsigned long &var);              
boolean TIMER_us(unsigned long &var, unsigned long t);  
void    TIMER_usReset(unsigned long &var);              

// Other
boolean OTHER_jumpToFunc(LCDML_FuncPtr_pu8 p_search);      

// Screensaver
void    SCREEN_enable(LCDML_FuncPtr_pu8 function, unsigned long t); 
void    SCREEN_disable();                                           
void    SCREEN_resetTimer();                                        
void    SCREEN_start();
```


#Menu Item Methoden
```
LCDMenuLib2_menu(uint8_t p_id, uint8_t p_param, uint8_t p_configuration, LCDML_FuncPtr_pu8 p_callback_function, LCDML_FuncPtr_rb p_condetion_function); 
LCDML_FuncPtr_pu8 getCbFunction();
void addChild(LCDMenuLib2_menu &c);
LCDMenuLib2_menu * getChild(uint8_t which);   
LCDMenuLib2_menu * getSibling(uint8_t howfar);
LCDMenuLib2_menu * getParent();
uint8_t getID();                              
boolean checkCondetion();                     
uint8_t getParam();                           
boolean checkType_menu();
boolean checkType_dynParam();
void callback(uint8_t p);                     
boolean checkCallback();
```
                      





