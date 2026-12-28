# Titanglow.github.io

개인 포트폴리오 1~5호를 한 장으로 보여 주는 사이트입니다. 주소는 https://titanglow.github.io 입니다.

순수 HTML/CSS와 작은 JS만 씁니다. 빌드 과정과 외부 CDN이 없습니다.

```
index.html           화면, 전체 흐름 그림, 기술 스택
data/projects.json   프로젝트 카드 내용
.nojekyll            GitHub Pages가 파일을 변환 없이 그대로 올리게 하는 빈 파일
```

## 고치는 법

### 수치나 카드 글을 바꿀 때

`data/projects.json`만 고칩니다. GitHub에서 파일을 열고 연필 아이콘을 눌러 고친 뒤 **Commit changes**를 누르면 보통 몇 분 안에 사이트에 반영됩니다.

| 항목 | 내용 |
|---|---|
| `no`, `title`, `name` | 호수, 카드 제목, 저장소 이름 |
| `status` | `진행 중`이면 작은 점선 카드로 나옵니다. 다른 글자면 전체 카드로 나옵니다 |
| `public`, `url` | `public`이 `false`면 링크 대신 "비공개 저장소"로 나옵니다. 이때 `name`과 `url`도 비워 두세요. 이 JSON은 누구나 볼 수 있습니다 |
| `what`, `why` | 무엇을, 왜 |
| `results` | 수치 목록. `value`(숫자), `label`(이름), `note`(설명). 비워 두면 "측정 중"으로 나옵니다 |
| `condition` | 어떤 조건에서 잰 값인지, 한계는 무엇인지 |
| `tech` | 사용 기술 |
| `flow.steps` | 처리 흐름 그림의 단계. `name`은 8자, `note`는 12자 안쪽이 보기 좋습니다 |
| `flow.loops` | 되돌아가는 화살표. `from`, `to`는 1부터 세는 단계 번호 |

수치는 각 저장소 README에 있는 값만 씁니다.

### 새 프로젝트를 더할 때

`projects.json`의 마지막 카드 뒤에 쉼표를 찍고 같은 모양으로 하나 더 넣습니다. 아직 만드는 중이면 `status`를 `진행 중`으로 두고, 끝나면 `why`, `results`, `condition`, `flow`를 채운 뒤 `완료`로 바꿉니다. 전체 흐름 그림은 자동으로 늘어나지 않습니다.

### 소개 문구, 전체 흐름 그림, 기술 스택을 바꿀 때

`index.html`에서 해당 글자를 찾아 고칩니다. 전체 흐름 그림은 PC용(`class="wide"`)과 폰용(`class="tall"`)이 따로 있어 둘 다 고쳐야 합니다.

### 올리기 전에 내 PC에서 보기

`index.html`을 더블클릭하면 브라우저가 JSON 읽기를 막아 카드가 나오지 않습니다. 저장소 폴더에서 아래를 실행하고 http://localhost:8000 을 엽니다.

```bash
python -m http.server 8000
```

카드 자리에 "불러오지 못했습니다"가 나오면 대부분 JSON의 쉼표나 따옴표 문제입니다. 아래 명령이 틀린 줄을 알려 줍니다.

```bash
python -m json.tool data/projects.json
```

Windows에서 한글 때문에 오류가 나면 `python -X utf8 -m json.tool data/projects.json`으로 실행합니다.

## GitHub Pages 켜기

처음 한 번만 하면 됩니다.

1. 저장소의 **Settings**를 누릅니다.
2. 왼쪽 메뉴에서 **Pages**를 누릅니다.
3. **Source**를 **Deploy from a branch**로 둡니다.
4. **Branch**에서 `main`과 `/ (root)`를 고르고 **Save**를 누릅니다.
5. 1~2분 뒤 https://titanglow.github.io 를 엽니다.

"GitHub Pages is currently disabled. You must first add content"라는 안내는 저장소가 비어 있을 때 나옵니다. 파일을 올린 뒤 화면을 새로 고치면 사라집니다. 진행 상황은 저장소의 **Actions** 탭에서 볼 수 있습니다.
