# **Opis obiektu typu Button**

Jest to klasa odpowiedzialna za Przyciski, które jako swoje tło przyjmują obiekt typu Bitmap. Sama klasa Button jest klasą z której będą dziedziczyły inne klasy, a ten obiekt ma za zadanie obsługę wszystkich czynności wspólnych dla wszystkich Przycisków.

## **Pochodne klasy Button**
 - NavigationButton
 - TitleScreenButton

### **Pola**:
 - [Bitmap](https://developer.android.com/reference/android/graphics/Bitmap) bitmap: obraz, który będzie tłem przycisku
 - int x: współrzędna obiektu na osi X
 - int y: współrzędna na osi Y
 - int width: szerokość przycisku
 - int height: wysokośc przycisku
 - int activeMusicToChange: wskazuje na numer muzyki, która ma być grana po zmianie sceny
 - boolean clicked: zmienna określająca czy przycisk został wciśnięty
 - [Paint](https://developer.android.com/reference/android/graphics/Paint) paint: zmienna przechowująca parametry przycisku

### **Konstruktory**:
 - Button([Context](https://developer.android.com/reference/android/content/Context) context, [Bitmap](https://developer.android.com/reference/android/graphics/Bitmap) bitmap, int x, int y): Konstruktor tworzący obiekt typu Button, w pozycji x i y (lewy górny róg), który posiada jako swoje tło obraz ze zmienne bitmap.
 - Button([Context](https://developer.android.com/reference/android/content/Context) context, [Bitmap](https://developer.android.com/reference/android/graphics/Bitmap) bitmap, int x, int y, int width, int height): Konstruktor tworzący obiekt typu Button, w pozycji x i y (lewy górny róg), który posiada jako swoje tło obraz ze zmienne bitmap, obiekt zostanie przeskalowany do podanej szerokości i wysokości.
 - Button([Context](https://developer.android.com/reference/android/content/Context) context, [Bitmap](https://developer.android.com/reference/android/graphics/Bitmap) bitmap, int x, int y, int width, int height, int changeActiveMusic): Konstruktor tworzący obiekt typu Button, w pozycji x i y (lewy górny róg), który posiada jako swoje tło obraz ze zmienne bitmap, obiekt zostanie przeskalowany do podanej szerokości i wysokości. po naciśnięciu przycisku z tym konstruktorem, muzyki odtwarzana w tle zostanie zmieniona na odpowiadający jej numer

### **Metody**:
 - boolean isClicked(float clickedX, float clickedY): metoda, która sprawdza czy miejsce o podanych współrzędnych zawiera obiekt typu Button i zwraca odpowiednia wartość logiczną 
 - void setClicked(boolean c): metoda, która ustawia zmienna clicked w zależności od zmiennej c podanej jako parametr
 - void update(): metoda w której ma zostać napisany kod, który ma zostać wykonany po kliknięciu na dany przycisk
 - void reciveTouch([MotionEvent](https://developer.android.com/reference/android/view/MotionEvent) event): metoda, która ma odbierać czy obiekt typu Button został naciśnięty
 - void draw([Canvas](https://developer.android.com/reference/android/graphics/Canvas) canvas): metoda odpowiedzialna za narysowanie przycisku na ekranie