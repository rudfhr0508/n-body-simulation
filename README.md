# N체 문제 수치 시뮬레이션

경산과학고등학교 재학 중에 진행한 프로젝트입니다.

## 개요

중력으로 서로 끌어당기는 천체가 셋 이상이면 운동 방정식의 일반해를 식으로 구할 수 없습니다. 그래서 특정 초기 조건에서 나타나는 주기 궤도를 수치 적분으로 확인하는 방법을 씁니다. 이 프로젝트에서는 쌍성계와, 3체 문제의 대표적인 주기해 두 가지, 그리고 쌍성 바깥에 제3천체를 둔 계층적 배치를 시뮬레이션하고 3D 애니메이션으로 시각화했습니다.

## 파일 구성

| 파일 | 계 | 초기 조건 |
|---|---|---|
| `2body.py` | 쌍성계 | 질량이 같은 두 천체가 공통 질량중심을 원 궤도로 도는 조건 |
| `3body-triangle.py` | 3체, 라그랑주 정삼각형 해 | 세 천체가 정삼각형 꼭짓점에서 모양을 유지하며 회전하는 조건 |
| `3body-figure-8.py` | 3체, 8자 궤도 | 세 천체가 하나의 8자 경로를 따라 서로 쫓는 Chenciner–Montgomery 해 |
| `3body-hierarchical.py` | 3체, 계층적 배치 | 간격 1인 쌍성에서 z축으로 10만큼 떨어진 곳에 제3천체를 둔 조건 |

## 방법

천체 $i$의 가속도를 나머지 천체가 주는 만유인력의 합으로 두고 위치와 속도를 이어 붙인 상태 벡터를 SciPy의 `solve_ivp`로 적분했습니다. 단위는 중력상수 $G = 1$로 정규화했습니다.

$$\ddot{\mathbf{r}}_i = \sum_{j \neq i} m_j \frac{\mathbf{r}_j - \mathbf{r}_i}{\lVert \mathbf{r}_j - \mathbf{r}_i \rVert^3}$$

- 질량: 모든 천체 1
- 시간 구간: 0 ~ 20, 2001개 점 (`3body-hierarchical.py`는 0 ~ 2000, 20001개 점)
- 시각화: Matplotlib 3D 그래프에 최근 100개 시간 점의 궤적을 꼬리처럼 남기는 애니메이션

라그랑주 정삼각형 해의 초기 속도 0.7598은 한 변이 $\sqrt{3}$인 정삼각형이 회전할 때의 각속도 $\omega = \sqrt{3/(\sqrt{3})^3} \approx 0.7598$에 반지름 1을 곱한 값입니다.

## 실행 방법

```bash
pip install -r requirements.txt
python 2body.py
python 3body-triangle.py
python 3body-figure-8.py
python 3body-hierarchical.py
```

그래프 제목에 한글을 쓰기 위해 `Malgun Gothic` 글꼴을 지정해 두었습니다. Windows가 아닌 환경에서는 글꼴 설정 줄을 설치된 한글 글꼴로 바꿔야 제목이 제대로 보입니다.
