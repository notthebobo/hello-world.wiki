**TBD - Look at [KSPedia](https://github.com/dboi88/USI-MKS-KSPedia) Parts & Supplies Manufacturing and Resource Processing pages to see if any additional content needs to be added**

One of the key strategies of the mod is determining whether your base will be resupplied externally or provide for its own needs by manufacturing resources.

There are different parts that can convert one or more resources into other resources.  All of them require  :zap:`ElectricCharge` and :gear:`Machinery`.  The larger parts are more efficient at the conversions, but require more :zap:`ElectricCharge` and :gear:`Machinery`.  Some of the conversion chains require resources that are [[minable | Functions: Mining]] while others must be manufactured.  Most parts have converters that only  produce a single resource, but two, the Tundra Recycling Plant and Tundra Assembly Plant, can produce more than one resource at a time.

:zap:`ElectricCharge` is a special case in that it is stock resource.  MKS provides parts dedicated specifically to managing the resource chain for its [[reactors | Parts: Reactors]].

The sections below show the parts that can produce each resource.  The tables list for each converter the required :zap:`ElectricCharge`, :gear:`Machinery', input resources, and output resource required per hour, along with their efficiency, calculated as the amount of output resource divided by the sum of the input resources.

> For example, Ranger Portable Smelter converts 6.48 `Substrate` into 0.26 `Chemicals` per hour

> 0.26 / 6.48 = 4%

> As another example, the Tundra Assembly plant uses 17.82 `Organics`, 5.94 `SpecializedParts`, and 5.94 `MaterialKits`  to produce 29.7 `ColonySupplies`

> 17.82 + 5.94 + 5.94 = 29.843 resources input

> 29.7 output / 29.843 input = 99.5%

> This can be thought of as taking cardboard and tape (`MaterialKits`) to package some fruit snacks (`Organics`) and disco music on a MP3 player (`SpecializedParts`) into a nice package that makes the place seem more like home.  Not much is wasted in this case, maybe some scraps of cutout cardboard, or some wasted tape (because Jeb likes playing with it).

The resources that can be manufactured are:
* [Chemicals](#chemicals)
* [ColonySupplies](#colonysupplies)
* [ElectricCharge](#electriccharge)
* [Fertilizer](#fertilizer)
* [Machinery](#machinery)
* [Metal](#metal)
* [MaterialKits](#materialkits)
* [Organics](#organics)
* [Polymers](#polymers)
* [Silicon](#silicon)
* [SpecializedParts](#specializedparts)
* [Water](#water)

---

##Chemicals

| Part                                    | Module    | :zap:   | :gear:  | Input            | Output           | Ratio  | 
|:----------------------------------------|:----------|:-------:|:-------:|:----------------:|:----------------:|:------:|
| 'Ranger' Smelt-O-Matic Portable Smelter | Chemicals | 6,732   | 0.00167 | 6.48 `Minerals`  | 0.26 `Chemicals` | 4.0% | 
| 'Tundra' Industrial Refinery            | Chemicals | 114,192 | 0.14333 | 108 `Minerals`   | 4.39 `Chemicals` | 4.1% |
| 'Tundra' Recycling Module               | Recycling | 221,760 | 0.14333 | 144 `Recyclables`| 27.72 `Chemicals`| 19.3%<sup>[1](#footnote-1)</sup> |

---

##ColonySupplies
| Part                                    | Module    | :zap: | :gear:  | Input            | Output           | Ratio  | 
|:----------------------------------------|:----------|:-----:|:-------:|:----------------:|:----------------:|:------:|
| 'Tundra' Assembly Plant            | ColonySupplies | 59,400| 0.14333 | 17.82 `Organics` + 5.94 `SpecializedParts` + 5.94 `MaterialKits` | 29.7 `ColonySupplies` | 99.5% |
---

##ElectricCharge

---

## Fertilizer

Intended for initial, small bases as the output is low.  Units are shown per hour.

| Part                                    | Module    | :zap: | :gear:  | Input            | Output           | Ratio  | 
|:----------------------------------------|:----------|:-----:|:-------:|:----------------:|:----------------:|:------:|
| 'Ranger' Crush-O-Matic Portable Extractor | Fertilizer(G) | 6,336 | 0.00167 | 5.76 `Gypsum`   | 0.78 `Fertilizer` | 10.1% |  
| 'Ranger' Crush-O-Matic Portable Extractor | Fertilizer(M) | 6,732 | 0.00167 | 6.48 `Minerals` | 6.48 `Fertilizer` | 4.0% |  
|'Tundra' Agriculture Support Module | Fertilizer(G) | 107,712 | 0.1433 | 108 `Gypsum`   | 9.79 `Fertilizer` | 9.1% |
|'Tundra' Agriculture Support Module | Fertilizer(G) | 114,192 | 0.1433 | 108 `Minerals` | 4.39 `Fertilizer` | 4.1% |

---

##Machinery

| Part                        | Module    | :zap: | :gear:  | Input            | Output           | Ratio  | 
|:----------------------------|:----------|:-----:|:-------:|:----------------:|:----------------:|:------:|
| MKS 'Tundra' Assembly Plant | Machinery | 59,400| 0.14333 | 5.84 `SpecializedParts` + 23.76 `MaterialKits` | 29.7 `Machinery` | 99.9% |

---

##Metal

| Part                                    | Module     | :zap:  | :gear:  | Input             | Output           | Ratio  | 
|:----------------------------------------|:-----------|:------:|:-------:|:-----------------:|:----------------:|:------:|
| 'Ranger' Smelt-O-Matic Portable Smelter | 'Metals'   |   6,732| 0.00167 | 6.48 'MetallicOre'| 0.26 'Metal` | 4.0% |
| 'Tundra' Industrial Refinery            | 'Metals'   | 114,192| 0.14333 | 6.48 'MetallicOre'| 0.26 `Metal` | 4.1% |
| 'Tundra' Recycling Module               | 'Recycling'| 221,769| 0.14333 | 144 'Recyclables' | 27.72 `Metal`| 19.3%<sup>[1](#footnote-1)</sup> |

---

##MaterialKits

| Part                                   | Module     | :zap:  | :gear:  | Input             | Output           | Ratio  | 
|:---------------------------------------|:-----------|:------:|:-------:|:-----------------:|:----------------:|:------:|
| 'Tundra' Assembly Plant                |MaterialKits| 59,400 | 0.14333 | 11.88 `Metal` + 11.88 'Polymers` + 5.94 `Chemicals` | 29.7 `MaterialKits` | 99.5% |

---

##Organics

---

##Polymers
| Part | Module        | Input Resource | Output Resource | Ratio (Output / Input)  | EC    | Machinery | 
|:-----|:--------------|:---------------|:----------------|:-----------------------:|------:|----------:|
| 'Ranger' Smelt-O-Matic Portable Smelter | Polymer   | 'Substrate'    | 'Polymers'  | 0.26 / 6.48 = 4%        | 6,732 | 0.00167   |

---

##Silicon

---

##SpecializedParts

---

##Water



###Footnotes
<\<a name="footnote-1"><sup>1</sup> The output efficiency is actually 57.7% as the Recycling Module actually produces [Chemicals](#chemicals), [Metals](#metals), and [Polymers](#polymers) at the same time
