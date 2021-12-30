Welcome to the Histogram_Layer wiki!

学习完dive to deep learning 之后，读了若干texture classification的文章之后，
决定以此文来做一下Texture classification. 

读的代码首先是 Demo_parameters.py， 

Network_parameters **网络的参数设置有46个之多**。

现在看起来关键的参数有： 
`histogram_type=‘RBF’，` 

`numBins = 4,` 

`scale = 5 `(取histgoram的位置处于resnet的第五层)

`num_epochs = 30`

不太明白的参数，需要结合代码来分析
`#Reduce dimensionality based on number of output feature maps from GAP layer`

`#Used to compute number of features from histogram layer`

`out_channels = {"resnet50": 2048, "resnet18": 512}`

`#Output feature map size after histogram layer`

`feat_map_size = 4`

`#Pin memory for dataloader (set to True for experiments)`

`pin_memory    = True`