# **Opis obiektu typu TextButton**

Jest to klasa odpowiedzialna za Przyciski, które jako swoje tło przyjmuje podany tekst. Sama klasa TextButton jest klasą z której będą dziedziczyły inne klasy, a ten obiekt ma za zadanie obsługę wszystkich czynności wspólnych dla wszystkich Przycisków.

## **Pochodne klasy TextButton**
 - NavigationTextButton
 - ExitTextButton

### **Pola**:
 - [String](https://developer.android.com/reference/java/lang/String) text: zmienna przechwoująca informacje o tekście
 - [StaticLayout](https://developer.android.com/reference/android/text/StaticLayout) staticLayout: zmienna która ma wyświtlać tekst
 - [StaticLayout.Builder](https://developer.android.com/reference/android/text/StaticLayout.Builder) staticLayoutBuild: Zmienna do przechowywania classy do budowania obiektu do wyświetlania tekstu
 - int x: współrzędna obiektu na osi X
 - int y: współrzędna na osi Y
 - int width: szerokość przycisku
 - int height: wysokośc przycisku
 - int activeMusicToChange: wskazuje na numer muzyki, która ma być grana po zmianie sceny
 - boolean clicked: zmienna określająca czy przycisk został wciśnięty
 - [TextPaint](https://developer.android.com/reference/android/text/TextPaint) paint: zmienna przechowująca parametry przycisku

### **Konstruktory**:
 - TextButton([Context](https://developer.android.com/reference/android/content/Context) context, [String](https://developer.android.com/reference/java/lang/String) text, int x, int y, int font, int color, int fontSize, int width): Konstruktor tworzący obiekt typu TextButton, w pozycji x i y (lewy górny róg), który posiada jako swoje tło podany tekst, będzie przyjmować odpowiedni font z folderu res, nadawał tekstowi kolor i tworzył tekst o podanym rozmiarze. Jeżeli tekst przekroczy długość podana w zmienne width, to przejdzie do nowej linii.
 - TextButton([Context](https://developer.android.com/reference/android/content/Context) context, [String](https://developer.android.com/reference/java/lang/String) text, int x, int y, int font, int color, int fontSize, int width, int changeActiveMusic): Konstruktor tworzący obiekt typu TextButton, w pozycji x i y (lewy górny róg), który posiada jako swoje tło podany tekst, będzie przyjmować odpowiedni font z folderu res, nadawał tekstowi kolor i tworzył tekst o podanym rozmiarze. Jeżeli tekst przekroczy długość podana w zmienne width, to przejdzie do nowej linii. Po naciśnięciu przycisku z tym konstruktorem, muzyki odtwarzana w tle zostanie zmieniona na odpowiadający jej numer

### **Metody**:
 - boolean isClicked(float clickedX, float clickedY): metoda, która sprawdza czy miejsce o podanych współrzędnych zawiera obiekt typu TextButton i zwraca odpowiednia wartość logiczną 
 - void setClicked(boolean c): metoda, która ustawia zmienna clicked w zależności od zmiennej c podanej jako parametr
 - void update(): metoda w której ma zostać napisany kod, który ma zostać wykonany po kliknięciu na dany przycisk
 - void reciveTouch([MotionEvent](https://developer.android.com/reference/android/view/MotionEvent) event): metoda, która ma odbierać czy obiekt typu TextButton został naciśnięty
 - void draw([Canvas](https://developer.android.com/reference/android/graphics/Canvas) canvas): metoda odpowiedzialna za narysowanie przycisku na ekranie