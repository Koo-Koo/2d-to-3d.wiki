# 개발 일지
## 2019/07/31 수
[human_dynamics](https://github.com/akanazawa/human_dynamics)프로젝트 데모를 실행하기 위해 새로운 인스턴스 생성 후 셋팅 완료.  
인스턴스 볼륨이 부족하여 다음 [포스트](http://devstory.ibksplatform.com/2017/10/aws-ec2-instance-ebs.html)를 참고하여 볼륨을 50G로 증가시켜줌.  
hmr와 마찬가지로 tkinker 모듈이 에러를 발생시키므로 렌더링을 하지 않는 코드로 수정해줘야 함.  


## 2019/06/26 수
hmr을 활용하여 google colab에서 동영상을 bvh 로 전환하는 [프로젝트](https://github.com/Dene33/video_to_bvh)를 참고.
openpose에서 keypoints(*.json)을 받아와 hmr의 `src/util/openpose.py`를 사용, bounding box를 계산하여 estimation을 진행.
여기서 한개의 keypoint를 받아오는 것이 아니라 __여러 사람의 keypoints를 받아오게끔 하고 그에따라 csv 파일을 생성, 이를 통합해 estimated animation을 만들어 주면 될 것 같다!__

homography 계산도 `demo.py` 파일에서 처리해주면 끝,,  

수정해야 할 파일들
- `src/util/openpose.py`: 현재 가장 추정값이 높은 사람 하나만 뽑아오게 되어 있는데 여러 사람을 불러오게 수정해야함. 
- `demo.py`: 사람마다 csv파일 처리해주기
- `csv_to_bvh.py`: 여러명을 어떻게 bvh 파일로 만들어 줄 것인지?? (사람당 한 bvh 파일이 제일 적당할 듯 싶다.)

스크립트 파일들
- `openpose/2d_estimation.sh` 작성: 오픈포즈 아웃풋 디렉토리 만들고 jsonfile 처리.
- `hmr/3dpose_estimate.sh` 수정: openpose에서 이미지와 json파일 로드해서 처리.

## 2019/05/14 화
오픈포즈가 원하는 결과물을 생성하지 못해서 다른 오픈소스 프로젝트들을 알아보던 중, [hmr](https://github.com/akanazawa/hmr)을 사용하면 원하는 결과를 얻을 수 있을 것 같아서 이를 위한 환경설정을 진행하고 demo파일을 돌려보기로 결정했다. 
- 새로운 ec2 인스턴스 생성: Ubuntu 16.04, 인스턴스 유형 p2.xlarge를 사용, [이 포스트](https://medium.com/@dichen_5479/setup-tensorflow-gpu-with-aws-ec2-on-ubuntu-16-04-in-10-minutes-7ee64e47a66a)를 참고해 Cuda, cudnn, tensorflow까지 설치하였다.
- __opendr 설치시 에러 해결__: [이 글](https://github.com/mattloper/opendr/issues/30)을 참고하여 해결. 
```
sudo apt-get install libosmesa6-dev
pip install opendr
``` 
opendr설치가 에러없이 진행됨을 확인할 수 있다.
### `demo.py`은 GUI로 결과물을 보여준다...!  
서버는 headless 라서 GUI를 지원하지 않는다. 결과물이 어떤 식으로 렌더 되는지 추후 알아내야 할 것 같다.   
혹은 [aws 서버에서 GUI 프로그램을 돌리는 방법](http://www.brianlinkletter.com/how-to-run-gui-applications-xfce-on-an-amazon-aws-cloud-server-instance/)를 보고 연구해봐야 할 것이다.

## 2019/04/30 화
AWS 상에서 DensePose Docker image 생성하고 demo image를 가지고 infer를 함.  
아직 docker 사용법이 미숙하여 조금 오래 걸렸지만 다음 커맨드를 따라하면 된다.  
### 도커 이미지 빌드 및 inference 준비
먼저 aws 인스턴스에 접속한다. 그리고 densepose 도커파일이 있는 디렉토리(`$DENSEPOSE/docker`)에 간다.  
그리고 DensePose [INSTALL.md](https://github.com/facebookresearch/DensePose/blob/master/INSTALL.md)에 기술되어 있는 대로 docker 이미지를 빌드한다.  

__2019.05.01 추가내용__  
`pyyaml` 모듈 버전 때문에 infer할 때 에러 발생 => `requirements.txt`의 `pyyaml>=3.12`를 `pyyaml=3.12` 로 수정한 후 빌드하자.


```
docker build -t densepose:c2-cuda9-cudnn7
``` 
이렇게 빌드된 이미지로는 inference를 하지 못한다(coco dataset에 접근할 수 없다). 따라서 실행시킬때 다음과 같이 필요한 디렉토리에 접근할 수 있게 끔 mount해주어야 한다. 먼저 local 에서 DensePoseData를 셋팅 해준다.
```
cd $DENSEPOSE/DensePoseData
# get necessary files to run, train and evaluate DensePose
bash get_densepose_uv.sh
# for training, download the DensePose-COCO dataset:
bash get_DensePose_COCO.sh
# for evaluation, get necessary files:
bash get_eval_data.sh
```
필요한 파일들이 다 준비되었으면, 아까 빌드한 이미지에 이를 넣어주고, dataset에 접근할 수 있게끔 심볼릭 링크를 생성해주고 이를 커밋하고 이 이미지를 사용해주자. (후에 영상을 처리해야 할 때, 영상을 도커 이미지에 마운트하고 이를 사용하여 infer를 해야 할 것 같다.)  

먼저 아까 빌드한 이미지의 bash를 실행시키자.
```
nvidia-docker run -v $DENSEPOSE/DensePoseData:/denseposedata -v /path/to/coco:/coco -it densepose:c2-cuda9-cudnn7 bash
```
이렇게 하면 컨테이너 안에 bash에 접속해있게 된다. 이제 이 컨테이너의 `DensePoseData` 디렉토리와 호스트의 디렉토리를 바꿔치기 한다.  
```
mv /densepose/DensePoseData /densepose/DensePoseDataLocal
ln -s /denseposedata DensePoseData
```
그리고 컨테이너 내부에서 COCO 데이터셋에 대한 셋팅을 진행한다.  
```
ln -s /coco /densepose/detectron/datasets/data/coco
ln -s /densepose/DensePoseData/DensePose_COCO/densepose_coco_2014_minival.json /densepose/detectron/datasets/data/coco/annotations/
ln -s /densepose/DensePoseData/DensePose_COCO/densepose_coco_2014_train.json /densepose/detectron/datasets/data/coco/annotations/
ln -s /densepose/DensePoseData/DensePose_COCO/densepose_coco_2014_valminusminival.json /densepose/detectron/datasets/data/coco/annotations/
```
이제 inference를 진행할 수 있는 상태가 되었다. 컨테이너에서 나가고 커밋하자.
```
docker commit $(docker ps --last 1 -q) densepose:c2-cuda9-cudnn7-wdata
``` 
이렇게 생성된 이미지는 이제 inference를 할 수 있다. 
```
nvidia-docker run --rm $DENSEPOSE/DensePoseData:/denseposedata -v /path/to/coco:/coco -it densepose:c2-cuda9-cudnn7-wdata [inference_or_training_command]
```
### demo image inference
DensePose의 [GETTING_STARTED.md](https://github.com/facebookresearch/DensePose/blob/master/GETTING_STARTED.md)를 보고 생성된 이미지에서 inference를 시켜보았다.  
```
nvidia-docker run --rm $DENSEPOSE/DensePoseData:/denseposedata -v /path/to/coco:/coco -it densepose:c2-cuda9-cudnn7-wdata \
python2 tools/infer_simple.py \
    --cfg configs/DensePose_ResNet101_FPN_s1x-e2e.yaml \
    --output-dir DensePoseData/infer_out/ \
    --image-ext jpg \
    --wts https://dl.fbaipublicfiles.com/densepose/DensePose_ResNet101_FPN_s1x-e2e.pkl \
    DensePoseData/demo_data/demo_im.jpg
```
이렇게 하면 컨테이너 내부의 `/densepose/DensePoseDataLocal`에 `infer_out`이라는 디렉토리가 생성되고 여기에 그 결과들이 저장된다. 그리고 컨테이너가 종료될 것이다.  
이제 이 이미지들을 host에 받아와야 한다. 일단 컨테이너가 종료되면 파일을 받아올 수 없다고 생각해서, docker image를 `nvidia-docker start` 커맨드를 사용하여 컨테이너를 생성해 주었다. (densepose:c2-cuda9-cudnn7-wdata 이미지를 컨테이너로 생성해주자.)  

생성된 컨테이너 리스트 들은 `docker ps`커맨드로 조회할 수 있다(-a 는 종료된 컨테이너도 조회한다).  

다음과 같이 그 리스트와 상태가 뜨게 된다. 
```
docker ps
CONTAINER ID        IMAGE                             COMMAND             CREATED             STATUS              PORTS               NAMES
3adfe73d0ca7        densepose:c2-cuda9-cudnn7-wdata   "bash"              11 minutes ago      Up 11 minutes                           tender_jones

```
그럼 이 컨테이너 내부에 있는 파일을 호스트로 가지고 와야 한다. `docker cp`를 사용한다. (호스트에서 컨테이너로 올리는 것도 가능) 
```
docker cp tender_jones:/densepose/DensePoseDataLocal/infer_out ~/work
```
그럼 `~/work`디렉토리에 `infer_out` 폴더가 생성되어있고, 그안에 파일들이 복사된 것을 확인 할 수 있을 것이다.
__(여기까지 과정 후에 script로 짜둘 것)__  

모든 파일을 받았으니 컨테이너도 종료하고 인스턴스와의 연결도 종료하자. 마지막으로 인스턴스에 있는 파일을 내 컴퓨터로 가지고 와서 확인해봤다. scp를 사용하면 된다.
```
scp -i [pem key 경로] ubuntu@**.**.**.**:~/work/infer_out/demo_im_INDS.png ~/다운로드

```

