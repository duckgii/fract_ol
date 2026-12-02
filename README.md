<div align="center">

# fract-ol

**MiniLibX로 망델브로 집합, 쥘리아 집합, Burning Ship 프랙탈을 그리고 확대·이동·색 변경을 지원하는 그래픽 프로그램**

![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![42Seoul](https://img.shields.io/badge/42Seoul-Circle_2-000000?style=flat-square)
![score](https://img.shields.io/badge/score-125%25_(bonus)-2EA043?style=flat-square)
![MiniLibX](https://img.shields.io/badge/MiniLibX-macOS-000000?style=flat-square&logo=apple&logoColor=white)

</div>

> 42서울 2서클 그래픽 과제입니다. 과제 소개는 [블로그 글](https://duckgi.tistory.com/13)에도 정리했습니다.

## 과제 소개

화면의 픽셀마다 복소평면의 점을 대응시키고, 그 점에서 점화식을 반복했을 때 얼마나 빨리 발산하는지에 따라 색을 칠해 프랙탈을 그리는 과제입니다. 42에서 제공하는 그래픽 라이브러리 MiniLibX로 창을 띄우고 키보드·마우스 입력을 처리합니다.

## 지원하는 프랙탈

| 이름 | 점화식 | 실행 |
|:--|:--|:--|
| Mandelbrot | z₀ = c, zₙ₊₁ = zₙ² + c (c는 픽셀 좌표) | `./fractol Mandelbrot` |
| Julia | z₀ = 픽셀 좌표, zₙ₊₁ = zₙ² + c (c는 인자로 받음) | `./fractol Julia -0.4 0.6` |
| Burning Ship (보너스) | 허수부를 계산할 때 실수부·허수부 곱의 절댓값을 씀 | `./fractol Burning_ship` |

쥘리아 집합은 인자로 넘긴 두 실수에 따라 다른 모양이 나옵니다.

## 구현

- **좌표 변환.** 1000×1000 창의 각 픽셀을, 현재 화면 중심(`scope_x`, `scope_y`)과 보이는 폭(`range`, 처음 4.0)을 기준으로 복소평면 좌표로 바꿉니다.
- **발산 판정.** 최대 500번 반복하면서 |z|²이 4를 넘으면 멈추고, 남은 반복 횟수를 색 값으로 씁니다. 끝까지 발산하지 않은 점은 0(검은색)입니다.
- **이미지 버퍼.** 픽셀을 창에 하나씩 찍지 않고 `mlx_new_image`로 만든 이미지 버퍼에 먼저 모두 그린 뒤, `mlx_put_image_to_window`로 한 번에 출력해 렌더링 속도를 높였습니다.
- **커서 중심 확대.** 휠을 굴리면 `range`를 0.5배 또는 2배로 바꾸고, 커서 위치가 화면에서 같은 자리에 남도록 중심 좌표를 함께 옮깁니다.
- **인자 검사.** 쥘리아 인자는 직접 만든 `atod`로 실수로 바꿉니다. 숫자와 점 이외의 문자, 점이 두 개 이상인 값, 정수부가 너무 큰 값은 오류 메시지를 출력하고 끝냅니다. 프랙탈 이름이나 인자 개수가 맞지 않으면 사용법을 안내합니다.

## 조작법

| 입력 | 동작 | 빌드 |
|:--|:--|:--|
| 마우스 휠 | 커서 위치를 중심으로 확대·축소 | 필수, 보너스 |
| `ESC`, 창 닫기 버튼 | 종료 | 필수, 보너스 |
| 방향키 | 화면 이동 (보이는 폭의 10%씩) | 보너스 |
| `Q` `W` `E` `R` | 색 바꾸기 (반복 횟수를 비트 이동해 다른 색 채널로 보냄) | 보너스 |

## 동료 평가

평가 결과 125%(보너스 포함)를 받았고, 이런 코멘트를 받았습니다.

> "보너스까지 구현하셨으며 평가표에 나와있는 사항을 전부 만족해주셨습니다! … 정말 꼼꼼하게 구현하신게 보여서 outstanding 을 드릴 수 밖에 없었습니다."

## 사용법

macOS에서 MiniLibX(`-lmlx -framework OpenGL -framework AppKit`)가 설치되어 있어야 합니다.

```bash
make          # 필수 버전 (Mandelbrot, Julia)
make bonus    # 보너스 버전 (Burning Ship, 방향키 이동, 색 변경 추가)
make clean    # 오브젝트 파일(.o) 삭제
make fclean   # 실행 파일과 라이브러리까지 삭제
make re       # fclean 후 다시 빌드
```

```bash
./fractol Mandelbrot
./fractol Julia -0.4 0.6
./fractol Burning_ship      # make bonus로 빌드했을 때
```

## 파일 구조

```
.
├── mandatory/
│   ├── fractol.c          main, 인자 검사, 픽셀 순회
│   ├── calculate_type.c   Mandelbrot, Julia 반복 계산
│   ├── mouse_hook.c       휠 확대·축소
│   ├── key_hook.c         ESC 종료
│   ├── ft_atod.c          문자열을 실수로 변환, 입력 검사
│   └── fractol_utils.c    초기화, 픽셀 쓰기
├── bonus/                 Burning Ship, 방향키, 색 변경이 추가된 버전
├── libft/                 Libft
├── printf/                ft_printf
└── Makefile
```
