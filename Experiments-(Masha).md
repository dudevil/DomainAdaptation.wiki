### Alexnet

All the source and target domain data were used for training. In the pictures below there are training curves of DANN with different hyperparameters averaged over 3 launches of training (half of the target domain data is used for validation).

The maximal score achieved with the described architecture on the task A->W:

![alexnet_dann_a_w-2](https://user-images.githubusercontent.com/8926674/81848469-d702bf00-955d-11ea-8f9a-9abf7eb16095.png)

Comparison of the architectures with and without dropout in the domain classifier:

![alexnet_dann_a_w_dropout-3](https://user-images.githubusercontent.com/8926674/81848523-e71a9e80-955d-11ea-93f3-cfa4028a2fe9.png)

Comparison of the architectures with bottleneck size 256 (from the paper) and bottleneck size 2048:

![alexnet_dann_a_w_2048_vs_256](https://user-images.githubusercontent.com/8926674/81848542-f13c9d00-955d-11ea-8d4b-45b525fd8ad1.png)

Comparison of the different input normalizations:

![alexnet_dann_different_preprocessing](https://user-images.githubusercontent.com/8926674/82514433-6be95780-9b1e-11ea-93ee-82523e03f9e2.png)

Summary (final accuracy score averaged by 3 launches):

#### A->W

Results  |DANN  | Source-Only |Target-Only |
--- | --- | --- |  --- |
Ours |0.605 | 0.4748 | 0.9875
Paper |0.73 | 0.642 | -

#### D->W

Results  |DANN  | Source-Only |Target-Only |
--- | --- | --- |  --- |
Ours |0.9231 | 0.9214 | 0.9875
Paper |0.964 | 0.961 | -

#### W->D

Results  |DANN  | Source-Only |Target-Only |
--- | --- | --- |  --- |
Ours |0.9625 | 0.9652 | 0.9934
Paper |0.992 | 0.978 | -

### Resnet-50

The result achieved by Resnet-50 with ```FREEZE_LEVEL=129```, ```BOTTLENECK_SIZE=2048``` and ```DOMAIN_HEAD = "dropout_dann"``` in ```dann_config.py``` on the task A->W:

![resnet_dann](https://user-images.githubusercontent.com/8926674/82579363-5a439680-9b96-11ea-8dd4-f90f69f01356.png)

Final accuracy score averaged by 3 launches:
DANN  | Source-Only | Target-Only |
--- | --- | --- |
0.8307 | 0.712 | 0.987

Comparison of the architecture described above with the final Resnet-50 architecture (resnet_rich):
![resnet_dann_different_architectures](https://user-images.githubusercontent.com/8926674/82579456-819a6380-9b96-11ea-9253-be21043d7d36.png)