# Data Loading

```python
import torch

# Adding /workspace to project path
import nn.util.DataUtil as DataUtil
import nn.core.FlotDataset as FlotDataset
import nn.config.DefaultNNConfig as DefaultNNConfig

# Custom Configurations can be defined and imported
import nn.config.StatConfig as StatConfig

# conf = DefaultNNConfig.Config()
conf = StatConfig.Config()
train = FlotDataset.FlotDataset(conf, conf.dataTrainList, conf.transforms)
dataset = torch.utils.data.DataLoader(train, batch_size = 32, num_workers = 1,
                                      shuffle = True, pin_memory = False)
```