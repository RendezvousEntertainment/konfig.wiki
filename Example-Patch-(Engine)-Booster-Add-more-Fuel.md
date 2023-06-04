This patch is an example on how to add more fuel to a booster part. Specifically `booster_1v_solid_hammer`
[Download](https://raw.githubusercontent.com/Bit-Studios/konfig/Examples/BoosterExtraFuel.konfig)
```csharp
[Target(booster_1v_solid_hammer)]
[Module(Module_Engine)]
[Data(Data_Engine)]
partData.resourceContainers[0].capacityUnits *= 5;
partData.resourceContainers[0].initialUnits *= 5;
```

1. Set the Target to **booster_1v_solid_hammer** <br>`[Target(booster_1v_solid_hammer)]`
2. Set the Module to **Module_Engine**<br>`[Module(Module_Engine)]`
3. Set the Data to **Data_Engine**<br>`[Data(Data_Engine)]`
4. Using the PartData argument we can target the parts resource container using the following<br>
`partData.resourceContainers` <br> we can then select the first resource in the container by adding `[0]`
5. We can now increase both the initial resource and the capacity by 5 times by doing the following<br>
```csharp
partData.resourceContainers[0].capacityUnits *= 5;
partData.resourceContainers[0].initialUnits *= 5;
```
Dont forget the Semicolon's on the ends `;`

Save the file in a folder inside of the plugins folder. `filename`.`konfig`