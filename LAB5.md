 LABORATORIUM NR 5
## Pliki źródłowe
### 1)Folder scripts
ikin.py - węzeł odczytujący dane z węzła oint_pose (interpolacja trajektorii w przestrzeni operacyjnej), rozwiazujacy zadanie kinematyki odwrotnej bez uzycia numerycznych algorytmow KDL, wynik publikuje w postaci wyznaczonych polozen stawow do robot_state_publisher

dhconverter.py - program przeliczający zadane wartości z tabeli DH na reprezentację rotacji adekwatną dla URDF(rpy,xyz); korzystający z biblioteki json, która umożliwia nam czytanie z pliku dh.json, w którym zamieszcamy paramtery naszego robota w notacji DH; program rezultat końcowy zapisuje do pliku urdf.yaml

interpolation.py - skrypt sprawdzajacy czy podane przez nas dane nie wykraczają poza ograniczony obszar; służacy interpolacji liniowej poszczególnych stawów manipulatora; wynik publikuje na temacie JointState do węzła joint_state_publisher

jcmd.py - skrypt z użyciem, którego wpisujemy zadane wartości stawów oraz czas interpolacji; służacy do wywoływania serwisu Interpol; w przypadku błędnego wpisania danych zwraca komunikat służący pomocy przy kolejnym wpisywaniu

oint.py - skrypt służacy interpolacji pewnego układu w przestrzeni operacyjnej ; wynik publikuje na temacie oint_pose, wiadomość typu PoseStamped

ocmd.py - skrypt z użyciem, którego wpisujemy zadane pozycję, orientacje oraz czas interpolacji pewnego układu w przestrzeni operacyjnej; służacy do wywoływania serwisu Oint


### 2)Folder yaml
scope.json - wpisujemy w tym pliku ograniczenia kinematyki co do zakresu ruchu stawów, format json umozliwia nam ich latwy odczyt ze wzgledu na swoja postac nazwa->wartosc

dh.json - wpisujemy w tym pliku pozadane wartosci w notacji DH, format json umozliwia nam ich latwy odczyt ze wzgledu na swoja postac nazwa->wartosc

urdf.yaml - plik o rozszerzeniu yaml, do ktorego zapisalismy paramtery poszczegolnych czlonow i stawow w formacie dogodnym dla urdf; ten wplik wczytujemy w naszych plikach urdf jako xacro i korzystamy z jego wartosci tak jak przy innych makrach

### 3)Folder urdf

moving.urdf- utworzony przez nas plik urdf,zawierajacy model manipulatora ruchomego z mozliwoscia manewrowania stawami. Pierwsze dwa stawy sa typu relovute, obracające się w pewnym zakresie, a trzecie prismatic: poruszające się wzdłuż jednej osi.

### 4)Folder launch
inv_kin.launch- wczytuje model naszego robota w postaci pliku urdf,inicuje joint_state_publishera oraz robot_state_publishera,inicjuje rviz z odpowiednimi parametrami,inicjuje wezly ikin oraz oint
### 5)Folder rviz
1.rviz- plik konfiguracyjny rviz dla inv_kin.launch

### 6)Folder srv
Interpol.srv - plik.srv deklarujący rodzaj danych wysyłanych do serwara i tych, które odbierzemy;
w naszym przypadku wysyłamy zadane położenia stawów, czas interpolacji oraz rodzaj interpolacji, otrzymujemy status interpolacji oraz wiadomość potwierdzającą jego przebieg

Oint.srv - plik.srv deklarujący wiadomości request oraz response serwisu Oint; w naszym przypadku wysyłamy zadane położenia, orientacje oraz czas interpolacji, otrzymujemy status interpolacji oraz wiadomość potwierdzającą jego przebieg


## Jak wpisać zadane wartości i przeliczyć je za pomocą dhconverter.py
1) source /opt/ros/melodic/setup.bash 
   source devel/setup.bash
2) cd src/solawa_rudnicki/anro5/yaml 
3) Wpisujemy odpowiednie wartosci DH do pliku dh.json
4) rosrun anro2 dhconverter.py
## Jak wczytac model robota i uruchomic wezly ikin,oint oraz ocmd
1) source /opt/ros/melodic/setup.bash 
   source devel/setup.bash
2) cd src/solawa_rudnicki/anro5/launch
3) roslaunch inv_kin.launch
4) W nowym terminalu
5) cd src/solawa_rudnicki/anro5/scripts
6) rosrun anro5 ocmd.py x y z alpha beta gamma t, **przyklad** rosrun anro5 ocmd.py 0.1 0.1 0 0 0 0 15 
**Aby poruszał się po prostokątnej trajektorii:** 
rosrun anro5 ocmd.py a b t, przykład: rosrun anro5 ocmd.py 0.1 0.25 3
**Aby poruszał się po eliptycznej trajektorii:**
rosrun anro5 ocmd.py ox oy, przykład: rosrun anro5 ocmd.py 0.1 0.25

## Mechanizmy komunikacji
### Schemat z ikin i ocmd
![](https://i.postimg.cc/wMjYLyrF/mechanizm.png)

### Osiaganie pozycji zadanej
![](https://i.postimg.cc/ZYpthcS8/pos2.png)
![](https://i.postimg.cc/pdQwNV8D/pos.png)
### Ruch po prostokacie
![](https://i.postimg.cc/gjJ1n9wT/rect.png)
### Ruch po elipsie
![](https://i.postimg.cc/fLMGQSMZ/elispe.png)


