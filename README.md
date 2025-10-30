# 🔗 Pipex - Reproduction du pipe Unix

<img width="198" height="168" alt="image" src="https://github.com/user-attachments/assets/4bf58371-9ea9-478c-b527-1f7c5c6406ff" />


Le projet Pipex consiste à reproduire le comportement du symbole | sous Unix, permettant de relier plusieurs commandes entre elles via des redirections d’entrées et sorties.
Il permet de comprendre le fonctionnement des processus, de la duplication de descripteurs de fichiers, et de la communication inter-processus.

---

## ✅ Fonctionnalités principales

Exécution de deux commandes enchaînées via un pipe

Gestion des fichiers d’entrée et de sortie

Utilisation des appels systèmes :
`pipe`, `fork`, `dup2`, `execve`,`waitpid`

Gestion des erreurs (fichiers inexistants, commandes invalides, permissions, etc.)

Extension possible au pipex bonus pour plusieurs pipes

---

## 🔧 Compilation Make

`make`       → compile l’exécutable pipex  
`make clean`  → supprime les fichiers objets `.o`  
`make fclean` → supprime les fichiers objets et l’exécutable  
`make re`    → recompile entièrement le projet

---

## 🧠 Ce qu’on y apprend

Apprentissage de la communication entre processus, de la redirection de flux, et de la gestion bas-niveau du système Unix.
On développe une compréhension fine des appels système, de la mémoire partagée via fichiers, et du fonctionnement interne des shells.

---

## 🏁 Objectif

Créer un programme capable de reproduire le comportement du pipe Unix afin d’exécuter plusieurs commandes en série.
L’objectif est de maîtriser les mécanismes de processus, redirections, et appels système, essentiels pour les projets systèmes et le développement de mini-shells.

---
