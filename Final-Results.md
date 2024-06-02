## Achieved Goals

**Added features to web visualization**✨
1. Road info in car popup
2. Lanes with lane info popup
3. Search lane option
4. Map layer on/off switch
5. Car length

**Solved problems**

✅ Driving against traffic

✅ Multiplied lanes

✅ Superfluous lanes

✅ Compressed crossroads 

❎ Collisions (negative distance between vehicles)

### Documentation in GitLab
Based on observations made in this project following recommendations have been added to `READEME.md` file in HiPUTS repository.

To ensure realistic on-map visualization make following changes to `model_settings.json` file.
- Remove lines:
``` json
{
    "correctorName": "deadEndsCorrector",
    "strategyName": "addReversesOnDeadEndsFixer"
},
```

- Replace 
``` json
{
    "correctorName": "mapConnectivityCorrector",
    "strategyName": "indirectBridgesConnectFixer"
},
```
with
```json
{
    "correctorName": "mapConnectivityCorrector",
    "strategyName": "byWCCLargestConnectFixer"
},
```
- Set `"crossroadMinDistance"` to `0.0`.

It is possible to customize **car displayed form** and **lane display** in the visualization by adjusting parameters in `aplication.yml` file.
```yaml
drawLanesInWebVisualization: true #set to true if you want to see lanes drawn on the roads in web visualization
carLengthInWebVisualization: true  #set to false displays car as a point, set to true displays car full length
carWebIconType: "square" #possible options: square, round
```


### [Pull Request](https://gitlab.ii.agh.edu.pl/g/ncn-scat/HiPUTS/-/merge_requests/165)

