# SNEK – jak je to się wydłuża i wgl
Snek student miał ciężki tydzień – sesja nie pozwoliła mu na ani chwilę odpoczynku. Pomóż napoić spragnionego sneka, aby odzyskał siłę i chęci do życia na następny semestr. 
### Jak grać?
Po włączeniu gry snek rozpoczyna pełzać. Przy użyciu strzałek poruszaj snekiem w 4 kierunkach; uwaga! Snek nie może zawrócić od razu (tzn. jeśli idzie w górę, nie może od razu pójść na dół; musi najpierw przejść w bok, aby nie wejść na swój ogon).
Zbieraj punkty, pijąc ‘złoty napój studenckich bogów’. Aby wypić napój, musisz wejść na niego głową sneka. Uwaga! Przy zbieraniu punktów, snek wydłuża swój ogon.

![](https://github.com/Varatan/Snek/blob/main/4.png)

### Koniec gry 
Gra kończy się, gdy snek uderzy głową o ścianę lub własny ogon – wtedy zaczyna swoją wędrówkę od początkowej długości.
## Algorytmy
### Ruch ogona za głową węża
![ruch](https://github.com/Varatan/Snek/blob/main/1.png)

Ciało sneka jest tablicą struktur – każdy kolejny element posiada odpowiednie koordynaty x i y, mówiące o jego położeniu. Za długość sneka odpowiada zmienna ‘snakeLen’, która zwiększa się o 1 za każdym razem, gdy snek się napije. Jeżeli snek żyje (status jest różny od 1) – przechodzimy pętlą przez każdy z segmentów sneka, od ogona do głowy i kazdy element tabeli ‘przesuwamy’ o 1 – w ten sposób na początku tabeli w snakeMain[0], zyskamy wolną komórkę. Następnie, przypisujemy jej wartości jakie posiada snakeMain[1] – czyli wartości głowy (po przesunięciu jej pozycji w tabeli o 1). Później, zerujemy ostatni element sneka – aby ilość elementów tabeli nie została zwiększona (jest to ostatni element, który po ruchu powinien zniknąć – ponieważ snek się przemieści). Następnie koordynaty głowy zwiększamy o dx i dy, aby snek wykonał ruch. Analogicznie można ten algorytm wykorzystać do przemieszczania dowolnej sekwencji obiektów z koordynatami x i y.
### Losowanie napoju (z uniknięciem kolizji ze snekiem)
![](https://github.com/Varatan/Snek/blob/main/2.png)

Początkowo genstatus ustawiony jest na 1, więc pętla while wykonuje się bez przerwy, do zmiany tej wartości. Przechodzimy pętlą for przez wszystkie elementy sneka, sprawdzając, czy żaden z nich nie koliduje z wylosowaną dla napoju pozycją – tzn. czy ich odległości na mapie są nie mniejsze niż 2. Jeśli nie, dochodzimy do ostatniego segmentu sneka(i==snekLen). Jeżeli on również nie koliduje z pozycją sneka, ustawiamy genstatus na 0, przez co wychodzimy z pętli i mamy pewność, że owoc pojawi się w odpowiednim miejscu.
Jeżeli natomiast okaże się, że owoc koliduje z którymś z segmentów sneka, koordynaty napoju zostaną wylosowane od nowa, a wartość i zostanie zmieniona na 0, aby ponownie sprawdzić od początku, czy wszystkie segmenty sneka nie kolidują z wylosowanym na nowo napojem. Ten algorytm można użyć na każdej "planszy" dwu wymiarowej do losowania położenia jakiegoś obiektu.

### Instalacja
Pobierz repo odpal .exe :). A tak całkiem na serio, aby wszystko sprawnie ruszyło należy zainstalować sobię bibliotekę Allegro.
W tym celu instalujemy najpierw MinGW (https://sourceforge.net/projects/mingw/). Następnie ze strony Allegro (https://www.allegro.cc/files/) Pobierany odpowiedni blik, którego zawartość wrzucamy bezpośrednio do folderu /bin w naszej instalacji MinGW. Jeśli chcemy odpalać Sneka przez CLiona i edytować w nim kod, należy w odpowiednim miejscu podpiąć naszą instalację MinGW

![](https://github.com/Varatan/Snek/blob/main/3.png)
