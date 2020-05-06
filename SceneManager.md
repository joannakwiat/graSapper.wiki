# **Opis obiektu typu SceneManager**

Jest to klasa, której obiekt ma za zadanie obsługę tego, która scena powinna być odtwarzana, jak i dbanie o prawidłowe obsługiwanie scen i ich kolejność. W nim również jest przechowywana informacja o kolejność scen.

## **Dodawanie nowych scen**

Aby dodać nową scenę należy w konstruktorze tego obiektu dodać nowy element do listy scen, kolejność w kodzie będzie odpowiadać numerowi sceny licząc od 0 

### **Pola**
 - ArrayList<Scene> scanes: Lista scen, do której będą dodawane kolejne obiektu typu Scene
 - static int ACTIVE_SCENE: Zmienna typu całkowitego, odpowiedzialna za zmienianie aktualnie wyświetlanej sceny

### **Metody**
 - SceneManager([Context](https://developer.android.com/reference/android/content/Context) context): Konstruktor, który przyjmuje obiekt typu [Context](https://developer.android.com/reference/android/content/Context) i przekazuje go do nowych scen, aby każda scena mogła go używać
 - draw([Canvas](https://developer.android.com/reference/android/graphics/Canvas) canvas): metoda, która rysuje aktywną scenę.
 - update(): metoda, która sprawdza warunki aktywnej sceny.
 - reciveTouch([MotionEvent](https://developer.android.com/reference/android/view/MotionEvent) event): metoda, która ma za zadanie odbierać informację od dotyku dla aktywnej sceny.
