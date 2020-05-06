# **Opis obiektu typu TextButton**
Jest to klasa, której zadaniem jest obsługa muzyki odtwarzanej w tle. Jest w niej przechowywana informacja o tym czy następuje zmiana i jaka jest kolejność muzyk, jak i która powinna być obecnie wyświetlana

## **Dodawanie nowych muzyk**
Aby dodać nową muzykę, należy w konstruktorze tego obiektu dodać nowy element do listy muzyk (wcześniej deklarując obiekt typu [MediaPlayer](https://developer.android.com/reference/android/media/MediaPlayer)) kolejność w kodzie będzie odpowiadać numerowi sceny licząc od 0 

### **Pola**:
 - [MediaPlayer](https://developer.android.com/reference/android/media/MediaPlayer) player: obiekt do przechowywania informacji o aktualnie odtwarzanej muzyce i służący do jej obsługi
 - private ArrayList<[MediaPlayer](https://developer.android.com/reference/android/media/MediaPlayer)> musicList = new ArrayList<>(): lista muzyk, które mają grać w tle
 - public static boolean CHANGE: utrzymuje informację czy muzyka ma się zmienić po naciśnięciu przycisku
 - public static int ACTIVE_MUSIC: przechowuje inforamcję, która muzyka jest obecnie odtwarzana

### **Konstruktory**:
 - MusicManager([Context](https://developer.android.com/reference/android/content/Context) context): który przyjmuje obiekt typu [Context](https://developer.android.com/reference/android/content/Context), aby można było otworzyć plik muzyczny

### **Metody**
 - public void update(): metoda, która sprawdza czy nastąpiła zmiana