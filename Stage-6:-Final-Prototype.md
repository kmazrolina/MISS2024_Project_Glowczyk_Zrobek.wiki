## Car length in visualization
Car length display have been added to web visualization. As the longer car icons with smaller zoom might look like they are colliding with each other, the car length display can be turned off or on in `application.yml`

```yaml
carLengthInWebVisualization: true  #set to false displays car as a point, set to true displays car full length
carWebIconType: "square" #possible options: square, round
```
<img src="https://github.com/kmazrolina/MISS2024_Project_Glowczyk_Zrobek/assets/121491288/cdb3dd8d-6b9c-4db1-9467-6e2a17119da9" alt="Zrzut ekranu 2024-06-2 o 19 47 03" width="500">


## Complex crossroads corrector
In order to solve the problems caused by Complex Crossroads Corrector, we recommend a simple change in `model_settings.json` by serring `"crossroadMinDistance"` parameter to `0.0`. The impact of this parameter can be observed in the following images.

### `"crossroadMinDistance": 10.0`

![Zrzut ekranu 2024-06-2 o 15 43 55](https://github.com/kmazrolina/MISS2024_Project_Glowczyk_Zrobek/assets/121491288/002344ae-6072-46a9-b283-b6442393b9bf)

### `"crossroadMinDistance": 0.0`

![Zrzut ekranu 2024-06-2 o 15 46 39](https://github.com/kmazrolina/MISS2024_Project_Glowczyk_Zrobek/assets/121491288/3e860186-525d-450d-85d2-27e08296675c)


(Incorrect placement of traffic lights can be observed)

## Unresolved - collisions (negative distance)
![Zrzut ekranu 2024-06-2 o 17 11 07](https://github.com/kmazrolina/MISS2024_Project_Glowczyk_Zrobek/assets/121491288/340505a5-bfc2-4364-82f7-dbd332c266da)

![Zrzut ekranu 2024-06-2 o 17 11 16](https://github.com/kmazrolina/MISS2024_Project_Glowczyk_Zrobek/assets/121491288/20657399-091f-48ee-87ce-935fc4a18b12)

## Tests
Adjustments in turning off DeadEndsCorrector Strategy were made to ensure positive execution of tests. All *not ignored* previously included test cases have passed. 

### Tests results
![Zrzut ekranu 2024-06-2 o 20 26 41](https://github.com/kmazrolina/MISS2024_Project_Glowczyk_Zrobek/assets/121491288/5838e146-8621-4bfd-96ad-abaa53eef10a)

Full test results report available [here](https://github.com/kmazrolina/MISS2024_Project_Glowczyk_Zrobek/blob/main/Test%20Results%20-%20Tests_in_'HiPUTS_test'.html) or in [GitLab pipline](https://gitlab.ii.agh.edu.pl/g/ncn-scat/HiPUTS/-/jobs/150369).

