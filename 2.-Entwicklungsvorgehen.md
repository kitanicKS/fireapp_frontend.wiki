# Agile Entwicklungsvorgehen
* Aufgaben / Tasks
  * Sammlung von Aufgaben im [FireApp Projekt](https://github.com/users/kitanicKS/projects/2) in einem Backlog
  * Aufgaben werden in ihrem Aufwand bewertet und Entwicklern zugewiesen
  * Aufgaben werden einem Sprint zugewiesen.
  * Aufgaben werden erst angegangen, wenn der Sprint beginnt, welchem sie zugeordnet wurden

* Entwicklungstakt / Sprints
  * Festlegung von Entwicklungszielen (Aufgaben) im 2 Wochen-Takt. (Sprints) 
  * Alle 2 Wochen wird ein neuer Sprint gestartet und ein alter Sprint abgeschlossen.
  * Zum Start eines Sprints steht fest welche Aufgaben zugeordnet sind und angegangen werden sollen.
  * Es ist das Ziel nach jedem Sprint eine funktionsfähige SW die theoretisch deployed werden könnte zu erhalten.

* Entwickler
  * Ein Entwickler hat ein bestimmtes Volumen (Aufwand) pro Sprint, welches er zur Entwicklung zu Verfügung hat
  * Die für einen geplanten Sprint Aufgaben, die einem Sprint zugewiesen wurden, dürfen dessen Sprint-Volumen nicht überschreiten.

# Branching Strategie

## Overview

![Unbenanntes Diagramm-deploy-strat_frontend drawio](https://github.com/user-attachments/assets/a959d80f-535b-4f76-94e2-81765fbb59ea)

## Branch Explanation and Rules

* **"main"**
  * production code
  * not to be deleted
* **"develop"**
  * production ready code to be tested and released
  * feature branches are based on it
  * not to be deleted
* **"feature"**
  * naming convention for branch and pull requests: "_feature__..." -> snake case
  * to be deleted when merged
* **"release"**
  * naming convention for branch and pull requests: "_release__..." -> snake case
  * to be deleted when merged
* **"hotfix"**
  * naming convention for branch and pull requests: "_hotfix__..." -> snake case
  * to be deleted when merged

