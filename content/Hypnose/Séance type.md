---
publish: true
created: 2025.09.19 18:02
modified: 2025.09.30 18:14
tags:
  - hypnose
---


# Séance type

```plantuml-svg
skinparam svgDimensionStyle false


!theme spacelab
'left to right direction

@startuml


state "Cadrage de la séance - 15' à30'" as CS {
    
  state "[[Cadrage|Le cadre]]" as CAD
  CAD : Façon de travailler
  CAD : Façon d’aborder le changement
  CAD : Déroulement de la séance d’hypnose
  
  state "[[Détermination objectif|Détermination d'objectif]]" as DO
  DO : 1 - Etat présent
  DO : 2 - Etat désiré
  DO : 3 - Changements
  DO : 4 - Objectif de la scéance
  
  CAD -down-> DO
    
}


state "[[Inductions]] 15' à 20'" as IND {
  state "[[Discours pré-hypnothique]]" as DPH
}

state "[[Protocoles|Travail]] 10' à 20'" as WORK {
  
}

CS -right-> IND
IND -right-> WORK 

@enduml

```

- [[Cadrage]]
- [[Détermination objectif|Détermination d'objectif (DO)]]
- [[Inductions]]
- [[Protocoles]]

- [[Mémos]]


