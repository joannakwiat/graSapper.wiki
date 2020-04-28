# **Opis obiektu typu Text**

Jest to klasa odpowiedzialna za wyświetlanie tekstu na ekranie w podanej lokalizacji, i przy odpowiednich własnościach tekstu.

### **Pola**:
 - [String](https://developer.android.com/reference/java/lang/String) text: zmienna przechowująca informacje o tekście
 - [StaticLayout](https://developer.android.com/reference/android/text/StaticLayout) staticLayout: zmienna która ma wyświtlać tekst
 - [StaticLayout.Builder](https://developer.android.com/reference/android/text/StaticLayout.Builder) staticLayoutBuild: Zmienna do przechowywania klasy do budowania obiektu do wyświetlania tekstu
 - int x: współrzędna obiektu na osi X
 - int y: współrzędna na osi Y
 - int width: szerokość przycisku
 - int height: wysokośc przycisku
 - [TextPaint](https://developer.android.com/reference/android/text/TextPaint) paint: zmienna przechowująca parametry tekstu

### **Konstruktory**:
 - Text([Context](https://developer.android.com/reference/android/content/Context) context, [String](https://developer.android.com/reference/java/lang/String) text, int x, int y, int font, int color, int fontSize, int width): Konstruktor tworzący obiekt typu Text, w pozycji x i y (lewy górny róg), który będzie wyświetlał tekst podany w zmiennej text, będzie przyjmować odpowiedni font z folderu res, nadawał tekstowi kolor i tworzył tekst o podanym rozmiarze. Jeżeli tekst przekroczy długość podana w zmienne width, to przejdzie do nowej linii.

### **Metody**:
 - void draw([Canvas](https://developer.android.com/reference/android/graphics/Canvas) canvas): metoda odpowiedzialna za narysowanie przycisku na ekranie