## DANN: Dropout usage in heads with AlexNet backbone

Experiments setting:
* MODEL_BACKBONE = "alexnet", BATCH_SIZE = 32, N_EPOCHS = 200, STEPS_PER_EPOCH = 20, NEED_ADAPTATION_BLOCK = True, DATASET = "office-31", SOURCE_DOMAIN = "amazon", TARGET_DOMAIN = "webcam"



| EXP name                             | DOMAIN_HEAD  | domain dropout | class dropout | Source best acc  | Target best acc | Source final acc  | Target final acc |
| :--- | :---: |  :---: | :---: |  :---: | :---: | :---: | :---: |
| **Alexnet_vanilla**                  | vanilla-dann | false          | false         |     1.0          |0.59375        |0.9989         | 0.48698       |
| **Alexnet_domain_dropout**           | dropout_dann | true           | false         |     1.0         |0.61719| 1.0           |       0.58203       |
| **Alexnet_domain_and_class_dropout** | dropout_dann | true           | true          |       1.0        |0.62370 |  1.0.                |    0.59375    |

![Alexnet_dropout](https://user-images.githubusercontent.com/17096401/81830618-f80ae600-9544-11ea-9b9a-80e5e54c8fbd.png)


