# **Opis obiektu typu Scene**

Jest to klasa abstrakcyjna, która ma służyć jako baza do tworzenia scen jak i obiekt, pozwalający na obsługę managera scen.

### **Metody**:
 - void draw([Canvas](https://developer.android.com/reference/android/graphics/Canvas) canvas): metoda która ma obsługiwać wszystkie operacje rysowania na ekranie.
 - void update(): metoda, która ma docelowo sprawdzać czy dany warunek dostał spełniony i wykonanie kodu odpowiadającego temu warunkowi.
 - void reciveTouch([MotionEvent](https://developer.android.com/reference/android/view/MotionEvent) event): metoda, która jest odpowiedzialna za sprawdzanie czy na danej scenie obiektu typu MotionEvent zebrał informacje od dotyku.
 - void terminate(): metoda, która ma odpowiadać za to co się wydarzy przy zamknięciu sceny.