# **Opis obiektu typu Sprite**

Jest to klasa odpowiedzialna za wyświetlanie obrazu z folderu res w podanym miejscu i o podanej szerokości i wysokości


### **Pola**:
 - [Bitmap](https://developer.android.com/reference/android/graphics/Bitmap) bitmap: zmienna przechowująca obraz
 - int x: współrzędna obiektu na osi X
 - int y: współrzędna na osi Y
 - int width: szerokość przycisku
 - int height: wysokość przycisku

### **Konstruktory**:
 - Sprite([Bitmap](https://developer.android.com/reference/android/graphics/Bitmap) bitmap, int x, int y): Konstruktor tworzący obiekt typu Sprite, w pozycji x i y (lewy górny róg), który przyjmuje swój obraz ze zmiennej bitmap.
 - Sprite([Bitmap](https://developer.android.com/reference/android/graphics/Bitmap) bitmap, int x, int y, int width, int height): Konstruktor tworzący obiekt typu Sprite, w pozycji x i y (lewy górny róg), który przyjmuje swój obraz ze zmiennej bitmap, obiekt zostanie przeskalowany do podanej szerokości i wysokości.

### **Metody**:
 - void draw([Canvas](https://developer.android.com/reference/android/graphics/Canvas) canvas): metoda odpowiedzialna za narysowanie obrazu na ekranie