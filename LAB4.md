 LABORATORIUM NR 4
## Pliki źródłowe
### 1)Folder scripts
dhconverter.py - program przeliczający zadane wartości z tabeli DH na reprezentację rotacji adekwatną dla URDF(rpy,xyz); korzystający z biblioteki json, która umożliwia nam czytanie z pliku dh.json, w którym zamieszcamy paramtery naszego robota w notacji DH; program rezultat końcowy zapisuje do pliku urdf.yaml

interpolation.py - 

jcmd.py - 

oint.py-

ocmd.py-


### 2)Folder yaml
scope.json - wpisujemy w tym pliku ograniczenia kinematyki co do zakresu ruchu stawów, format json umozliwia nam ich latwy odczyt ze wzgledu na swoja postac nazwa->wartosc

dh.json - wpisujemy w tym pliku pozadane wartosci w notacji DH, format json umozliwia nam ich latwy odczyt ze wzgledu na swoja postac nazwa->wartosc

urdf.yaml - plik o rozszerzeniu yaml, do ktorego zapisalismy paramtery poszczegolnych czlonow i stawow w formacie dogodnym dla urdf; ten wplik wczytujemy w naszych plikach urdf jako xacro i korzystamy z jego wartosci tak jak przy innych makrach

### 3)Folder urdf

moving.urdf- utworzony przez nas plik urdf,zawierajacy model manipulatora ruchomego z mozliwoscia manewrowania stawami. Pierwsze dwa stawy sa typu relovute, obracające się w pewnym zakresie, a trzecie prismatic: poruszające się wzdłuż jednej osi.

### 4)Folder launch
moving.launch-

### 5)Folder rviz
oint.rviz- plik konfiguracyjny rviz dla moving.launch

### 6)Folder srv
Interpol.srv-

Oint.srv-

## Jak wpisać zadane wartości i przeliczyć je za pomocą dhconverter.py
1) source /opt/ros/melodic/setup.bash 
   source devel/setup.bash
2) cd src/solawa_rudnicki/anro3/yaml 
3) Wpisujemy odpowiednie wartosci DH do pliku dh.json
4) rosrun anro2 dhconverter.py

## Zmiana wartości ograniczenia kinematyki co do zakresu ruchu stawów
1) Wpisujemy odpowiednie wartosci do pliku scope.json

## Jak uruchomic ( tylko NONKDL )
1) source /opt/ros/melodic/setup.bash 
   source devel/setup.bash
2) cd src/solawa_rudnicki/anro3/launch

## Mechanizmy komunikacji
### Grafy przedstawiajace komunikacje miedzy poszczegolnymi wezlami 
### Schemat komunikacji węzeł interpol->joint_state->robot_state->rviz
![](https://i.postimg.cc/gkP6xkGs/intgraph.png)
### Schemat komunikacji węzeł oint->rviz
![](https://i.postimg.cc/NGXHGrvL/ointgraph.png)
### Wizualizacja interpolacji liniowej manipulatora
![](https://i.postimg.cc/nzy9YnBH/test1terminal.png)
![](https://i.postimg.cc/5y8YsDS8/test1rviz.png)
![](https://i.postimg.cc/rFCRxXmk/test1plot.png)
### Wizualizacja interpolacji liniowej układu kartezjańskiego

