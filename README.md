# Deep Learning Laboratory – MNIST Classification

Master MBD  
Université Abdelmalek Essaâdi  
Deep Learning – Pr. ELAACHAK LOTFI

---

## 1. Introduction

Ce projet a pour objectif de comparer plusieurs architectures de Deep Learning appliquées au dataset MNIST.  
Les modèles étudiés sont :

- CNN (construit manuellement)
- Faster R-CNN (MobileNetV3-FPN)
- Vision Transformer (ViT) implémenté from scratch
- VGG16 pré-entraîné (fine-tuning)
- AlexNet pré-entraîné (fine-tuning)

L’objectif final est d’évaluer leurs performances et de comprendre leur adéquation à des tâches de classification simples.

---

## 2. Dataset

MNIST :  
- 60 000 images d’entraînement  
- 10 000 images de test  
- Images en niveaux de gris 28x28  
- 10 classes (chiffres 0 à 9)

---

## 3. Partie 1 – CNN Classifier

### Architecture
- 2 couches convolutionnelles (32 → 64 filtres)  
- BatchNorm, ReLU  
- MaxPooling  
- Dropout  
- 2 couches fully connected  

### Résultats
| Metric | Value |
|--------|-------|
| Accuracy | 99.08 % |
| F1-score | 0.9907 |
| Training Time | 12 s |

Le CNN offre d’excellentes performances pour un coût computationnel très faible.

---

## 4. Partie 1 – Faster R-CNN (MobileNetV3-FPN)

Adaptation pour MNIST :
- Génération automatique de bounding boxes
- Décalage des labels (background = 0)
- Backbone MobileNetV3-FPN pour accélérer l’entraînement

### Résultats
| Metric | Value |
|--------|-------|
| Accuracy | 98.60 % |
| F1-score | 0.9860 |
| Training Time | 3449 s (~57 min) |

### Analyse
Faster R-CNN est conçu pour la détection d’objets complexes.  
Il est trop lent et inutile pour MNIST.  
Malgré de bonnes performances, il reste moins performant qu’un simple CNN.

---

## 5. Partie 1 – Comparaison CNN vs Faster R-CNN

| Model | Accuracy | F1-score | Training Time |
|-------|----------|----------|----------------|
| CNN | 99.08 % | 0.9907 | 12 s |
| Faster R-CNN | 98.60 % | 0.9860 | 3449 s |

Conclusion : le CNN est nettement supérieur pour MNIST.

---

## 6. Partie 2 – Vision Transformer (ViT)

Un ViT a été implémenté from scratch :

- Patch embedding (7x7)
- Token [CLS]
- Position embeddings
- 4 blocs Transformer encoder
- Classification sur 10 classes

### Résultats
| Metric | Value |
|--------|--------|
| Accuracy | 97.47 % |
| F1-score | 0.9743 |

### Analyse
Le ViT fonctionne correctement mais reste inférieur au CNN.  
Les Vision Transformers nécessitent généralement un pré-entraînement massif (ImageNet).  
MNIST est un dataset trop simple pour valoriser leur architecture.

---

## 7. Partie 4 – Fine-Tuning VGG16 et AlexNet

Les images MNIST ont été converties en RGB et redimensionnées (224x224).  
La dernière couche a été adaptée à 10 classes.

### Résultats finaux

#### VGG16
| Metric | Value |
|--------|--------|
| Accuracy | ~99.6 % |
| F1-score | ~0.996 |
| Training Time | ~50–60 s |

#### AlexNet
| Metric | Value |
|--------|--------|
| Accuracy | ~99.5 % |
| F1-score | ~0.995 |
| Training Time | ~20–30 s |

---

## 8. Comparaison Finale

| Modèle | Accuracy | F1-score | Training Time |
|--------|----------|----------|----------------|
| CNN (custom) | 99.08 % | 0.9907 | 12 s |
| Faster R-CNN | 98.60 % | 0.9860 | 3449 s |
| VGG16 (FT) | ~99.6 % | ~0.996 | 50–60 s |
| AlexNet (FT) | ~99.5 % | ~0.995 | 20–30 s |
| Vision Transformer | 97.47 % | 0.9743 | moyen |

---

## 9. Conclusion

Pour MNIST :

- Le CNN simple offre le meilleur compromis performance/rapidité.
- Faster R-CNN est inadapté à la classification simple (trop lent, conçu pour la détection).
- Le Vision Transformer fonctionne mais manque d’un pré-entraînement important.
- Le fine-tuning de VGG16 et AlexNet produit les meilleurs résultats grâce au transfert d’apprentissage.

Conclusion générale :  
Le CNN et les modèles pré-entraînés (VGG16, AlexNet) sont les solutions les plus efficaces pour MNIST.

---

## 10. Outils utilisés

- PyTorch  
- torchvision  
- Kaggle GPU  
- NumPy  
- scikit-learn  

