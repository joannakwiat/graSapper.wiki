# **Opis obiektu typu Button**
Jest to klasa, do tworzenia animowanych obiektów i ich rysowania na ekranie. Animacje to mogą się przemieszczać po ekranie jak i zmieniać na bieżąco swoje obrazy.

### **Pola**:
 - ArrayList<[Bitmap](https://developer.android.com/reference/android/graphics/Bitmap)> frames: lista klatek animacji na sekundę
 - int startX: pozycja startowa na osi X
 - int startY: pozycja startowa na osi Y
 - float x: pozycja na osi X podczas trwania animacji
 - float y: pozycja na osi Y podczas trwania animacji
 - int endX: pozcyja końcowa na osi X
 - int endY: pozcyja końcowa na osi Y
 - int currentFrame: obecna wyświetlana klatka animacji
 - private int secondsPassed: ilość sekund, które upłynęło w obecnej animacji
 - float seconds: długość trwania animacji w sekundach
 - private float spritePerFrame: interwał do zmiany na kolejną klatkę animacji
 - private float movePerFrame: interwał do kolejnej zmiany pozycji
 - private float xChangePerFrame: zmiana co klatkę animacji w osi X
 - private float yChangePerFrame: zmiana co klatkę animacji w osi Y
 - private long lastFrameSprite: przechowuje informację o tym kiedy dokładnie została zmieniona klatka animacji
 - private long lastFrameMove: przechowuje informację o tym kiedy dokładnie została zmieniona pozycja animacji
 - boolean isPlaying: czy animacja jest odtwarzana
 - boolean loop: czy animacja ma się zapętlać

### **Konstruktory**:
 - ArrayList<[Bitmap](https://developer.android.com/reference/android/graphics/Bitmap)> frames, int startX, int startY, int endX, int endY, int seconds):

### **Metody**:
 - public void Play(): metoda, która uruchamia odtwarzanie aniamcji
 - public void Stop(): metoda, która zatrzymuje odtwarzania animacji
 - public void draw([Canvas](https://developer.android.com/reference/android/graphics/Canvas) canvas): metoda, która odpowiada za rysowanie animacji na ekrania
 - public void update(): metoda, która jest odpowiedzialna za wykonywanie obliczeń aby zapewnić odpowiednie wykonanie animacji
 - 