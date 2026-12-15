---
publish: true
title: This is a title
created: 03.08.2025 - 18:12
modified: 03.08.2025 - 18:12
---


# Publishing

## SVG Embeded

![[Hypnose/attachements/Hypnose index.excalidraw.svg]]  


## HTML Embeded

<p>toto</p>

<object id="B" type="image/svg+xml" data="attachements/index 2025-09-30 20.42.16.excalidraw.svg" width="320" height="240">
  <param name="src" value="attachements/index 2025-09-30 20.42.16.excalidraw.svg">
</object>



## Dataviewjs to embed svg


HypnoseApplicationsPhotoSystems




## PLantUML test

[[Croyances limitantes]]

```plantuml-svg
skinparam svgDimensionStyle false

!theme spacelab
left to right direction

@startuml


state "[[git]] Cadrage de la scéance - 15' à30'" as CS {
  state "[[[Network Manager]]] Préparation" as PREP
  state "[[Network Manager]] Le cadre" as CAD
  state "Détermination d'objectif" as DO
  DO : 1 - Etat présent
  DO : 2 - Etat désiré
  DO : 3 - Changements
  DO : 4 - Objectif de la scéance
  
  PREP --> CAD
  CAD --> DO
    
}


state "Induction 15' à 20'" as IND {
  state "Discours Pré-Hypnotique" as DPH
}

state "Travail 10' à 20'" as WORK {
  
}

CS --> IND
IND --> WORK 

@enduml

```

## Mermaid test

```mermaid
graph LR
subgraph CAD[Cadrage de la séance -15' à 20']
PREP((Préparation))
DO["`this is **bold**

toto`"]

PREP-->Cadre
Cadre-->Objectif
end

subgraph IND[Induction 15' à 20']
end

subgraph WORK[Travail 10' à 20']
end

CAD-->IND
IND-->WORK
A["Network Manager"]
class A internal-link;
class NM internal-link

```

## Excalidraw

### Applyed 




