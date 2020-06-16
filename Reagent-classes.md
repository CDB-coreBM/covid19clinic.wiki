We can define a new liquid class and use their properties throughout the code. The definition of the basic class is:

```python
class Reagent:
    def __init__(self, name, flow_rate_aspirate, flow_rate_dispense, rinse,
                 reagent_reservoir_volume, delay, num_wells, h_cono, v_fondo,
                  tip_recycling = 'none'):
        self.name = name
        self.flow_rate_aspirate = flow_rate_aspirate
        self.flow_rate_dispense = flow_rate_dispense
        self.rinse = bool(rinse)
        self.reagent_reservoir_volume = reagent_reservoir_volume
        self.delay = delay
        self.num_wells = num_wells
        self.col = 0
        self.vol_well = 0
        self.h_cono = h_cono
        self.v_cono = v_fondo
        self.unused=[]
        self.tip_recycling = tip_recycling
        self.vol_well_original = reagent_reservoir_volume / num_wells
```

* name (str): Name of the object, usually a liquid type
* flow_rate_aspirate (float): Value that indicates the flow rate of aspiration, relative to the default one (1). A value of 2 means it will double the flow rate of aspiration, 0.5 will halve it.
* flow_rate_dispense (float): Value that indicates the flow rate of dispensation, relative to the default one (1).
* rinse (bool): boolean 
* reagent_reservoir_volume: total volume that we have for a reagent, including all sources (num_wells).
* delay(float): If this value is greater than 0, the pipette will wait that amount of seconds after dispensation. This is useful for alcohol-based substances.
* num_wells (int): Number of locations for a reagent. i.e. a liquid with two screwcaps will have 2. A deepwell with 96 locations will have 96.
* col (int): Current origin column or well of the reagent. It will increase if the first one is depleted if we use the calc_height function.
* vol_well: Remaining volume of a the current well or location. 
* h_cono: height of the bottom of a container. Useful when it has a different shape than the rest. i.e. a screwcap that ends in a cone. 
* v_cono: Total volume that fits in a container with a different shape at the bottom. i.e. a cone based screwcap usually contains 50ul.
* unused (list): A list that can store the unused volumes in every container used. 
* tip_recycling(list): A list that can store the slot location of the tipracks when reusing tips.
* vol_well_original: Original volume of a well. It will be automatically calculated dividing total volume by number of wells (reagent_reservoir_volume / num_wells).

Example:
```
Isopropanol = Reagent(name = 'Isopropanol',
                flow_rate_aspirate = 0.5,
                flow_rate_dispense = 1,
                rinse = True,
                reagent_reservoir_volume = 5000,
                delay = 2,
                num_wells = 2, #num_Wells max is 2
                h_cono = 1.95,
                v_fondo = 1.95*7*71/2, #Prismatic
                tip_recycling = 'A3')
```

Usage:
