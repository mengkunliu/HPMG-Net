###  HPMG-Net: Hybrid Prompt and Multi-scale Gating Network for All-in-one Image Restoration

**Abstract**: All-in-one image restoration recovers clear images from diverse degradation types with a single model. However, the various degradation forms impose a considerable challenge to the models feature perception and generalization capabilities. To alleviate the above challenges, the hybrid prompt and multi-scale gating network (HPMG-Net) is proposed for allin-one image restoration. The HPMG-Net consists of an endto-end encoder-decoder architecture with the multi-scale gating frequency-optimized transformer block (MGFTB), the degradation perceptual classifier (DPC) and dynamic weight decoding module (DWDM). First, the MGFTB is designed with the frequency-optimized transposed self-attention module (FTSM) and the multi-scale gating feedforward network (MGFN), which achieves tailored feature perception and representation specific to degradation patterns. Second, in order to generate global category representation vectors for different types of degradation, the DPC is proposed with the adaptive downsampling module. Third, the DWDM is designed to generate adaptive weight parameters, which effectively guarantees the clear image restoration under different weather conditions. Experiments on six synthetic and the real-world datasets demonstrate the superiority of the proposed model quantitatively and qualitatively.

### Requirements

```python
python 3.11.5
torch 2.0.1
torchvision 0.15.2
tqdm 4.66.1
pillow 9.3.0
numpy 1.24.1
lpips 0.1.4
opencv-python 4.8.1.78
```

### Datasets

We provided the involved training and testing datasets in the following links.

| Dataset                                 | Link                                                         |
| --------------------------------------- | ------------------------------------------------------------ |
| all-in-one dataset (AWTD) for training  | [[Baidu Netdisk](https://pan.baidu.com/s/1PG7rRsSUi_j7X41L92ixcA), code: awtd] |
| FoggyCityscapes dataset for testing     | [[Baidu Netdisk](https://pan.baidu.com/s/1oCdB4I5LyQTluvAZXTSFuA), code: awtd] |
| RainCityscapes dataset for testing      | [[Baidu Netdisk](https://pan.baidu.com/s/128nN7fBJXVn8FpxCLq6VeQ), code: awtd] |
| RSCityscapes dataset for testing        | [[Baidu Netdisk](https://pan.baidu.com/s/1sPxguAQ3auftmvz2t_pu9w), code: awtd] |
| SnowTrafficData dataset for testing     | [[Baidu Netdisk](https://pan.baidu.com/s/1zB1ulVY1rU1Z2BOHXSN0cg), code: awtd] |
| LowLightTrafficData dataset for testing | [[Baidu Netdisk](https://pan.baidu.com/s/1aD24M_A9yRoe5bMMb-pIuA), code: awtd] |
| RainDS-syn dataset for testing          | [[Baidu Netdisk](https://pan.baidu.com/s/1I2ydU550vmOmOrfQBUNn1w), code: awtd] |

Please prepare these datasets following the form below.

```pyth
|--train
    |--input  
        |--image 1
        : 
        |--image n
    |--target  
        |--image 1
        :
        |--image n
|--test 
    |--FoggyCityscapes
        |--input  
            |--image 1
            :  
            |--image m
    	|--target  
            |--image 1
            : 
            |--image m
	|--RainCityscapes
	|--RSCityscapes
	|--SnowTrafficData
	|--LowLightTrafficData
	|--RainDS-syn
```

### Train

To train on your own datasets, first check the training and validation paths in `options.py' file, and then use this command to start training.

```python
python train.py
```

### Test

To test on your own datasets, first set the test paths in `options.py' file, and then run this command to start testing.

```python
python test.py
```


### Contact us

Now this repository is still being preparation, more details will be updated upon the acceptance of our work. If I have any inquiries or questions regarding our work, please feel free to contact us.