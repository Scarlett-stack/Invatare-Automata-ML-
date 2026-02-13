## LANDPATCHES FARA ALBUMENTATIONS TUNING

(vezi ca daca pui valloss la plateau trb dat min in loc de max in initi :)

### optimizator AdamW , MLP strat dublu , dropout = 0.3, 0.5 , batch size = 16, lr = 3e-4 

- nu pot scoate mulit neuroni ca am putine imagini! si batch size trb sa fie max 64 (chiar si asa e mult)

![alt text](image-4.png)


Test accuracy (MLP Imagebits): 0.423
              precision    recall  f1-score   support

           1       0.34      0.64      0.44       700
          10       0.66      0.85      0.74       700
           2       0.23      0.77      0.35       700
           3       0.31      0.16      0.21       700
           4       0.99      0.24      0.38       700
           5       0.51      0.74      0.61       700
           6       0.30      0.09      0.14       700
           7       0.22      0.00      0.01       700
           8       0.58      0.28      0.38       700
           9       0.99      0.47      0.63       700

    accuracy                           0.42      7000
   macro avg       0.51      0.42      0.39      7000
weighted avg       0.51      0.42      0.39      7000

![alt text](image-5.png)

### optimizator SGD scheduler, dropout = 0.3, 0.3 , batch size = 16

![alt text](image-2.png)

Test accuracy (MLP Imagebits): 0.448
              precision    recall  f1-score   support

           1       0.30      0.31      0.30       700
          10       0.65      0.90      0.75       700
           2       0.37      0.22      0.28       700
           3       0.51      0.06      0.11       700
           4       0.83      0.55      0.66       700
           5       0.44      0.76      0.56       700
           6       0.24      0.72      0.37       700
           7       0.50      0.06      0.11       700
           8       0.46      0.34      0.39       700
           9       0.79      0.56      0.66       700

    accuracy                           0.45      7000
   macro avg       0.51      0.45      0.42      7000
weighted avg       0.51      0.45      0.42      7000


![alt text](image-3.png)


### plateau, dropout 0.3, 0.5, batch size = 32

![alt text](image.png)

Test accuracy (MLP Imagebits): 0.546
              precision    recall  f1-score   support

           1       0.47      0.55      0.51       700
          10       0.72      0.83      0.77       700
           2       0.42      0.52      0.47       700
           3       0.29      0.26      0.27       700
           4       0.82      0.62      0.71       700
           5       0.59      0.80      0.68       700
           6       0.41      0.33      0.37       700
           7       0.54      0.36      0.43       700
           8       0.49      0.41      0.44       700
           9       0.73      0.77      0.75       700

    accuracy                           0.55      7000
   macro avg       0.55      0.55      0.54      7000
weighted avg       0.55      0.55      0.54      7000

![alt text](image-1.png)

### plateau, batch size - 16, dropout 0.4, 0.6



## HOG 

### plateau , batch size = 16. dropoit 00.4,0.6,  wight decay 1e-4

![alt text](image-6.png)

Test accuracy (MLP Imagebits): 0.567
              precision    recall  f1-score   support

           1       0.57      0.62      0.59       700
          10       0.71      0.82      0.76       700
           2       0.37      0.33      0.35       700
           3       0.60      0.58      0.59       700
           4       0.66      0.56      0.61       700
           5       0.41      0.32      0.36       700
           6       0.30      0.27      0.28       700
           7       0.53      0.79      0.63       700
           8       0.55      0.49      0.52       700
           9       0.94      0.89      0.92       700

    accuracy                           0.57      7000
   macro avg       0.56      0.57      0.56      7000
weighted avg       0.56      0.57      0.56      7000

![alt text](image-7.png)


### plateau , batch size = 16. dropoit 00.4,0.6,  wight decay 0.05

![alt text](image-8.png)

Test accuracy (MLP Imagebits): 0.525
              precision    recall  f1-score   support

           1       0.51      0.63      0.57       700
          10       0.69      0.76      0.72       700
           2       0.30      0.31      0.31       700
           3       0.57      0.58      0.57       700
           4       0.61      0.50      0.55       700
           5       0.36      0.27      0.31       700
           6       0.23      0.24      0.24       700
           7       0.53      0.64      0.58       700
           8       0.51      0.42      0.46       700
           9       0.90      0.89      0.90       700

    accuracy                           0.52      7000
   macro avg       0.52      0.52      0.52      7000
weighted avg       0.52      0.52      0.52      7000

![alt text](image-9.png)

### ### plateau , batch size = 16. dropoit 00.4,0.6,  wight decay 0..05 , start 1 128 strat 2 64 (orunde aveam 512 am pus 128, iar 256 am pus 64)

![alt text](image-10.png)

Test accuracy (MLP Imagebits): 0.514
              precision    recall  f1-score   support

           1       0.53      0.55      0.54       700
          10       0.72      0.72      0.72       700
           2       0.33      0.35      0.34       700
           3       0.61      0.50      0.55       700
           4       0.64      0.43      0.51       700
           5       0.32      0.35      0.33       700
           6       0.24      0.34      0.28       700
           7       0.60      0.54      0.57       700
           8       0.48      0.46      0.47       700
           9       0.87      0.90      0.89       700

    accuracy                           0.51      7000
   macro avg       0.53      0.51      0.52      7000
weighted avg       0.53      0.51      0.52      7000

![alt text](image-11.png)



### HOG CU ALBUMENTATIONS LANDPATCHES




## HOG FARA ALBUMENTATIONS PT IMAGEBITS 

### plateau , batch size = 16. dropoit 00.4,0.6,  wight decay 0..05 , start 1 128 strat 2 64 (orunde aveam 512 am pus 128, iar 256 am pus 64)

![alt text](image-12.png)

Test accuracy (MLP Imagebits): 0.489
              precision    recall  f1-score   support

           1       0.77      0.73      0.75       500
          10       0.68      0.79      0.73       500
           2       0.44      0.50      0.47       500
           3       0.81      0.82      0.82       500
           4       0.28      0.15      0.19       500
           5       0.24      0.31      0.27       500
           6       0.17      0.01      0.02       500
           7       0.38      0.71      0.50       500
           8       0.23      0.28      0.25       500
           9       0.74      0.59      0.66       500

    accuracy                           0.49      5000
   macro avg       0.47      0.49      0.47      5000
weighted avg       0.47      0.49      0.47      5000

![alt text](image-13.png)


### plateau , batch size = 32. dropoit 0.3,0.5,  wight decay 0..05 , start 1 512 strat 2 256

![alt text](image-14.png)

Test accuracy (MLP Imagebits): 0.564
              precision    recall  f1-score   support

           1       0.81      0.76      0.78       500
          10       0.72      0.77      0.75       500
           2       0.52      0.45      0.48       500
           3       0.85      0.81      0.83       500
           4       0.36      0.34      0.35       500
           5       0.47      0.60      0.53       500
           6       0.23      0.18      0.20       500
           7       0.53      0.52      0.52       500
           8       0.42      0.49      0.45       500
           9       0.73      0.73      0.73       500

    accuracy                           0.56      5000
   macro avg       0.56      0.56      0.56      5000
weighted avg       0.56      0.56      0.56      5000


![alt text](image-15.png)


### HOG CU ALBUMENTATIONS IMAGEBITS



## OK NE CALMAM SI GANDIM

- rulez hog cu ce am notat in caiet , epoci - 20 , pe imagebits prima data , vreau sa salvez

### Imagebits
EXPERIMENT 1: FĂRĂ augmentări
    → train
    → salvez loss/acc

![alt text](image-18.png)


Test accuracy Imagebits Set (HOG): 0.576
    precision    recall  f1-score   support

           1       0.86      0.75      0.80       500
          10       0.75      0.77      0.76       500
           2       0.63      0.40      0.49       500
           3       0.78      0.87      0.82       500
           4       0.37      0.53      0.43       500
           5       0.58      0.49      0.53       500
           6       0.29      0.19      0.23       500
           7       0.43      0.69      0.53       500
           8       0.42      0.39      0.40       500
           9       0.77      0.68      0.72       500

    accuracy                           0.58      5000
   macro avg       0.59      0.58      0.57      5000
weighted avg       0.59      0.58      0.57      5000
weighted avg       0.60      0.58      0.59      5000

![alt text](image-19.png)


EXPERIMENT 2: CU augmentări
    → train
    → salvez loss/acc

![alt text](image-20.png)

Test accuracy Imagebits Set (HOG) with Albumentations: 0.580

  precision    recall  f1-score   support

           1       0.83      0.73      0.77       500
          10       0.76      0.75      0.76       500
           2       0.52      0.58      0.55       500
           3       0.83      0.84      0.84       500
           4       0.41      0.34      0.37       500
           5       0.48      0.71      0.57       500
           6       0.36      0.02      0.03       500
           7       0.64      0.49      0.56       500
           8       0.34      0.62      0.44       500
           9       0.67      0.74      0.71       500

    accuracy                           0.58      5000
   macro avg       0.59      0.58      0.56      5000
weighted avg       0.59      0.58      0.56      5000

![alt text](image-24.png)

COMPAR:
    → același grafic

    
![alt text](image-22.png)

### Landpatches 

#### EXPERIMENT 1: INITIALIZARE RANDOM 
 
- adica folosesc acelasi model ca la Imagebits dar nu il salvez , incep cu weights puse random de  pytorch

FARA AUGMENTARI:

![alt text](image-23.png)

Test accuracy Land Patches (HOG): 0.543

                precision    recall  f1-score   support

          AnnualCrop       0.52      0.49      0.50       700
              Forest       0.77      0.84      0.81       700
HerbaceousVegetation       0.32      0.26      0.28       700
             Highway       0.57      0.55      0.56       700
          Industrial       0.58      0.50      0.54       700
             Pasture       0.38      0.34      0.36       700
       PermanentCrop       0.26      0.27      0.27       700
         Residential       0.57      0.79      0.66       700
               River       0.46      0.46      0.46       700
             SeaLake       0.94      0.93      0.93       700

            accuracy                           0.54      7000
           macro avg       0.54      0.54      0.54      7000
        weighted avg       0.54      0.54      0.54      7000

![alt text](image-25.png)


CU AUGMENTARI:

![alt text](image-26.png)

Test accuracy Land Patches (HOG) with Albumentations: 0.583

              precision    recall  f1-score   support

          AnnualCrop       0.75      0.78      0.76       500
              Forest       0.71      0.79      0.75       500
HerbaceousVegetation       0.56      0.47      0.51       500
             Highway       0.82      0.83      0.83       500
          Industrial       0.39      0.43      0.41       500
             Pasture       0.69      0.42      0.52       500
       PermanentCrop       0.20      0.02      0.04       500
         Residential       0.53      0.71      0.61       500
               River       0.37      0.68      0.48       500
             SeaLake       0.71      0.68      0.69       500

            accuracy                           0.58      5000
           macro avg       0.57      0.58      0.56      5000
        weighted avg       0.57      0.58      0.56      5000

![alt text](image-29.png)


- COMPARATIE:

![alt text](image-28.png)

#### EXPERIMENT 2: TRANSFER LEARNING

- FARA AUGMENTARI

PAS 1: -> TRAIN PE IMAGEBITS
done
PAS 2 -> SALVAT MODEL RULAT PE LANDPATCH
done
 PAS 3-> REZULTATE TRAIN LANDPATCH 

rau
o sa schimb asa in cirteriu si optimizator

weight decay initial 

![alt text](image-32.png)


 PAS 4 -> REZULTATE TEST LANDPATCH 

Test accuracy Land Patches (HOG): 0.115
                      precision    recall  f1-score   support

          AnnualCrop       0.40      0.07      0.12       700
              Forest       0.00      0.00      0.00       700
HerbaceousVegetation       0.08      0.25      0.12       700
             Highway       0.30      0.01      0.02       700
          Industrial       0.12      0.32      0.18       700
             Pasture       0.10      0.19      0.13       700
       PermanentCrop       0.18      0.06      0.09       700
         Residential       0.04      0.01      0.02       700
               River       0.17      0.19      0.18       700
             SeaLake       0.19      0.04      0.07       700

            accuracy                           0.12      7000
           macro avg       0.16      0.12      0.09      7000
        weighted avg       0.16      0.12      0.09      7000

![alt text](image-33.png) 

Am incercat si cu AdamW si nu e nici o diferenta 
-- CEVA E IN NEREGULA AICI MAI RULEAZA O DATA 

same shit efectiv nu inteleg de ce 

![alt text](image-36.png)



AHHH IAM DAT SI LUI MODELF TF OPTIMIZATOR SI SCHEDULER

![alt text](image-37.png)

Test accuracy Land Patches (HOG): 0.511




- CU AUGMENTARI

- am preantrenat imagebits pe albumentations , salvez weights , si rulez landpatches cu albumentations

train:
![alt text](image-39.png)

Test accuracy Land Patches (HOG) with Albumentations: 0.582

  precision    recall  f1-score   support

          AnnualCrop       0.82      0.75      0.78       500
              Forest       0.83      0.72      0.77       500
HerbaceousVegetation       0.54      0.55      0.55       500
             Highway       0.76      0.90      0.82       500
          Industrial       0.42      0.12      0.18       500
             Pasture       0.45      0.72      0.55       500
       PermanentCrop       0.18      0.01      0.02       500
         Residential       0.49      0.72      0.58       500
               River       0.37      0.62      0.46       500
             SeaLake       0.74      0.73      0.73       500

            accuracy                           0.58      5000
           macro avg       0.56      0.58      0.55      5000
        weighted avg       0.56      0.58      0.55      5000



![alt text](image-35.png)


![alt text](image-40.png)