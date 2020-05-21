### Alexnet

Все обучалось на всем source и всем target, на графике нарисована валидация по 0.5 таргета. На графиках усреднение по 3 запускам обучения.

Максимум, который удалось выжать из описанной в статье архитектуры на задаче A->W:
![alexnet_dann_a_w-2](https://user-images.githubusercontent.com/8926674/81848469-d702bf00-955d-11ea-8f9a-9abf7eb16095.png)

Сравнение архитектур с дропаутом в классификаторе домена и без него:
![alexnet_dann_a_w_dropout-3](https://user-images.githubusercontent.com/8926674/81848523-e71a9e80-955d-11ea-93f3-cfa4028a2fe9.png)

Сравнение архитектур с размерностью в bottleneck-слое 256 (из статьи) и 2048:

![alexnet_dann_a_w_2048_vs_256](https://user-images.githubusercontent.com/8926674/81848542-f13c9d00-955d-11ea-8d4b-45b525fd8ad1.png)

Сравнение различных вариантов нормализации изображений на входе сети:

![alexnet_dann_different_preprocessing](https://user-images.githubusercontent.com/8926674/82514433-6be95780-9b1e-11ea-93ee-82523e03f9e2.png)

Итоги на A->W, D->W, W->D:

(Среднее значение итоговой метрики в конце 200 эпохи)

#### A->W

Результаты  |DANN  | Source-Only |Target-Only |
--- | --- | --- |  --- |
Наш эксперимент |0.605 | 0.4748 | 0.9875
Статья |0.73 | 0.642 | -

#### D->W

Результаты  |DANN  | Source-Only |Target-Only |
--- | --- | --- |  --- |
Наш эксперимент |0.9231 | 0.9214 | 0.9875
Статья |0.964 | 0.961 | -

#### W->D

Результаты  |DANN  | Source-Only |Target-Only |
--- | --- | --- |  --- |
Наш эксперимент |0.9625 | 0.9652 | 0.9934
Статья |0.992 | 0.978 | -

### Resnet-50

Если использовать Resnet-50 (заморожено 129 блоков) с  bottleneck слоем размера 2048 в основном классификаторе и дропаутом в классификаторе домена на задаче A->W:

![resnet_dann](https://user-images.githubusercontent.com/8926674/82579363-5a439680-9b96-11ea-8dd4-f90f69f01356.png)

Финальный скор по 3 усреднениям:
DANN  | Source-Only | Target-Only |
--- | --- | --- |
0.8307 | 0.712 | 0.987

Сравнение описанной выше архитектуры с финальной архитектурой resnet_rich:
![resnet_dann_different_architectures](https://user-images.githubusercontent.com/8926674/82579456-819a6380-9b96-11ea-9253-be21043d7d36.png)