##### This page is meant to describe and assist in debugging different errors which you might run into. 

Error:
```
F0404 19:12:25.205163 373228992 net.cpp:767] Check failed: target_blobs.size() == source_layer.blobs_size() (1 vs. 2) Incompatible number of blobs for layer conv0
```

Cause: 
Your source and target conv layers have different numbers of parameters. See issue (https://github.com/BVLC/caffe/issues/5318) for debugging details. You may need to crush your batch norm layers. 

To crush the batch norm layers you can use the script `MobileNet-SSD/merge_bn.py`. _As always don't forget to change your Caffe root dir._
