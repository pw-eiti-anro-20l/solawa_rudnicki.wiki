 LABORATORIUM NR 4
## Pliki źródłowe
### 1)Folder scripts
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
moving.launch- plik launch wczytujący model ruchomy naszego robota z pliku moving.urdf,
uruchamia joint_state_publisher razem z GUI oraz robot_state_publisher, uruchamia Rviz z odpowiednim argumentami
### 5)Folder rviz
oint.rviz- plik konfiguracyjny rviz dla moving.launch

### 6)Folder srv
Interpol.srv - plik.srv deklarujący rodzaj danych wysyłanych do serwara i tych, które odbierzemy;
w naszym przypadku wysyłamy zadane położenia stawów, czas interpolacji oraz rodzaj interpolacji, otrzymujemy status interpolacji oraz wiadomość potwierdzającą jego przebieg

Oint.srv - plik.srv deklarujący wiadomości request oraz response serwisu Oint; w naszym przypadku wysyłamy zadane położenia, orientacje oraz czas interpolacji, otrzymujemy status interpolacji oraz wiadomość potwierdzającą jego przebieg


## Jak wpisać zadane wartości i przeliczyć je za pomocą dhconverter.py
1) source /opt/ros/melodic/setup.bash 
   source devel/setup.bash
2) cd src/solawa_rudnicki/anro3/yaml 
3) Wpisujemy odpowiednie wartosci DH do pliku dh.json
4) rosrun anro2 dhconverter.py

## Zmiana wartości ograniczenia kinematyki co do zakresu ruchu stawów
1) Wpisujemy odpowiednie wartosci do pliku scope.json

## Jak wczytać model
1) source /opt/ros/melodic/setup.bash 
   source devel/setup.bash
2) cd src/solawa_rudnicki/anro4/launch
3) roslaunch moving.launch
## Jak uruchomić węzeł interpol
1) W nowym drugim  terminalu 
2) cd src/solawa_rudnicki/anro4/scripts
3) rosrun anro4 jcmd.py 'j1' 'j2' 'j3' 't' 'type' np . rosrun anro4 jcmd.py 1.5 1.5 0.08 10 spline
4) W nowym trzecim terminalu
5) cd src/solawa_rudnicki/anro4/scripts
6) rosrun anro4 interpolation.py
## Jak uruchomić węzeł oint
1) W nowym drugim  terminalu 
2) cd src/solawa_rudnicki/anro4/scripts
3) rosrun anro4 ocm.py 'x' 'y' 'z' 'alpha' 'beta' 'gamma' 't' np . rosrun anro4 ocmd.py 1 2 3 4 5 6 20
4) W nowym trzecim terminalu
5) cd src/solawa_rudnicki/anro4/scripts
6) rosrun anro4 oint.py
## Mechanizmy komunikacji
### Grafy przedstawiajace komunikacje miedzy poszczegolnymi wezlami 
### Schemat komunikacji węzeł interpol->joint_state->robot_state->rviz
![](https://i.postimg.cc/gkP6xkGs/intgraph.png)
### Schemat komunikacji węzeł oint->rviz
![](https://i.postimg.cc/NGXHGrvL/ointgraph.png)
### Wizualizacja interpolacji liniowej manipulatora
### Przy wywołaniu rosrun anro4 jcmd.py 1.5 1.5 0.06 linear 15
![](https://i.postimg.cc/5y8YsDS8/test1rviz.png)
![](https://i.postimg.cc/rFCRxXmk/test1plot.png)
### Wizualizacja interpolacji liniowej układu kartezjańskiego

