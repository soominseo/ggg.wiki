# PanNet: A deep network architecture for pan-sharpening   
a deep network architecture for the pan sharpening problem  
- Keyword: spectra-mapping for spectral preservation; high-pass component로 학습 for spatial preservation  
* spectral image = color low resolution image = multi-spectral
* spatial = gray-scale high resolution image = PAN image = panochromatic

## 1. Introduction  
목표인 pan-sharpening은 PAN + LRMS 데이터로 PAN size의 high resolution multi spectral image 만드는 것  
1. spectra-mapping(spectral information을 upsampling 하여 propagate), spatial structure에 집중하고자 high-pass domain으로 학습  
2. end-2-end system; 자동화된 mapping  
3. 위성별로 image value range가 일정하지 않은데, high-pass domain 에서 학습하는 것으로 문제 해결 -> 새로운 위성에서도 good  

## 2. PanNet: A deep network for pan-sharpening
![image](https://user-images.githubusercontent.com/55138488/86762519-aa60b480-c081-11ea-95cd-81c24d94b5bc.png)  
### 2.1 Background and motivation  
기존의 대부분 loss 형태  
![image](https://user-images.githubusercontent.com/55138488/86762968-f875b800-c081-11ea-819d-07c2c500c59f.png)  
>For structural consistency,  
><img src = "https://user-images.githubusercontent.com/55138488/86763137-13e0c300-c082-11ea-8aeb-df41199a95f6.png" width="40%">  
>For spectral consistency,  
><img src = "https://user-images.githubusercontent.com/55138488/86763251-29ee8380-c082-11ea-9a70-a1ba14c06473.png" width="40%">  
> f3는 desired image constraints on X

### 2.2 PanNet architecture  
![image](https://user-images.githubusercontent.com/55138488/86764964-7e463300-c083-11ea-84de-2d01cff32f4e.png)  
PanNet은 세번째 형태이지만 세개 다 실험; 첫번째는 spectra-mapping이 빠져있는 일반 resnet; 두번째는 spectra-mapping 추가(spectral preservation); 세번째는 high-pass domain training 까지 추가(structural preservation)  

최종 loss는  
<img src = "https://user-images.githubusercontent.com/55138488/86765140-bd748400-c083-11ea-9523-25dfef938479.png" width="40%">  
 
![image](https://user-images.githubusercontent.com/55138488/86793881-dfcbc900-c0a6-11ea-9934-058ab579d05a.png)  
- first layer: (B+1) * s1 * s1 * a1 (B LRMAS images + PAN) filters   
- 2~L-1 layer: a1 * s2 * s2 * a2 filters 
- last layer: s3 * s3 receptive filter ; 가장 많은 spectral 정보 bc add upsampled LMRS imgs

## 3. Experiments  
> Use Caffe  
> SGD optimizer, wieght decay : 10^-7, momentum : 0.9  
> mini-batch : 16  
> learning rate : 0.001 (10^5마다 1/10으로 감소), iteration: 2.5*10^5  
> network depth = 10, s1=s2=s3=3, a1=a2=32  
> radius of the low-pass averaging filter: 5    

### 3.1 Evaluation at lower scale  
- ERGAS: relative dimensionless global error in synthesis  
- SAM: spectral angle mapper  
- QAVE: universal image quality index averaged over the bands  
- Q8: x-band extension for 8 band  
- SCC: spatial correlation coefficient  
![image](https://user-images.githubusercontent.com/55138488/86795113-3259b500-c0a8-11ea-80c0-3c480e85257a.png)  
GT와 result residual 영상  
![image](https://user-images.githubusercontent.com/55138488/86796600-b8c2c680-c0a9-11ea-8343-cf68e9f96a45.png)  
기존 LRMS 를 ground truth로 두어 이를 7*7 Gaussian smoothing kernel 로 factor of 4 로 downsampling 한 것으로 학습  
실제 사용할 수 있을 만큼 빠르다. PanNet 이 least spatial and spectral distortion을 갖는다.  

### 3.2 Evaluation at the original scale  
기존의 LRMS영상을 가지고 PAN 영상 size 로 키운 HRMS 영상 만드는 것은 ground truth가 없으므로 모델 별 결과 사진만 비교.  
- QNR: reference-free measure(doesn't need GT)
![image](https://user-images.githubusercontent.com/55138488/86798654-fa547100-c0ab-11ea-891f-09823f8f7386.png)  
Upsampled LRMS image와 Result 의 residual 영상(upsampled 를 GT 로 여겨도 되는건가..?)  
![image](https://user-images.githubusercontent.com/55138488/86798752-1ce68a00-c0ac-11ea-96f4-0d42eb94789e.png)  

## 3.3 Analysis  
pixel-wise MSE on the 225 training, 200 testing satellite images  
PanNet이 제일 낮은 training & testing error, converge는 모두 비슷한 속도로  
![image](https://user-images.githubusercontent.com/55138488/86799512-fd039600-c0ac-11ea-9603-0f1edc46396c.png)  
  
## 3.4 Generalization to new satellites  
![image](https://user-images.githubusercontent.com/55138488/86799657-258b9000-c0ad-11ea-9d8e-8609724187c9.png)  
가장 최근의 모델인 PNN 은 학습 위성 종류에 따라 test 성능이 매우 많이 변했는데, PanNet은 그런 것 없이 WV3에 대해 학습했어도 WV3 test는 물론 WV2 data에서도 좋은 결과가 나오는 것을 볼 수 있다.  
PanNet은 spectral information을 잘 보존하면서도(smooth region에서 color 차이 적다) better spatial resolution(edge 부근에서 깨끗한 structures)를 얻어낸다.
이 사실은 high-pass component 로 학습시키는 것이 different satellites의 inconsistency를 제거했다고 볼 수 있다.
