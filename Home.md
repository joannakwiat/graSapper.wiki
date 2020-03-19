Welcome to the programowanka wiki!

Skład teamu:
- Kevin Bienias
- Joanna Kwiatkowska
- Iwo Wojno

Nasza gra będzie tworzona w Android Studio w języku Java. 

1. Opis ogólny

Gra, która ma służyć do nauki programowania. Celem gry będzie pokierowanie postacią w taki sposób aby rozbroić wszystkie bomby jednocześnie ich nie detonując. Sterowanie postacią będzie się odbywać przy pomocy układania listy poleceń, którą postać gracza ma wykonać, aby zrealizować swoje zadanie. Gracz będzie mieć albo ograniczoną liczbę konkretnych instrukcji w danym poziomie, albo nieograniczona ilość instrukcji danego typu ale ograniczoną ilość instrukcji do wykonania.

2. Cel programu

Celem programu ma być nauczanie programowania w przyjemnej formie. Gracz będzie rozwiązywał zagadki, polegające na rozbrajaniu bomb. Celem samym w sobie nie będzie nauczanie konkretnego języka programowania a samego konceptu programowania jak i potrzebnego sposobu myślenia (oczywiście w podstawowej formie).

3. Mechaniki gry

Celem gracza będzie poprowadzenie swojej postaci przez plansze, tak aby rozbroić wszytkie bomby, i dodatkowo nie wchodząc na pole z nierozciętym kablem od bomby.

Bomby - na planszy będzie umieszczona bomba, która gracz będzie miał za zadanie rozbroić. Aby to zrobić konieczne będzie dostanie się do bomby i wykonanie instrukcji rozbrajania. Ilość bomb będzie zależna od poziomu zaawansowania danej planszy, z czego ta liczba prawdopodobnie nie będzie większa niż 3. Bomba wybuchnie kiedy postać gracza przejdzie przez pole gdzie ta bomba się znajduje (sama bomba będzie widoczna dla gracza od samego początku), lub kiedy przejdzie przez nierozcięty kabel od tej bomby.

Kable - Do każdej bomby będzie docierać jeden lub kilka kabli, które po wejściu na nie przez postać gracza doprowadza w konsekwencji do wybuchu bomby. Aby do tego nie doszło można wykonać instrukcję przecinania. Kable mogą być przecięte tylko i wyłącznie w z góry ustalonej kolejności, co oznacza, że przecięcie złego kabla również doprowadzi do wybuchu bomby. Każda bomba będzie miała swój własny zestaw kabli, więc w przypadku x ilości bomb, będzie x możliwych kabli do przecięcia, bez ryzyka wybuchu bomby.

4. Lista dostępnych instrukcji:

-instrukcje kierunkowe - mają określać w jakim kierunku postać gracza ma przejść

-instrukcje obrotu - odpowiadają za obrót postaci gracza w lewo lub prawo

-instrukcja rozbrajania - postać ma rozbroić bombę która znajduje się tuż przed nią

-instrukcja przecinania - postać ma przeciąć kabel, który stoi przed nim
 