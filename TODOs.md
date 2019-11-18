## TODOs
- Upload `video_to_images.sh` and `2D_estimation.py` file on a separate repository

## Issue Solved
__2019.09.21__
- compare the model's footage with the location of foot by __image warping(synthetic rotation)__

__2019.08.30__  
- edit jupyter kernel settings
- json 읽어올 때 사람 확정해주기 

__2019.07.30__
- install hmmr
- install AlphaPose  

__2019.07.25__
- openpose 사용해 multi-person detection 하기  
  - multi-person 시나리오 작성
- bvh 뽑기  

__2019.04.30__  
- ~~infer_simple.py 시 발생 에러~~ : [PyYAML 버전 호환 문제](https://github.com/facebookresearch/DensePose/issues/216)로, `requirements.txt`를 수정해보았으나 빌드된 도커 파일에서 그대로였다.. 결국 컨테이너 안에서 언인스톨 하고 `pip install PyYAML==3.12`로 버젼을 맞춰줌.  
- ~~ffmpeg~~ : `Dockerfile`을 수정하여 ffmpeg가 설치되어 있는 이미지를 빌드하였다.   

__2019.05.01__  
- ~~video 처리~~ : ~~[densepose-video](https://github.com/trrahul/densepose-video)의 코드를 사용, 마지막에 결과물 생성에 문제 발생.~~ 비디오를 프레임마다 처리 하고 infer 결과를 다시 합성하여 동영상을 생성해줌.
- ~~실시간 처리~~ : 위 코드와 별개로 실시간 처리해주는 코드를 만들어야 할 것 같음...  

__2019.05.02__  
- ~~UV 데이터 처리 : UV 데이터 기반 SMPL 모델 생성. pose information은 없기 때문에 다른 library 찾아봐야 할듯~~ 엎음^^  

__2019.05.08__  
- ~~jupyter setting~~
- ~~hmr~~ : jupyter환경 설정  

__2019.05.14__  
- ~~virtualenv 설정: demo 시 에러 발생 해소하기~~ 해결 완료

__2019.05.15__
- _tkinter, python-tk 패키지 설치
- aws 서버 gui로 접근.