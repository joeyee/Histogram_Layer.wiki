Histogram_mode 实现了 文中的histogram_layer和backbone的整合。尝试了把 histogram_layer放在backbone的不同层级。
我关心的是
将histogram直方图和backbone整合之后，梯度回传是如何递进的，如何backbone和histogram之间的参数是如何互相影响的。

`x = self.backbone.conv1(x)` \
`x = self.backbone.bn1(x)` \
`x = self.backbone.relu(x)`\
`x = self.backbone.maxpool(x)`\
`x = self.backbone.layer1(x)`\
`x = self.backbone.layer2(x)`\
`x = self.backbone.layer3(x)`\
`x = self.backbone.layer4(x)`\
`#Pass through histogram layer and pooling layer`\
`x_pool = torch.flatten(self.backbone.avgpool(x),start_dim=1)`\
`x_hist = torch.flatten(self.histogram_layer(x),start_dim=1)`\
`x_combine = torch.cat((x_pool,x_hist),dim=1)`\
`output = self.fc(x_combine)`
***

x_combine是如何把梯度的信息分别回传给histogram和backbone的参数的?
以及每一个activation feature map是如何跟filter 建立关联的?