###  Engineering design;

### INPUT;
Input are of three forms:
ENERGY;
MATERIAL;
DATA;

|SL.NO|INPUTS|
|---|---|
|1|sensors|
|2|Bottle|
|3|Bottle cap|
|4  | servo |
| 5 |  motors     |
| 6|  relay module    |
|7|rotating blades|
|8|other electrical components|


# Engineering design
it is a process where the designer plans to construct a requied model.Some of the techniques used to plan are blackbox,functional decomposition,functional tree,interaction between user and the machine,glass box,morphological chart and many more.

 Let's what these terms mean.
## Blackbox
It is a hypothetical box which shows the input data,matrials and energy into the box(machine) and the output is displayed.
the output comprises of data and material in a different form.

![](https://github.com/C-Division-2019-2020-Odd/Repo-03/blob/master/BLACK%20BOX.png)


## User machine interaction
It is the interaction between the user and the machine.

|USER ACTIONS|MACHINE ACTIONS|
|---|---|
|1.User places uncapped bottles in rotating blades|2.The machine stores the bottles|
|3.Bottle caps are also placed by the user in an inclined plane|4.The machine stores the bottle caps|
|5.User starts the machine by supplying electrical energy through power|6..The machine senses the bottle placed|
|***|7.The valve which holds the bottle caps ,releases one by one |
|***|8.Caps are properly placed on the bottle by the machine|
|***|9.The chucks rotate the bottle caps,placed on the bottles|
|***|10.The machine indicates the end of the process through a buzzer|

![](https://www.researchgate.net/profile/Tolga_Kurtoglu/publication/37256593/figure/fig20/AS:669436159746063@1536617426706/Sample-sketches-created-by-the-participants-for-the-bottle-capping-design.jpg)


## Morphological chart
|COMPONENTS|Dia1|Dia2|Dia3|
|---|---|---|---|
|bottle chucks|![](http://www.labellerchange.parts/img/bottle-capping-chucks.jpg)|
|bottle plates|![](http://www.labellerchange.parts/img/bottle-pads-bottle-plates.jpg)|
|conveyer belts|![](https://4.imimg.com/data4/KU/LY/MY-1050649/wavy-top-belt-250x250.jpg)|![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRsIo-fuxZLOCGlgYiQkR0xQmtzzzWDpqA8YfSx4CLsfUx9nqwr)|
|Autonics|![](https://tiimg.tistatic.com/fp/3/001/571/autonics-encoder-511.jpg)|![](https://sc01.alicdn.com/kf/HTB1PMYXKVXXXXbuXVXXq6xXFXXXw/AUTONICS-PID-temperature-controller-TK4S.jpg_350x350.jpg)|![](https://sc02.alicdn.com/kf/HTB1PYjgt2iSBuNkSnhJq6zDcpXaF/autonics-proximity-sensor-temperature-controller.jpg_350x350.jpg)|
|Rotating cylinder|![](https://3.imimg.com/data3/AL/XB/MY-17069877/rotating-cylinder-250x250.jpg)|![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTREq6Bvyqhz4-pQDTrMmKpAhJq1bmXWvk1DlWMRDvJ-mYLsD2m)|![](https://5.imimg.com/data5/FM/PX/MY-1104900/rotating-cylinder-250x250.jpg)|


0# functional decomposition
in this method, the functions of the machine is noted i.e,decomposed
for example:

## glass box 
It is a box similar to blackbox,but the difference being that glass box shows the function that is performed in the machine which is masked in blackbox.
![](https://github.com/C-Division-2019-2020-Odd/Repo-03/blob/master/GLASS%20BOX.png)







### OUTPUTS
|SL.NO| OUTPUT|
|---|----|
|1|Caped bottle|
|2|sense the   end process|
|  |   |
|   |    |

### FUNCTIONS
|SL.NO| FUNCTION|
|---|----|
|1|It stores the cap|
|2|it rotates the bottle in rotator|
|3|it caps the bottle mouth|
|4|the machine tighten the cap|
