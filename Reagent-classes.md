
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
