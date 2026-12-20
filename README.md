# ml-experiments

NER 미세조정, 라벨링 데이터 정리, RAG 임계값 실험, F1과 지연 측정을 하는 레포입니다. 여기서 만든 모델과 기준값은 detection-engine이 씁니다.

## 먼저 읽기: 공개 레포입니다

- 이 레포는 누구나 볼 수 있습니다. 한 번 push한 파일은 지워도 커밋 기록에 남습니다.
- 실제 개인정보(이름, 전화번호, 주민번호, 회사 자료)는 데이터, 노트북 출력, 코드 어디에도 넣지 않습니다. 가짜 데이터만 씁니다.
- 데이터셋과 모델 가중치는 Git에 올리지 않고 비공개 Hugging Face Hub나 S3에 둡니다.
- API 키는 `.env`에만 둡니다.
- 아래 "처음 한 번"의 `nbstripout --install`을 꼭 실행합니다. 커밋할 때 노트북 출력이 자동으로 빠집니다.

## 필요한 것

- Python 3.11 (detection-engine과 같음)
  - Windows 확인: `py -3.11 -V`
  - macOS 확인: `python3.11 -V` (없으면 python.org의 3.11 설치 파일이나 `brew install python@3.11`로 설치)
- VS Code: Python, Jupyter 확장

## 처음 한 번

Windows (PowerShell)

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt -r requirements-dev.txt
nbstripout --install
```

macOS (터미널)

```sh
python3.11 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt -r requirements-dev.txt
nbstripout --install
```

- 프롬프트 앞에 `(.venv)`가 보이면 가상환경이 켜진 것입니다. 새 터미널을 열 때마다 두 번째 줄을 다시 실행합니다.
- `nbstripout --install`은 클론마다 한 번, 가상환경을 켠 상태에서 실행합니다. `nbstripout --status`에 `nbstripout is installed`가 나오면 된 것입니다.
- 커밋되는 노트북에서만 출력이 빠지고, 내 화면의 노트북에는 출력이 그대로 남습니다.

## 노트북 실행

- VS Code에서 `.ipynb` 파일을 열고 오른쪽 위 커널 선택에서 `.venv`의 Python을 고릅니다.
- 브라우저에서 쓰려면 가상환경을 켜고 `jupyter lab`을 실행합니다.
- 노트북은 여러 사람이 같은 파일을 고치면 충돌을 풀기 어렵습니다. 노트북 하나는 한 사람이 맡고, 같이 쓰는 코드는 `scripts`로 옮깁니다.

## 폴더 구조

| 경로        | 역할                                                          |
| ----------- | ------------------------------------------------------------- |
| `notebooks` | 실험 노트북                                                   |
| `scripts`   | 여러 노트북이 같이 쓰는 코드, 학습과 평가 스크립트            |
| `data`      | 데이터셋. 폴더 자리(`.gitkeep`)만 Git에 있고 파일은 안 올라감 |
| `models`    | 학습한 가중치. 파일은 안 올라감                               |

## Git에 올라가지 않는 것

| 대상                                                          | 이유                                 |
| ------------------------------------------------------------- | ------------------------------------ |
| `.env`                                                        | API 키                               |
| `data/`, `models/` 안의 파일                                  | 데이터와 가중치                      |
| `*.csv`, `*.tsv`, `*.jsonl`, `*.parquet`, `*.xlsx`, `*.pkl`   | 어느 폴더에 있든 데이터로 봄         |
| `*.pt`, `*.pth`, `*.bin`, `*.ckpt`, `*.onnx`, `*.safetensors` | 가중치                               |
| `checkpoint-*/`, `runs/`, `wandb/`, `mlruns/`                 | 학습 도구가 만드는 체크포인트와 로그 |
| 노트북 출력                                                   | nbstripout이 커밋할 때 지움          |

- 작은 가짜 예시 데이터를 꼭 올려야 하면 `git add -f 파일`로 올리고, PR 본문에 가짜 데이터라고 적습니다.

## 검사

| 명령                    | 내용                             |
| ----------------------- | -------------------------------- |
| `ruff check .`          | 린트 검사 (노트북 포함)          |
| `ruff format .`         | 코드 모양 정리 (노트북 포함)     |
| `ruff format --check .` | 코드 모양 검사만, 파일은 안 바꿈 |

- CI(build)는 `ruff check`, `ruff format --check`, 노트북 출력 검사를 돌립니다. 이 레포는 CI 통과가 머지 조건은 아니지만, 실패하면 PR에 빨간 표시가 뜨니 고친 뒤 머지합니다.

## 패키지 추가

- `pip install 패키지이름`으로 설치하고 `requirements.txt`에 `패키지이름==버전`으로 적습니다. 버전은 `pip show 패키지이름`으로 확인합니다.
- requirements 파일에는 한글을 쓰지 않습니다. 한국어 Windows의 pip이 파일을 cp949로 읽어서 설치가 실패합니다.
- torch는 OS와 GPU(CUDA, 맥)에 따라 설치 명령이 다릅니다. pytorch.org의 안내를 따르고, 쓴 명령을 이 README에 적어 둡니다.
- CI는 `requirements-dev.txt`(Ruff, nbstripout)만 설치합니다. 실험 라이브러리는 `requirements.txt`에 넣습니다.

## 문제가 생기면

| 증상                                                        | 원인과 해결                                                                                                                   |
| ----------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| CI의 노트북 출력 검사 실패 (`would have stripped`)          | `nbstripout --install` 없이 커밋했습니다. 설치한 뒤 `nbstripout notebooks/파일이름.ipynb`로 출력을 지우고 다시 커밋합니다     |
| `git add`에서 `clean filter 'nbstripout' failed`            | 가상환경을 지우거나 옮겨서 필터가 Python을 못 찾습니다. 가상환경을 다시 만들고 켠 뒤 `nbstripout --install`을 다시 실행합니다 |
| `Activate.ps1 파일을 로드할 수 없습니다` (Windows)          | PowerShell 실행 정책 때문입니다. `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`를 한 번 실행합니다                     |
| `py -3.11`에서 `No suitable Python runtime found` (Windows) | Python 3.11이 없습니다. python.org에서 3.11을 설치합니다                                                                      |
| `ruff`, `nbstripout`, `jupyter`를 찾을 수 없음              | 가상환경이 꺼져 있습니다. "처음 한 번"의 두 번째 줄을 실행합니다                                                              |
